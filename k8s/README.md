# Kubernetes log collection

Argo CD installs the official `grafana/alloy` chart at chart version `1.17.0` as a DaemonSet. Values and River configuration live in [`alloy/values.yaml`](alloy/values.yaml); the Application references the upstream chart and this repository as separate sources.

## Prerequisites and bootstrap

1. Confirm `repoURL` in [`argocd/application.yaml`](argocd/application.yaml) matches this Git repository. The Application requires Argo CD 2.6+ for multi-source support.
2. Edit [`_share/alloy-endpoints.yaml`](_share/alloy-endpoints.yaml) and set `LOKI_HOST` to the Loki DNS hostname, without a scheme or path (for example, `loki.example.com`). Argo CD syncs this non-secret ConfigMap from Git.
3. Create the `observability` namespace, if not already present, and the log destination credential Secret. Keep the source file outside Git:

   ```sh
   kubectl create namespace observability
   kubectl -n observability create secret generic alloy-loki-auth \
     --from-env-file=/secure/path/alloy-loki-auth.env
   ```

   The env file must contain `LOKI_USERNAME=alloy` and `LOKI_PASSWORD=<same password configured at Caddy>`. `LOKI_HOST` is public configuration and comes from the ConfigMap. The Secret is consumed as environment variables; TLS verification remains enabled. Protect the file and Kubernetes Secret with your normal access controls and encryption-at-rest policy.
   If upgrading from the earlier setup, `LOKI_HOST` may still be in the Secret; the ConfigMap is loaded after the Secret and takes precedence. You can remove the old host key from the secret file and update the Secret.
4. Apply the Application: `kubectl apply -f k8s/argocd/application.yaml`. Argo CD will create/sync the ConfigMap and Alloy workload in `observability`.

The chart repository is `https://grafana.github.io/helm-charts`; chart version `1.17.0` bundles Alloy `1.17.0`. Upgrade the chart and image together through a reviewed Git change. Alloy’s Kubernetes discovery/log source components are enabled at the `generally-available` stability level.

## Collection behavior and permissions

Each Alloy pod uses the downward API node name to select only pods assigned to its own node. `loki.source.kubernetes` streams container logs through the Kubernetes API and applies namespace, pod, container, and app labels. Node filtering prevents every DaemonSet replica from collecting every pod. This avoids host log mounts and privileged access; it does mean log collection depends on Kubernetes API availability and adds API-server log streaming load.

The chart creates a ServiceAccount and a ClusterRole limited to `get`, `list`, and `watch` on pods plus `get` on pod logs. It does not grant node, namespace, secret, event, or write permissions. The DaemonSet tolerates taints so control-plane and other tainted eligible nodes also receive a collector. Narrow `controller.tolerations` or add `nodeSelector` in values if some nodes must be excluded.

Alloy resources are requested at 100m CPU/256Mi memory and limited to 1 CPU/1Gi. Observe actual usage and adjust in Git. No host PID, host network, host filesystem mounts, or extra capabilities are configured.

## Updating Alloy

Change the `targetRevision` chart version in the Argo CD Application and any matching image/config changes in a reviewed commit. Update the values or River content in `alloy/values.yaml`; Argo CD detects the config change and the chart’s config reloader reloads it. CI lints/renders the exact chart and validates rendered Kubernetes resources.

## Troubleshooting

- `kubectl -n observability get ds,pods`: confirm the DaemonSet is ready on expected nodes.
- `kubectl -n observability logs ds/alloy`: inspect config load, Kubernetes API access, and remote write errors.
- Check that the `alloy-endpoints` ConfigMap has the correct Loki hostname and the `alloy-loki-auth` Secret contains the correct username and password; the hostname must resolve and present a trusted TLS certificate from cluster nodes.
- After changing `LOKI_HOST`, wait for Argo CD to sync the ConfigMap, then restart the DaemonSet so Alloy reloads the environment: `kubectl -n observability rollout restart daemonset/alloy`.
- Confirm host/cloud firewalls permit cluster egress to VM TCP 443 and VM access to the Kubernetes API.
- In Grafana Explore, query `{namespace="<namespace>"}` after a workload emits logs. Labels are namespace, pod, container, and app when the conventional app label exists.
- If logs are missing, check Kubernetes API authorization (`kubectl auth can-i get pods/log --as=system:serviceaccount:observability:alloy`) and Alloy logs. Chart-generated service account name may use the release name; inspect the pod’s serviceAccountName if needed.
