<div align="center">

<img src="assets/logo.png" alt="helm-silo logo" width="160" />

# helm-silo

**A self-contained, community Helm chart for [Silo](https://siloserver.org) — the self-hosted media server.**

[![Chart Version](https://img.shields.io/github/v/tag/jpjpjunior/helm-silo?sort=semver&style=flat-square&logo=helm&logoColor=white&label=chart&color=0034FB)](https://github.com/jpjpjunior/helm-silo/tags)
[![Kubernetes](https://img.shields.io/badge/kubernetes-%3E%3D1.25-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](Chart.yaml)
[![Helm](https://img.shields.io/badge/helm-v3-0F1689?style=flat-square&logo=helm&logoColor=white)](https://helm.sh)
[![CI](https://img.shields.io/github/actions/workflow/status/jpjpjunior/helm-silo/chart.yml?branch=main&style=flat-square&label=CI)](.github/workflows/chart.yml)

[Quick Start](#quick-start) · [Resources](#what-the-chart-creates) · [Configuration](#configuration) · [Values Reference](#values-reference) · [Upgrades](#upgrades) · [Migrating from Compose](#migrating-from-docker-compose)

</div>

---

> [!WARNING]
> **Heavy alpha development — expect breaking changes.**
> Both this Helm chart and upstream [Silo](https://github.com/Silo-Server/silo-server) are under active pre-release development. Chart values, defaults, APIs, configuration, and database migrations may change or break without much notice before 1.0. Always back up your database, `SECRET_KEY`, and persistent data before upgrading.

**`helm-silo`** packages [Silo](https://github.com/Silo-Server/silo-server) — with Jellyfin-compatible (`8096`) and Audiobookshelf-compatible (`13378`) endpoints — alongside the in-cluster services it needs: **PostgreSQL** (`pgvector`), **Redis** (or **DragonflyDB**), and optional **Meilisearch**.

It is a direct conversion of upstream's multi-container layout (`docker-compose.advanced.yml`), running each service in its own pod instead of Silo's omnibus single container.

> [!NOTE]
> This is an **unofficial, community-maintained** Helm chart for [Silo](https://siloserver.org) and is not affiliated with or endorsed by Silo Media L.L.C.

---

## Highlights

- **Single-command stack** — Silo, PostgreSQL (`pgvector:pg18`), and Redis (`8.4-alpine`) out of the box, with optional **DragonflyDB** and **Meilisearch**.
- **Bring your own datastores** — Disable any built-in backend and wire external services (e.g. CloudNativePG) via URL overrides or existing Kubernetes `Secret`s.
- **Gateway API native** — Exposes the web UI plus optional dedicated `HTTPRoute`s for Jellyfin and Audiobookshelf clients (`gateway.networking.k8s.io/v1`), attaching to an existing `Gateway` or provisioning its own.
- **Hardware transcoding** — First-class toggles for Intel/AMD **VA-API / Quick Sync** (`/dev/dri`) and **NVIDIA NVENC**.
- **Security & data safety** — Opt-in default-deny `NetworkPolicy` per datastore, opt-in `dropAllCapabilities`, a `nonRootMode` escape hatch for `restricted` Pod Security namespaces, and `helm.sh/resource-policy: keep` on all chart-managed PVCs.
- **Fail-fast validation** — Strict `values.schema.json` plus render-time guards catch missing secrets, conflicting cache backends, and misconfigured gateways before touching the cluster.

---

## Requirements

| Requirement | Notes |
| --- | --- |
| **Kubernetes** | `1.25+` (`kubeVersion: ">=1.25.0-0"`) |
| **Helm** | `v3` |
| **Storage** | A default (or explicitly configured) StorageClass with `PersistentVolume` support |
| **Media access** | The `silo` pod must schedule onto a node that can reach your media storage (see [Media](#media)) |
| **Gateway API CRDs** *(optional)* | Standard channel `v1.0+` if enabling `gateway.enabled` — not shipped with Kubernetes or this chart |
| **NetworkPolicy CNI** *(optional)* | Required if enabling `networkPolicy.enabled` (e.g. Calico, Cilium, kube-router; Flannel does not enforce policies) |

---

## Quick Start

### 1. Add the Helm repository

```console
helm repo add silo https://jpjpjunior.github.io/helm-silo
helm repo update
```

### 2. Create the encryption master key

Silo refuses to start without `SECRET_KEY` (used for at-rest credential encryption):

```console
kubectl create secret generic silo-secrets \
  --from-literal=SECRET_KEY="$(openssl rand -base64 48)"
```

> [!IMPORTANT]
> Back this key up separately from your database dumps — without it, encrypted credentials cannot be recovered.

### 3. Install the chart

```console
helm install silo silo/silo \
  --set silo.existingSecret=silo-secrets
```

<details>
<summary>Alternative: install from a local checkout</summary>

```console
git clone https://github.com/jpjpjunior/helm-silo.git
cd helm-silo
helm install silo . --set silo.existingSecret=silo-secrets
```

</details>

### 4. Access Silo

With the default `ClusterIP` service, port-forward the web UI for a quick look:

```console
kubectl port-forward svc/silo 8090:8090
# → http://localhost:8090
```

| Endpoint | Service Port | Container Port | Notes |
| --- | --- | --- | --- |
| **Web UI** | `8090` | `8080` | Browser UI & admin interface |
| **Jellyfin-compat** | `8096` | `8096` | Infuse, Findroid, VidHub, etc. |
| **Audiobookshelf-compat** | `13378` | `13378` | Audiobook client apps (beta upstream) |

For permanent access, put a [Gateway API](#gateway-api) route in front of the service or set `service.type=LoadBalancer` / `NodePort` (Jellyfin and Audiobookshelf clients generally expect direct access to their dedicated hostnames or ports).

You can also smoke-test a running release at any time:

```console
helm test silo
```

---

## What the chart creates

| Kind | Name | Purpose |
| --- | --- | --- |
| `Deployment` | `<release>` | Silo itself (`Recreate` strategy, `0` or `1` replica) |
| `Service` | `<release>` | Carries `web` (`8090→8080`), `jellyfin` (`8096`), and `audiobookshelf` (`13378`) |
| `ServiceAccount` | `<release>` | `automountServiceAccountToken: false` (Silo does not call the K8s API) |
| `StatefulSet` + headless `Service` | `<release>-postgres` | `pgvector/pgvector:pg18`, `listen_addresses=*`, `pg_stat_statements` preloaded |
| `StatefulSet` + headless `Service` | `<release>-redis` | `redis:8.4-alpine` (pinned minor, default cache backend) |
| `StatefulSet` + headless `Service` | `<release>-dragonfly` | DragonflyDB `v2.0.2` (pinned), only with `dragonfly.enabled=true` — replaces Redis |
| `StatefulSet` + headless `Service` | `<release>-meilisearch` | `getmeili/meilisearch:v1.54.0` (pinned), only with `meilisearch.enabled=true` |
| `PersistentVolumeClaim` (×8) | `<release>-{media,plugins,artwork,backups,compat,transcode,download-artifacts,catalog-seeds}` | Silo's data directories (all carry `helm.sh/resource-policy: keep`) |
| `volumeClaimTemplates` | `data-<sts>-0` | PostgreSQL, Redis / DragonflyDB, and Meilisearch data |
| `Secret` | `<release>-postgres-auth` | Generated PostgreSQL password + assembled `DATABASE_URL` (skipped when using `postgres.auth.existingSecret`) |
| `Secret` *(optional)* | `<release>-silo-auth` / `<release>-meilisearch-auth` | Created only when passing `silo.secretKey` or `meilisearch.masterKey` inline |
| `Gateway` *(optional)* | `<release>-gateway` | Created only with `gateway.gateway.create=true` |
| `HTTPRoute` *(optional)* | `<release>` (+ `-jellyfin`, `-audiobookshelf`) | Created only with `gateway.enabled=true` |
| `NetworkPolicy` *(optional)* | `<release>-{postgres,redis,dragonfly,meilisearch}` | Default-deny ingress + egress per datastore when `networkPolicy.enabled=true` |
| `Job` *(helm test hook)* | `<release>-test` | TCP smoke checks; run with `helm test <release>` |

<details>
<summary>Docker Compose → Helm chart mapping</summary>

| `docker-compose.advanced.yml` | Chart equivalent |
| --- | --- |
| `postgres` service | `postgres.enabled` (`StatefulSet`) |
| `shm_size: 8gb` | `postgres.shmSize` — tmpfs `emptyDir{medium: Memory}` at `/dev/shm` |
| `command: [postgres, -c, ...]` | `postgres.args` |
| `redis` service | `redis.enabled` (`StatefulSet`) — or `dragonfly.enabled=true` for DragonflyDB |
| `meilisearch` (`profiles: [search]`) | `meilisearch.enabled=false` by default; fails render without a master key |
| `stop_grace_period: 2m` | `silo.terminationGracePeriodSeconds: 120` |
| `cap_add: [NET_ADMIN]` | `silo.capabilities: [NET_ADMIN]` (set `[]` to remove) |
| `depends_on: condition: service_healthy` | `silo.initContainers.enabled` — busybox `wait-for-datastores` init container |
| `PUID` / `PGID` | `silo.puid` / `silo.pgid` → `PUID`/`PGID` env vars (s6 drops privileges; `fsGroup` = `pgid`) |
| `${MEDIA_ROOT}:...:ro` | `silo.persistence.media` (PVC or `existingClaim`, mounted read-only) |
| `SILO_DATA_ROOT` subdirectories | One PVC each under `silo.persistence.*` (supports `enabled: false` or `type: emptyDir`) |
| `/proc/{meminfo,stat,loadavg}` host mounts | `silo.hostProc.enabled` (**off by default** — only useful on LXC-backed nodes) |
| `devices: [/dev/dri:/dev/dri]` | `silo.transcode.vaapi.enabled=true` |
| NVIDIA `deploy.resources.reservations.devices` | `silo.transcode.nvidia.enabled=true` (`runtimeClassName`, `count`) |
| `PORT` / `JF_PORT` / `ABS_PORT` | `service.ports.*` (container always listens on `8080`/`8096`/`13378`) |
| `env_file: .env` | `silo.extraEnv` |
| `POSTGRES_TUNE` | `silo.postgresTune` (default `auto`) |

</details>

---

## Configuration

### Media

Point Silo at your media with a chart-managed PVC:

```yaml
silo:
  persistence:
    media:
      size: 100Gi
      storageClass: fast-nvme   # or set top-level storageClass
```

Or bind an existing claim (e.g. an NFS-backed volume):

```yaml
silo:
  persistence:
    media:
      existingClaim: media-nfs
```

Media is mounted read-only (`readOnly: true`). The image's s6 init drops privileges to `PUID:PGID` (default `1000:1000`), which needs read access to the media; `fsGroup` is set to `pgid` so fresh PVC mounts are group-accessible.

> [!TIP]
> Any entry under `silo.persistence.*` also supports `enabled: false` to omit the volume, or `type: emptyDir` (with optional `medium: Memory` and `sizeLimit`) for ephemeral scratch space such as `transcode`.

### Backups volume

Since `0.4.1`, the chart provisions a dedicated volume for Silo's own backups (`silo.persistence.backups`, default `20Gi`, mounted at `/var/lib/silo/backups`). Silo's pre-migration guard refuses to run database migrations unless **`1.5×` the previous backup + `1 GB`** is free at the backup destination — keeping it on its own claim prevents upgrades from stalling when a small data volume fills up.

1. In Silo, set the backup destination to `/var/lib/silo/backups` (**Settings → Backups**). The chart only provides the volume; the app stores the path in its own settings.
2. Grow it *before* it fills — PVCs cannot shrink:

   ```yaml
   silo:
     persistence:
       backups:
         size: 50Gi
   ```

   If you ever resize the claim manually with `kubectl patch`, mirror the live size in your values before upgrading — a chart size below the live claim fails `helm upgrade` with a forbidden-shrink error.
3. Or attach an existing claim:

   ```yaml
   silo:
     persistence:
       backups:
         existingClaim: backup-nfs
   ```

Retention and pruning remain managed inside Silo (**Settings → Backups**). Like every chart-managed data claim, `backups` carries `helm.sh/resource-policy: keep` and survives `helm uninstall`.

### Runtime user (root init & non-root escape hatch)

The Silo image uses an `s6-overlay` init that **must start as root** and drops privileges to `PUID:PGID` itself. The chart therefore omits `runAsUser` by default; forcing UID `1000` at startup causes the init to abort with *"Started as uid …, but this image's init needs root"*.

If your cluster enforces the `restricted` Pod Security Standard (or you want a strictly non-root container), enable the image's documented escape hatch:

```yaml
postgres:
  enabled: false

redis:
  enabled: false

silo:
  nonRootMode: true          # runAsNonRoot as puid:pgid, command: ["silo"]
  databaseUrlExistingSecret: silo-db-url
  redisUrlExistingSecret: silo-redis-url
```

Per upstream docs, non-root mode requires an external PostgreSQL, so the chart fails rendering if neither `silo.databaseUrlOverride` nor `silo.databaseUrlExistingSecret` is set. (See [Data ownership](#data-ownership-take-ownership-init) for pre-owning volumes in this mode.)

### Database & cache

- **PostgreSQL password:** Leave `postgres.auth.password` empty and the chart generates a random 24-character password on first install, keeping it stable across upgrades via Helm `lookup` on `<release>-postgres-auth`.
  - **GitOps note (ArgoCD / Flux):** `lookup` returns empty during offline `helm template`, causing drift on every sync. Supply `postgres.auth.existingSecret` together with `postgres.auth.existingSecretUrlKey` instead (the URL is injected via `secretKeyRef` and never rendered into the pod spec).
  - Setting `postgres.auth.existingSecret` *without* `existingSecretUrlKey` resolves the password via `lookup` and renders the assembled `DATABASE_URL` in plain text in the Deployment spec (and fails offline rendering).
- **External managed services:** Disable the built-ins and point Silo elsewhere — rendering fails fast if URLs are missing:

  ```yaml
  postgres:
    enabled: false
  redis:
    enabled: false

  silo:
    # Prefer secret-backed URLs (keeps credentials out of values.yaml & pod specs):
    databaseUrlExistingSecret: my-pg-secret      # default key: DATABASE_URL
    redisUrlExistingSecret: my-redis-secret      # default key: REDIS_URL

    # Or inline overrides for quick testing:
    # databaseUrlOverride: postgres://silo:pass@my-cluster:5432/silo?sslmode=disable
    # redisUrlOverride: redis://my-redis:6379
  ```

### Cache backend: Redis or DragonflyDB

Redis (`8.4-alpine`) is enabled by default. [DragonflyDB](https://www.dragonflydb.io/) is a drop-in alternative speaking the Redis wire protocol on port `6379` — Silo's `REDIS_URL` and the `wait-for-datastores` init container switch automatically:

```yaml
redis:
  enabled: false
dragonfly:
  enabled: true
```

Enabling both fails rendering, as does disabling both without `silo.redisUrlOverride` or `silo.redisUrlExistingSecret`.

<details>
<summary>Honest notes before switching to DragonflyDB (per v2.0 docs & source)</summary>

- **Compatibility:** Implements ~190 Redis commands, Lua 5.4.4 scripting, pub/sub, and streams. Edge-case differences exist (e.g. 256 MB string limit, expiry clamping beyond ~8.5 years). Smoke-test against your own library before switching a loaded release.
- **Memory in Kubernetes:** Dragonfly does not auto-size from cgroup limits. Set both a container memory limit *and* `--maxmemory` below it to avoid OOM kills. `--cache_mode=true` enables eviction near `--maxmemory` — **do not** enable it if Silo stores queue/job state in the backend.
- **Threads:** `--proactor_threads=1` is the default because Dragonfly otherwise sizes its thread pool from the *node's* core count rather than the container's CPU limit. Raise it deliberately alongside your CPU limit.
- **THP:** The transparent-huge-pages requirement from 1.x is gone in v2.x.
- **Version & license:** Pinned to `v2.0.2` (the last BSL 1.1 release; v2.1 moved to a source-available license in Nov 2026). Bump deliberately.
- **Expectations:** For a single-instance Silo, the throughput difference is mostly theoretical — choose Dragonfly for operational preferences (single modern binary, efficient snapshots), not raw speed.

</details>

### Search (Meilisearch)

```yaml
meilisearch:
  enabled: true
  masterKey: "<openssl rand -base64 32>"   # or use meilisearch.existingSecret
```

`masterKey` (or `existingSecret`) is required when enabled. The image is pinned (`v1.54.0`) because Meilisearch refuses to open data written by another version; bump the tag deliberately together with `meilisearch.upgradeDb=true`.

Point Silo at the service via `silo.extraEnv` using the variable name documented in upstream Silo's `.env.example`:

```yaml
silo:
  extraEnv:
    - name: SILO_MEILI_URL        # verify exact name in upstream .env.example
      value: http://silo-meilisearch:7700
```

### Hardware transcoding

```yaml
silo:
  transcode:
    vaapi:
      enabled: true               # Intel/AMD Quick Sync: /dev/dri hostPath
    nvidia:
      enabled: true               # requires NVIDIA runtime + device plugin
      count: 1
```

- **VA-API** mounts the node's `/dev/dri` directory (`silo.transcode.vaapi.hostPath`). Add host `video`/`render` GIDs via `silo.supplementalGroups` (e.g. `[44, 109]`) if needed.
- **NVIDIA** sets `runtimeClassName: nvidia` and merges `nvidia.com/gpu` requests/limits into `silo.resources` (preserving any CPU/memory entries you set, and respecting an explicit `nvidia.com/gpu` if you already specified one).
- Pin pods to the right node with `silo.nodeSelector` / `silo.tolerations` if your cluster mixes GPU and non-GPU nodes.

### Probes, shutdown & networking

- **Probes:** `tcpSocket` against port `8080` (upstream Compose defines no HTTP healthcheck). Tune or disable under `silo.probes`.
- **Graceful shutdown:** `silo.terminationGracePeriodSeconds: 120` mirrors `stop_grace_period: 2m`.
- **Linux capabilities:** `silo.capabilities: [NET_ADMIN]` mirrors Compose's BBR congestion-control setup. Set `[]` to remove it, or disable pieces individually with `SILO_NET_TCP_CONGESTION=off` / `SILO_NET_TCP_SEND_BUFFER=off` in `silo.extraEnv`.
- **Update strategy:** Defaults to `Recreate` because all data PVCs are `ReadWriteOnce`.

### Gateway API

The chart uses `gateway.networking.k8s.io/v1` (standard channel) instead of legacy `Ingress`.

**Attach to an existing Gateway:**

```yaml
gateway:
  enabled: true
  hostnames:
    - silo.example.com
  parentRefs:
    - name: my-gateway
      namespace: gateway-system
      sectionName: https          # optional
```

**Or let the chart create a Gateway** (requires an installed `GatewayClass`, e.g. `envoy`, `cilium`, `nginx`):

```yaml
gateway:
  enabled: true
  hostnames:
    - silo.example.com
  gateway:
    create: true
    gatewayClassName: envoy
```

By default, the created Gateway listens on plain HTTP port `80` and accepts routes from its own namespace. Override `gateway.gateway.listeners` for TLS termination:

```yaml
gateway:
  gateway:
    listeners:
      - name: https
        port: 443
        protocol: HTTPS
        tls:
          mode: Terminate
          certificateRefs:
            - kind: Secret
              name: silo-tls
        allowedRoutes:
          namespaces:
            from: Same
```

**Optional Jellyfin / Audiobookshelf routes** (each gets its own `HTTPRoute` attached to the same `parentRefs`):

```yaml
gateway:
  jellyfin:
    enabled: true
    hostnames:
      - jellyfin.example.com
  audiobookshelf:
    enabled: true
    hostnames:
      - audiobooks.example.com
```

> [!TIP]
> For long media streams, consider setting `gateway.timeouts: { request: "0s", backendRequest: "0s" }`. Misconfigurations (missing hostnames, missing parent, both `parentRefs` and `gateway.create`, or missing `gatewayClassName`) fail at render time.

### Network isolation (optional)

Set `networkPolicy.enabled=true` to create one `NetworkPolicy` per enabled in-cluster datastore with **default-deny ingress and egress**: ingress is permitted only from this release's Silo pods (and the `helm test` job, when `tests.enabled=true`) in the same namespace, and egress is denied entirely.

Widen rules via `networkPolicy.extraIngress` / `networkPolicy.extraEgress` (raw `NetworkPolicy` items appended to every datastore policy) for admin pods, monitoring scrapers, or DNS.

### Capability hardening (opt-in)

By default every workload keeps the **full default Linux capability set** for Compose parity. Set `dropAllCapabilities: true` per component to drop `ALL` and re-add only a minimal list:

| Workload | Recommended `capabilities` | Why |
| --- | --- | --- |
| `silo` | Automatically adds `CHOWN, FOWNER, DAC_OVERRIDE, SETGID, SETUID` + `silo.capabilities` (`NET_ADMIN`) | Root s6 init chowns data dirs and drops to `PUID:PGID`; BBR helper |
| `postgres`, `redis` | `[CHOWN, FOWNER, DAC_OVERRIDE, SETGID, SETUID]` | Entrypoint chowns data dir and drops via `gosu`; `DAC_OVERRIDE` is needed on pre-existing `0700` volumes |
| `dragonfly` | `[CHOWN, FOWNER, DAC_OVERRIDE]` | Entrypoint chowns data dir to `dfly` before `exec` |
| `meilisearch` | `[]` | Image (`v1.54.0`) runs as root (no `USER` directive); pod `fsGroup: 1000` provides insurance for future non-root images |

### Data ownership (`take-ownership` init)

Fresh PVCs arrive **root-owned**, and kubelet's `fsGroup` only adjusts the group — never the owning UID. The Silo image's init only chowns `/config/silo` and `/tmp/silo-*`, leaving `/var/lib/silo/{plugins,artwork,compat,backups}` owned by root. Because Silo's plugin trust model refuses a plugin/TUF cache (`@sigstore-tuf`) owned by another UID or writable by group/other, the chart includes a `take-ownership` init container (skipped in `nonRootMode`).

In `nonRootMode`, pre-own all app-owned volumes once after install (including `/tmp/silo-transcode` and `/tmp/silo-download-artifacts`) using a one-off helper pod.

<details>
<summary>Full volume-ownership matrix</summary>

| Volume | Backing | Ownership handled by |
| --- | --- | --- |
| `/var/lib/silo/plugins` (incl. `@sigstore-tuf`) | PVC | `take-ownership` init — chown `PUID:PGID`, cache root `0700` |
| `/var/lib/silo/artwork`, `compat`, `backups` | PVC | `take-ownership` init — chown `PUID:PGID` |
| `/tmp/silo-transcode`, `/tmp/silo-download-artifacts` | PVC | Image's own init (`own_tree silo`) |
| `/mnt/media`, `/catalog-seeds` | Read-only mounts | None — Silo only reads |
| PostgreSQL data | VCT | Image entrypoint (root chown) |
| Redis / DragonflyDB data | VCT | Image entrypoint (root chown; Dragonfly also sets pod `fsGroup: 999`) |
| Meilisearch data | VCT | Image runs as root; pod `fsGroup: 1000` as non-root insurance |
| App caches under `/tmp` (`silo-uploads`, `silo-diagnostics-uploads`, `silo-ebook-epub`) | Container FS | Silo creates them `0700`; image init wipes any it does not own |

</details>

---

## Values Reference

The table below covers the most commonly tuned keys. See [values.yaml](values.yaml) for the complete annotated specification.

| Key | Default | Notes |
| --- | --- | --- |
| `storageClass` | `""` | Cluster default; per-claim `storageClass` overrides |
| `imagePullSecrets` | `[]` | Applied to every component |
| `postgres.enabled` | `true` | Disable + set `silo.databaseUrlExistingSecret` / `databaseUrlOverride` for external DB |
| `postgres.auth.existingSecret` | `""` | Bring your own PostgreSQL secret (pair with `existingSecretUrlKey` for GitOps) |
| `postgres.auth.existingSecretUrlKey` | `""` | Read full `DATABASE_URL` via `valueFrom` |
| `postgres.shmSize` | `8Gi` | tmpfs `/dev/shm` |
| `postgres.persistence.size` | `20Gi` | |
| `redis.enabled` | `true` | Disable + set `dragonfly.enabled` or external Redis URL |
| `redis.image.tag` | `8.4-alpine` | Pinned minor |
| `redis.persistence.size` | `8Gi` | |
| `dragonfly.enabled` | `false` | Redis-wire-compatible replacement for Redis |
| `dragonfly.image.tag` | `v2.0.2` | Pinned (last BSL 1.1 release) |
| `dragonfly.args` | `[--alsologtostderr, --proactor_threads=1]` | Add `--maxmemory` / `--cache_mode` deliberately |
| `dragonfly.persistence.size` | `8Gi` | |
| `meilisearch.enabled` | `false` | Requires `masterKey` or `existingSecret` |
| `meilisearch.persistence.size` | `10Gi` | |
| `silo.replicaCount` | `1` | `0` (maintenance) or `1` only; fails above `1` |
| `silo.image.tag` | `""` | Defaults to `Chart.yaml` `appVersion` (`latest`); pin to an upstream `build-N` tag for reproducible deploys |
| `silo.existingSecret` | `""` | **Required** (or `silo.secretKey` for trials) |
| `silo.databaseUrlExistingSecret` | `""` | Secret-backed external `DATABASE_URL` (default key: `DATABASE_URL`) |
| `silo.redisUrlExistingSecret` | `""` | Secret-backed external `REDIS_URL` (default key: `REDIS_URL`) |
| `silo.puid` / `silo.pgid` | `1000` / `1000` | `PUID`/`PGID` for s6 privilege drop + `fsGroup` |
| `silo.fsGroupChangePolicy` | `OnRootMismatch` | Fast restarts on large volumes (`OnRootMismatch` or `Always`) |
| `silo.nonRootMode` | `false` | Skip root s6 init (`runAsNonRoot`, `command: [silo]`); requires external PostgreSQL |
| `silo.terminationGracePeriodSeconds` | `120` | Compose `stop_grace_period` |
| `silo.updateStrategy` | `Recreate` | Required for `ReadWriteOnce` claims |
| `silo.capabilities` | `[NET_ADMIN]` | Set `[]` to remove |
| `silo.transcode.*` | disabled | VA-API `hostPath` / NVIDIA `runtimeClassName` |
| `silo.hostProc.enabled` | `false` | `/proc` host mounts (LXC nodes only) |
| `silo.persistence.*.size` | see `values.yaml` | One PVC per data dir (supports `enabled: false` and `type: emptyDir`) |
| `silo.persistence.backups` | `20Gi` | Dedicated backup volume mounted at `/var/lib/silo/backups` |
| `silo.extraEnv` | `[]` | Replaces Compose `env_file` |
| `service.type` | `ClusterIP` | Ports `8090` / `8096` / `13378` |
| `gateway.enabled` | `false` | Gateway API `HTTPRoute` for the web UI |
| `gateway.hostnames` | `[]` | Required when `gateway.enabled=true` |
| `gateway.parentRefs` | `[]` | Attach to an existing `Gateway` |
| `gateway.gateway.create` | `false` | Provision a chart-managed `Gateway` (requires `gatewayClassName`) |
| `gateway.timeouts` | `{}` | Optional `HTTPRouteRule` timeouts (e.g. `0s` for streaming) |
| `gateway.jellyfin.*` / `gateway.audiobookshelf.*` | disabled | Optional `HTTPRoute`s for compat ports |
| `networkPolicy.enabled` | `false` | Default-deny ingress + egress on in-cluster datastores |
| `networkPolicy.extraIngress` / `.extraEgress` | `[]` | Append rules to every datastore policy |
| `<component>.dropAllCapabilities` | `false` | Opt-in `capDrop: [ALL]` (`false` = Compose parity) |
| `tests.enabled` | `true` | `helm test` smoke-check hook |

---

## Upgrades

```console
helm repo update
helm upgrade silo silo/silo --reuse-values
```

<details>
<summary><strong>0.5.3</strong> — Fix <code>take-ownership</code> init mounts &amp; capabilities</summary>

- Mounted the four app-owned volumes (`artwork`, `backups`, `compat`, `plugins`) onto the `take-ownership` init container (they were omitted in `0.5.2`, causing the init container to silently skip them).
- Added `FOWNER` alongside `CHOWN` and `DAC_OVERRIDE` so `chmod 700` on `/var/lib/silo/plugins` (and `@sigstore-tuf`) succeeds after `chown` drops ownership from root to `PUID:PGID`.
- Hardened the init script with `set -eu` (removing `|| true` suppression), quoted paths, pruned `lost+found`, and guarded nil `silo.persistence.*` entries.

</details>

<details>
<summary><strong>0.5.2</strong> — <code>take-ownership</code> init & permissions audit</summary>

- Added the `take-ownership` init container (rendered by default, skipped in `nonRootMode`) to chown app-owned mounts (`plugins`, `artwork`, `compat`, `backups`) to `PUID:PGID` and keep the plugin cache root private (`0700`).
- Corrected documentation for Meilisearch `v1.54.0` (runs as root, no `USER` directive) and added the full volume-ownership matrix.

</details>

<details>
<summary><strong>0.5.0</strong> — Capability defaults, name truncation & new features</summary>

- **Capability defaults restored to Compose parity:** `dropAllCapabilities` now defaults to `false` on every workload (the `0.4.1`/`0.4.2` default caused startup failures on existing volumes missing `DAC_OVERRIDE` / `CHOWN`).
- **Resource-name length guard:** `fullname` is truncated to 44 characters so suffixed names (`-download-artifacts`, etc.) fit within Kubernetes' 63-character DNS label limit. If your release name was previously truncated differently, check `helm diff` before upgrading — changing PVC names would recreate claims.
- `silo.replicaCount` now accepts `0` (maintenance/migration) or `1`.
- `gateway.gateway.create=true` and `gateway.parentRefs` are now mutually exclusive at render time.
- `wait-for-datastores` renders only when an in-cluster datastore is enabled.
- Added `silo.databaseUrlExistingSecret`, `silo.redisUrlExistingSecret`, per-volume `enabled: false` and `type: emptyDir`, secret checksum annotations, and hardened init/test pods.

</details>

<details>
<summary><strong>≤ 0.3.0 → ≥ 0.3.1</strong> — One-time StatefulSet recreation</summary>

StatefulSet `volumeClaimTemplates` carry only version-stable labels (version-bearing `helm.sh/chart` labels on VCTs cause upgrades to fail because VCTs are immutable). When upgrading from `≤ 0.3.0`, orphan-delete the StatefulSets **once** (PVCs and running pods stay intact and are re-adopted):

```console
kubectl delete sts silo-postgres silo-redis silo-meilisearch silo-dragonfly \
  --cascade=orphan --ignore-not-found
helm repo update
helm upgrade silo silo/silo --reuse-values
```

After switching Redis → DragonflyDB, you can reclaim the old `data-silo-redis-0` PVC once verified.

</details>

---

## Migrating from Docker Compose

There is no in-place upgrade from Docker Compose; migrate manually:

1. Stop the Compose stack.
2. Dump PostgreSQL:
   ```console
   docker exec <pg-container> pg_dump -U silo silo > silo.sql
   ```
3. Make media available to the cluster — either point `silo.persistence.media.existingClaim` at the same underlying storage, or copy the tree into `<release>-media` via a temporary helper pod.
4. Install the chart (`helm install`), then restore the dump (`psql -U silo silo < silo.sql`).
5. Scale Silo down (`kubectl scale deployment silo --replicas=0`), copy `plugins`, `artwork`, `backups`, `compat`, `transcode`, `download-artifacts`, `catalog-seeds`, `redis`, and `meilisearch` from your `SILO_DATA_ROOT` into the matching PVCs, then scale back to `1`.

---

## Uninstall & Data Safety

All **8** chart-managed Silo PVCs carry `helm.sh/resource-policy: keep`, and Kubernetes retains StatefulSet `volumeClaimTemplates` PVCs automatically — so `helm uninstall` never deletes your data. Reclaim them deliberately when you are ready:

```console
kubectl delete pvc -l app.kubernetes.io/instance=silo -n <namespace>
```

---

## Publishing (CI)

[`.github/workflows/chart.yml`](.github/workflows/chart.yml) validates every push to `main` and every pull request with `helm lint` (including `values.schema.json` and `NOTES.txt`), [`ci/validate_chart.py`](ci/validate_chart.py) (render scenarios, determinism, and schema checks), and `kubeconform -strict`.

Releasing is driven by a Git tag matching `Chart.yaml`'s `version`. The workflow packages the chart and pushes the `.tgz` plus updated `index.yaml` to the `gh-pages` branch using `GITHUB_TOKEN`:

```console
# After bumping `version` in Chart.yaml and committing:
git tag v<version>
git push origin main v<version>
```

---

## Trademarks

Silo and the Silo logo are trademarks of Silo Media L.L.C. (see [Silo's brand guidelines](https://siloserver.org/brand)). Helm is a trademark of The Linux Foundation / CNCF.
