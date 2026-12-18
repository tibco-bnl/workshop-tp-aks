# TIBCO Platform 1.23.0 Quick Reference (AKS)

Use this page alongside the [1.23.0 release notes](../../releases/v1.23.0), the shared [AKS CP + DP setup guide](../how-to-cp-and-dp-aks-setup-guide), and the [official 1.23.0 documentation](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Default.htm).

## Upgrade sequence from 1.22.0

1. Back up PostgreSQL, Helm values, Kubernetes secrets, and record `helm history`.
2. For custom registries, mirror the 1.23.0 images from the official artifact manifests before upgrading.
3. Run the official [1.23.0 upgrade assistant](https://github.com/TIBCOSoftware/tp-helm-charts/tree/main/scripts/1.23.0). It requires a deployed Control Plane at `app_version` 1.22.0.
4. Upgrade decoupled Control Plane capability charts using the exact artifact versions.
5. Upgrade Data Plane infrastructure and capabilities through the Control Plane UI; prefer its generated commands.
6. Verify chart versions and workload health. Check that the subscription's registry now appears as the global registry `subscription` (the default) under **Data Planes** → **Global configuration** → **Container Registry**.

The assistant requires Bash 4+, yq 4.45.4+, Helm 3.17+ and jq 1.8+ for Helm flows, and kubectl for readiness checks. Its README defines no 1.23.0-specific value transformations. You cannot change the default container registry or Helm chart repository during the upgrade.

## 1.23.0 reference chart versions

| Chart | Version |
|---|---:|
| `tibco-cp-base` | 1.23.0 |
| `tibco-cp-bw` / `tibco-cp-flogo` / `tibco-cp-devhub` | 1.23.0 |
| `tibco-cp-hawk` / `tibco-cp-messaging` | 1.23.7 / 1.23.8 |
| `tibco-cp-mcp-hub` / `tp-mcp-gateway` | 1.23.0 / 1.23.0 |
| `tibco-cp-addon-eventprocessing` | 1.23.0 |
| `tibco-cp-ai-agent` (self-hosted TESSA) | 1.23.0 |
| `tibco-cp-bc` / `bcce` (BusinessConnect) | 1.0.0 / 1.8.0 |
| `dp-configure-namespace` / `dp-core-infrastructure` | 1.23.5 / 1.23.5 |
| `tibco-developer-hub` | 1.23.8 |
| `tp-dp-monitor-agent` / `o11yservice` | 1.23.11 / 1.23.33 |
| `jaeger` / `opentelemetry-collector` | 4.8.5 / 0.156.10 |
| EMS / ActiveSpaces charts | `msg-ems-tp` 1.23.8 / `msg-activespaces-tp` 1.23.8 |

Consult all 1.23.0 artifact files for charts not listed here and for the exact images to mirror.

## 1.23 operations to account for

- System requirements: Kubernetes 1.37 certified, PostgreSQL 17.x with `uuid-ossp`, Helm 3.17.0+, Traefik certified up to 3.7.13. The upgrade page has no database engine upgrade step; confirm with TIBCO before changing the PostgreSQL major version of an existing Control Plane.
- Container registries: define several global registries and select one per Data Plane (or add one for a single Data Plane). A Data Plane uses one registry at a time; push images to every registry you add. See [Managing Multiple Container Registries](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/UserGuide/managing-global-container-registries.htm).
- Data Plane registration: the registry is chosen on the **Container Registry** step (under **Show Advanced**). Hybrid connectivity is unchanged: if you disable it, **Reachable DP URL** must be the Data Plane `cpdpproxy` service URL reachable from the Control Plane. See the [official 1.23 registration guide](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/UserGuide/registering-an-existing-kubernetes-cluster.htm).
- Alerts: custom PromQL alert rules with up to five actions; license and OAuth token expiration alerts; BW5/BW6 Containers **App Status == Not Ready** and **Restart Count** alerts.
- Audit History is always on. In `tibco-cp-base`, `global.external.auditserver.mode` defaults to `es`; `quickwit` is the alternative store.
- TESSA write operations are removed (read only). Self-hosted TESSA uses the `tibco-cp-ai-agent` chart.
- Optional: `tp-cp-prometheus.server.persistentVolume.enabled` gives the Control Plane Prometheus its own ReadWriteOnce volume; use a disk-based storage class, not Azure Files.

## Known issue checks

- PCP-26770: for MCP Hub FULL gateways on external PostgreSQL, use Upgrade, not Redeploy.
- PCP-26961: give each MCP Hub gateway on a Data Plane a unique name.
- BW-23566: the "Not Ready" alert email omits the status; use a descriptive alert name and description.
- PCP-25998 / PCP-27651: still listed; upgrade the Data Plane (including observability) after the Control Plane.
- PLTDX-1343: use `azure-disk-sc`, not `azure-files-sc`, for Developer Hub PostgreSQL.

Review the [official known issues](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Release-Notes/known-issues.htm) before upgrading.
