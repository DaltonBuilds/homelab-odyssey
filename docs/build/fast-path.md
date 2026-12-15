# Fast path to a working homelab-prod

[← Docs index](../README.md) · [Work breakdown](work-breakdown.md)

**Decided 2026-11-28 (owner).** The owner has a 90-day project elsewhere and wants a usable Kubernetes platform for self-hosting first. Everything else continues afterwards, as free time allows. Until the [FP-gate](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-116) is Done, **this document sets the order of work.** The tier docs still define *how* each phase is built, and the epics on this path record which parts of each phase are in or out. YouTrack is the source of truth for status.

## Definition of done

homelab-prod (RKE2, 4 nodes) runs a self-hosted app deployed only through `homelab-gitops`, with:

- persistent volumes on NFS (ZFS on nfs-01, snapshotted), backed up by VolSync to Garage;
- LoadBalancer IPs and `*.prod.homelab.internal` names reachable from the LAN and over Tailscale;
- TLS from the OpenBao intermediate via cert-manager;
- secrets from OpenBao via ESO, never in Git;
- Postgres via CloudNativePG where an app needs it, archived to Garage;
- OpenBao Raft and etcd snapshots off their own VMs.

**Nothing is public.** No Let's Encrypt, public DNS or internet-facing auth. When something needs to be public, plan that platform and networking work at the time.

## Decisions

1. **Gate rule.** A tier's gate requires every *non-deferred* epic in that tier to be Done. Deferred epics are listed on the gate as "skipped, not failed" and don't block it. (This amends the work-breakdown convention while the fast path runs.)
2. **Process.** Keep each story's verification checks. Record what was actually built in the PR description and the ticket, not in a separate doc PR. Correct the guide inline in the same PR only when it's actually wrong; no stand-alone "reconcile the guide" task per epic.
3. **Accepted as-is.** OpenBao leader election takes ~15s (backlog: [HOMELAB-70](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-70)). VLAN 50 → OpenBao is tested once the first prod VM exists ([HOMELAB-85](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-85)); VLAN 60 waits for homelab-dev.
4. **The OpenBao 2.7 seal-plugin migration** is its own deferred epic, [HOMELAB-71](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-71). It blocks any OpenBao upgrade past 2.6.x. **Don't upgrade OpenBao until it's done.**
5. **Repos.** OpenTofu and Ansible both live in homelab-infra (`tofu/`, `ansible/`), not the guide's separate `homelab-terraform`/`homelab-ansible` repos. GitOps is the new `homelab-gitops` repo.
6. **Flux before the other Tier 2 services**, so everything in the cluster is installed by GitOps from the start.

## Order of work

Follow the epics in this order; each epic's children say exactly what's in scope. The `depends on` links in YouTrack match this order.

| # | Epic | Notes |
|---|---|---|
| 1 | [0.11 AppRole + KV v2](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-64) | the starting point |
| 2 | [0.12 `pass` layout](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-67) | small; alongside 0.11 |
| 3 | [0.13 Tier 0 gate](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-69) | fast-path scope |
| 4 | [1.1 OpenTofu + OpenBao auth](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-76) | encrypted local state |
| 5 | [1.2 Ansible + OpenBao auth](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-79) | minimal slice |
| 6 | [1.3 VMs: homelab-prod ×4, nfs-01](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-81) | includes the VLAN 50 → OpenBao test |
| 7 | [1.5 `vm_baseline` (slim)](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-87) | |
| 8 | [1.7 NFS + `nfs-csi`](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-89) | 1.7a now; 1.7c after Flux |
| 9 | [1.8 RKE2 + Cilium](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-92) | |
| 10 | [1.11 Raft + etcd snapshots to nfs-01](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-95) | **before any app secret goes into OpenBao** |
| 11 | [1.12 kubeconfig + Tailscale route](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-98) | |
| 12 | [1.13 Tier 1 gate](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-100) | fast-path scope |
| 13 | [2.12 Flux](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-101) | then 1.7c through Flux |
| 14 | [2.1 LB IPs + internal DNS](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-103) | spike [HOMELAB-42](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-42) first; L2 fallback |
| 15 | [2.2 OpenBao Kubernetes auth](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-106) | |
| 16 | [2.3 ESO](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-108) | |
| 17 | [2.4 cert-manager (internal issuer)](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-110) | |
| 18 | [2.6 Gateway API](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-112) | |
| 19 | [2.8 CloudNativePG](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-114) | interim pg_dump backups |
| 20 | [1.7b Garage on pve-07](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-127) | pulled forward 2026-12-14 ([ADR-015](01-adrs.md)); LXC, not on pve-01 |
| 21 | [2.8b CNPG backups to Garage](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-129) | Barman plugin, WAL archiving; replaces pg_dump |
| 22 | [2.18 VolSync](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-131) | app volumes to Garage, declarative restore |
| 23 | [FP-gate: first app end to end](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-116) | the finish line; the app is Forgejo |

Estimated at about 30 stories, plus about four for the backups pulled forward on 2026-12-14 (ADR-015).

## Deferred

Nothing here is dropped. Resume after the FP-gate in roughly this order, or earlier when the trigger fires.

| Item | Trigger to pull it forward |
|---|---|
| **First after the FP-gate:** Garage → AWS S3 Object Lock (1.11c/d) | backups are on-premises only until then |
| RKE2 etcd snapshots to Garage (1.11a/b), restore drills (1.11g) | after the off-site copy |
| [0.8 Transit](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-58) | Harbor/Cosign or an app needing encryption-as-a-service |
| [0.9 SSH OTP](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-60) + 1.6 | when moving off cloud-init SSH keys |
| [0.10 Database engine](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-61) | wanting dynamic database credentials |
| [Guest imports into OpenTofu](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-86) | before any OpenTofu change near guests 110/111/120–122 |
| [OpenBao 2.7 seal plugin](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-71) | before any OpenBao upgrade |
| 1.9 homelab-dev, 1.10 homelab-mgmt (Talos), 2.13 | wanting staging or the management plane |
| `prod-gpu-01` | Tier 5 / GPU workloads |
| 2.4c Let's Encrypt, 2.5, 2.7 ExternalDNS | public exposure; too many static DNS names |
| 2.9–2.11 Harbor / air-gap / Zarf, 2.14–2.16 | supply-chain work |
| Full 1.5 hardening, Tier 3 (observability, Keycloak), Tier 4+ | after the platform is in daily use |

Tier 1 and 2 epics that aren't on the path haven't been created in YouTrack. Create them from the [work breakdown](work-breakdown.md) when they're resumed.

## Resuming in a new session

1. Read this document.
2. Open the first epic in the table above that isn't Done, and its open children (`project: HOMELAB #Unresolved` sorted by ID, or follow the `depends on` links).
3. Read the matching phase in the tier doc, as narrowed by the epic's description.
4. Recommend the next story and its prerequisites; then build it.
5. When the FP-gate is Done, update this document (what's built, what's deferred, the order to resume) and mark it as historical.
