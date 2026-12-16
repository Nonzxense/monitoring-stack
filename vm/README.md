# VM observability backend

The Compose stack runs Caddy, Grafana, single-binary Loki, single-binary Tempo, and Prometheus on one Docker bridge network. Only Caddy’s HTTP/HTTPS ports and Tempo’s OTLP TLS ports are published. Service ports for Prometheus, Loki, Grafana, and Tempo’s query API are private to the Docker network.

## Configure and start

Run from `vm/` on a Linux VM with Docker Engine and the Compose plugin:

```sh
cp ../.env.example .env
```

Edit `.env` before startup:

- Set `OBS_DOMAIN` and `ACME_EMAIL`; create `grafana.<domain>` and `loki.<domain>` DNS records to the VM.
- Set a unique, long `GRAFANA_ADMIN_PASSWORD`.
- Set `LOKI_USERNAME`; generate a bcrypt hash with `docker run --rm caddy:2.10.2 caddy hash-password --plaintext 'your-long-random-password'` and set it as `LOKI_PASSWORD_HASH`. Use the corresponding plaintext only in the Kubernetes secret env file.
- Set `TEMPO_BIND_ADDRESS` to the VM interface address reachable by application clients. The example binds to loopback; do not bind public interfaces unless network firewall allowlists are in place.
- Adjust retention values to disk capacity and operational policy. Loki and Tempo retention are in hours; Prometheus supports duration and size flags.

Install a Tempo server certificate and private key under `vm/secrets/tempo/tls.crt` and `tls.key`. The certificate must cover the hostname applications use. Protect the private key. The directory is ignored by Git.

Prometheus file-based service discovery reads JSON files mounted from `config/prometheus/targets/`. Add reachable metrics endpoints there, separating Kubernetes targets from infrastructure targets by filenames `kubernetes-*.json` and `infra-*.json`. Example target entries are in `targets.example.json.sample`. Prometheus on this VM cannot discover private cluster endpoints unless networking and authentication are explicitly configured. Do not expose metrics endpoints publicly to make them scrapeable.

Start and inspect services:

```sh
docker compose --env-file .env config
docker compose --env-file .env up -d
docker compose ps
docker compose logs --tail=100
```

Grafana: `https://grafana.<domain>`. Loki push endpoint: `https://loki.<domain>/loki/api/v1/push` with Basic Auth. Tempo OTLP: `https://<tempo-host>:4317` (gRPC) or `https://<tempo-host>:4318` (HTTP). Set application OTLP TLS verification and trust chain. Configure firewall allowlists for these ports.

Grafana provisions Prometheus, Loki, and Tempo data sources from `config/grafana/provisioning/datasources/datasources.yaml`; no manual datasource setup is required. Prometheus scrapes itself and the private Loki/Tempo metrics endpoints. It additionally scrapes targets explicitly supplied as Kubernetes and infrastructure JSON files.

## Persistence and backup/restore

Named volumes persist Grafana, Loki, Tempo, Prometheus, and Caddy certificate/configuration data across container recreation. Local disks remain a single failure domain. Monitor filesystem space and keep enough free space for compaction and recovery.

For a consistent backup, stop writers (or stop the stack), archive the Docker volumes, and copy the archive plus `.env`, TLS secrets, and target files to encrypted off-host storage. Example volume archive pattern (run with the stack stopped):

```sh
docker run --rm -v observability_grafana_data:/data:ro -v "$PWD/backups:/backup" alpine:3.22 tar czf /backup/grafana.tgz -C /data .
```

Repeat for `observability_loki_data`, `observability_tempo_data`, and `observability_prometheus_data`. Docker Compose project name determines volume prefixes; inspect with `docker volume ls`. To restore, stop the stack, restore each archive into its corresponding empty volume, restore `.env` and secrets with restrictive permissions, then start Compose. Regularly test restoration.

Back up `observability_caddy_data` and `observability_caddy_config` as well if you want to preserve ACME certificates and Caddy state; otherwise Caddy can request certificates again after restore, subject to ACME rate limits.

## Upgrade and rollback

Image tags are explicit in `compose.yaml`. Upgrade by changing one or a small related set of versions, reviewing upstream compatibility/release notes and backups, then `docker compose pull` and `docker compose up -d`. Inspect health and logs before proceeding with more upgrades. Roll back by restoring the previous image tags and starting services; restore a pre-upgrade volume backup if a data format migration is not backward compatible. Never assume a newer database format is reversible.

## Troubleshooting

- `docker compose ps` and service logs identify startup/config errors.
- Caddy certificate failures: verify DNS points to the VM and inbound TCP 80/443 is reachable; check `docker compose logs caddy`.
- Alloy 401 responses: verify Caddy’s username/password hash matches the plaintext Kubernetes Secret. A stale Secret requires pod restart or config rollout.
- Alloy TLS errors: verify system clock, certificate chain, hostname/SAN, and that cluster nodes trust the issuing CA.
- No Tempo traces: verify firewall allowlists, certificate SAN/trust, client endpoint URL, and correct OTLP protocol/port.
- Grafana datasource health: use Grafana Connections/Data sources and inspect logs. Internal URLs must remain `http://prometheus:9090`, `http://loki:3100`, and `http://tempo:3200` on the Compose network.
- Prometheus targets: open its UI through a temporary SSH tunnel or use `docker compose exec prometheus wget -qO- http://localhost:9090/api/v1/targets`; ensure target files are valid JSON and targets are routable from the VM.
