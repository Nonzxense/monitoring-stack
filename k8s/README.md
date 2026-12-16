# Kubernetes log collection

The `alloy` Argo CD Application manages the Alloy DaemonSet, Bitnami Sealed Secrets controller, Stakater Reloader, and Git-managed configuration in this directory. Helm chart versions are pinned. The Git source uses the root [`kustomization.yaml`](kustomization.yaml), which includes only `_share/` ConfigMaps and `_secrets/` SealedSecrets. The Alloy River file in `_share/config.alloy` is turned into the fixed-name `alloy-config` ConfigMap by Kustomize.

## Prerequisites and one-time bootstrap

1. Confirm the repository URL in [`argocd-bootstrap.yaml`](argocd-bootstrap.yaml) and [`argocd/application.yaml`](argocd/application.yaml) matches this Git repository. Multi-source Applications require Argo CD 2.6+.
2. Edit [`_share/alloy-endpoints.yaml`](_share/alloy-endpoints.yaml) and set `LOKI_HOST` to the Loki DNS hostname only (for example, `loki.example.com`). Argo CD applies this ConfigMap; do not create it manually.
3. Ensure [`_secrets/alloy-loki-auth.yaml`](_secrets/alloy-loki-auth.yaml) is sealed with the private key this cluster's controller uses. The manifest should contain only encrypted values. If it reports `Synced=False`, re-seal the credentials with this controller's certificate.
4. From the repository root, run `kubectl apply -f k8s/argocd-bootstrap.yaml` once. This creates the bootstrap Application; it then creates and manages the `alloy` Application from [`argocd/application.yaml`](argocd/application.yaml). The `alloy` Application deploys the controller, ConfigMaps, SealedSecret, and Alloy workload. No manual Secret or ConfigMap creation is needed. After bootstrap, pushes to `main` are reconciled automatically.

Argo CD itself and access to this Git repository must already be configured in the cluster. This bootstrap command is the one-time handoff from the cluster to GitOps; without an existing Argo CD instance, there is nothing watching Git yet.

### Sealing credentials

The official Bitnami controller chart is pinned to `2.22.0` and installs in `kube-system` under the expected name `sealed-secrets-controller`. Sync waves order the resources: controller, Reloader, and ConfigMap in wave 0; SealedSecret in wave 1; Alloy DaemonSet in wave 2. The controller has status updates enabled, so Argo CD waits for successful decryption before syncing Alloy.

To rotate Alloy's Loki credentials, keep the plaintext env file outside the repository. Fetch the controller's public certificate, then pipe a client-side Secret manifest through `kubeseal`; only encrypted output is written into Git:

```sh
kubeseal --fetch-cert --controller-name sealed-secrets-controller \
  --controller-namespace kube-system > /secure/path/sealed-secrets-cert.pem

kubectl create secret generic alloy-loki-auth --namespace observability \
  --from-env-file=/secure/path/alloy-loki-auth.env --dry-run=client -o yaml \
  | kubeseal --format yaml --scope strict --cert /secure/path/sealed-secrets-cert.pem \
      --controller-name sealed-secrets-controller --controller-namespace kube-system \
  > k8s/_secrets/alloy-loki-auth.yaml
```

The env file uses keys `username` and `password`; Alloy maps them to `LOKI_USERNAME` and `LOKI_PASSWORD`. Review the output to confirm it is a `SealedSecret` with `encryptedData`, then commit and push it. Never commit or print the plaintext env file or a native Secret manifest. Keep a protected, encrypted backup of the controller's sealing key outside Git:

```sh
kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
  > /secure/encrypted-backups/sealed-secrets-key.yaml
```

Losing the key makes existing ciphertext undecryptable. The backup contains private key material; store it only in encrypted, access-controlled backup storage.

If this cluster already has a manually created `alloy-loki-auth` Secret, the controller will refuse to overwrite it unless it is already owned by a SealedSecret. For this one-time migration only, authorize the existing Secret for adoption with `kubectl -n observability annotate secret alloy-loki-auth sealedsecrets.bitnami.com/managed=true --overwrite`; after adoption, all future value changes come from the encrypted manifest in Git.

Alloy uses the official `grafana/alloy` chart version `1.17.0`; the Reloader chart is pinned to `2.2.21` and scoped to `observability`. Reloader rolls Alloy when its ConfigMap or generated Secret changes. Its annotation-based reload strategy is configured so Argo CD ignores only the rollout annotation it manages.

## Collection behavior and permissions

Each Alloy pod uses the downward API node name to select only pods assigned to its own node. `loki.source.kubernetes` streams container logs through the Kubernetes API and applies namespace, pod, container, and app labels. Node filtering prevents every DaemonSet replica from collecting every pod. This avoids host log mounts and privileged access; it does mean log collection depends on Kubernetes API availability and adds API-server log streaming load.

The Alloy chart creates a ServiceAccount and a ClusterRole for pod discovery/log reads and node metadata reads. It does not grant secret or write access. The DaemonSet tolerates taints so control-plane and other tainted eligible nodes also receive a collector. Narrow `controller.tolerations` or add `nodeSelector` in values if some nodes must be excluded.

Alloy resources are requested at 100m CPU/256Mi memory and limited to 1 CPU/1Gi. Observe actual usage and adjust in Git. No host PID, host network, host filesystem mounts, or extra capabilities are configured.

## Updating Alloy

Change a chart `targetRevision` in the Argo CD Application and any matching image/config changes in a reviewed commit. Edit River configuration in `_share/config.alloy` and Loki's endpoint in `_share/alloy-endpoints.yaml`. Argo CD reconciles the ConfigMaps and SealedSecret; Alloy's chart config reloader reloads River changes, while Stakater Reloader restarts Alloy when the endpoint ConfigMap or generated credential Secret changes. CI lints/renders the charts and validates the Kustomize resources.

## Troubleshooting

- `kubectl -n observability get ds,pods`: confirm the DaemonSet is ready on expected nodes.
- `kubectl -n observability logs ds/alloy`: inspect config load, Kubernetes API access, and remote write errors.
- Check that the `alloy-endpoints` ConfigMap has the correct Loki hostname and `alloy-loki-auth` is `Synced=True`; the hostname must resolve and present a trusted TLS certificate from cluster nodes.
- For a SealedSecret showing `Synced=False`, inspect its status and controller logs in `kube-system`; the ciphertext may have been sealed with another controller key or a different name/namespace scope. An existing unmanaged native Secret with the same name also blocks adoption until handled as described above.
- For config/credential changes, confirm Reloader observes the changed resource and rolls the DaemonSet. Manual restarts are not part of normal updates.
- Confirm host/cloud firewalls permit cluster egress to VM TCP 443 and VM access to the Kubernetes API.
- In Grafana Explore, query `{namespace="<namespace>"}` after a workload emits logs. Labels are namespace, pod, container, and app when the conventional app label exists.
- If logs are missing, check Kubernetes API authorization (`kubectl auth can-i get pods/log --as=system:serviceaccount:observability:alloy`) and Alloy logs. Chart-generated service account name may use the release name; inspect the pod’s serviceAccountName if needed.
