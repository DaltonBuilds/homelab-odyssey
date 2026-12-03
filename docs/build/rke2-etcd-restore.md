# homelab-prod — restore etcd from a snapshot

Tracked by [HOMELAB-97](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-97). Fast-path slice of Phase 1.11. **Not yet rehearsed:** a restore drill is deferred with 1.11g. Treat every step below as unproven until it has been run once, and read the whole page before acting.

homelab-prod has one server, prod-cp-01, so etcd has one member (risk recorded on [HOMELAB-92](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-92)). Losing it, or its data, stops the API and scheduling. Workloads already running keep running. A snapshot brings back the cluster's objects: Deployments, Secrets, CRDs, PV and PVC records. It doesn't bring back volume data, which lives on nfs-01 `/tank/homelab-prod` with its own ZFS snapshots.

## Where the snapshots are

| What | Where |
|---|---|
| On the node | prod-cp-01 `/var/lib/rancher/rke2/server/db/snapshots/etcd-snapshot-prod-cp-01-<unix time>`. RKE2 takes one at 00:00 and 12:00 and keeps 5 (`rke2` role). |
| On nfs-01 | `/tank/etcd-homelab-prod/`: the same files with a `.sha256` beside each, copied within the hour (`rke2-etcd-snapshot-copy.timer`). Kept 30 days by the Unix time in the name (a copy's mtime is when it was copied); the newest 10 are never pruned. |
| Older or pruned | ZFS snapshots of the dataset, every 6 h, kept 28 days: `/tank/etcd-homelab-prod/.zfs/snapshot/auto-*/` on nfs-01 |
| Health | `ansible-playbook ansible/playbooks/snapshots-verify.yaml` (homelab-infra) |

The directory belongs to uid 64097, mode 0700, and only prod-cp-01 can mount the export.

**The join token is needed to restore.** RKE2 keeps its bootstrap data (cluster CA, service-account keys, the secrets-encryption key) in etcd, encrypted with the token. The token is in OpenBao KV `secret/ansible/rke2/homelab-prod`, and the `rke2` role writes it into `/etc/rancher/rke2/config.yaml`. Never rotate it in place: every snapshot taken before a rotation would then be unusable.

## Get a snapshot onto prod-cp-01

```bash
sudo mkdir -p /mnt/etcd-snapshots
sudo mount -t nfs4 -o vers=4.2,ro 192.168.40.51:/tank/etcd-homelab-prod /mnt/etcd-snapshots
cd /mnt/etcd-snapshots && ls -lt | head          # newest first
sudo sha256sum -c etcd-snapshot-prod-cp-01-<time>.sha256
sudo install -m 0600 etcd-snapshot-prod-cp-01-<time> /root/
cd / && sudo umount /mnt/etcd-snapshots
```

If the node still has its local copies, `sudo /usr/local/bin/rke2 etcd-snapshot list` shows them and any of them can be used directly.

## Restore

### prod-cp-01 still exists (etcd data wrong or corrupt)

```bash
sudo systemctl stop rke2-server
sudo /usr/local/bin/rke2 server --cluster-reset \
  --cluster-reset-restore-path=/root/etcd-snapshot-prod-cp-01-<time>
# Wait for: "Managed etcd cluster membership has been reset, restart without --cluster-reset flag now."
sudo systemctl start rke2-server
```

RKE2 moves the old database aside under `/var/lib/rancher/rke2/server/db/` before restoring. Remove it by hand only once the cluster is healthy.

### prod-cp-01 was lost (VM or disk)

1. Recreate the VM with OpenTofu (`tofu/guests.yaml`, same name and address), then `vm-baseline.yaml --limit prod-cp-01`.
2. Run `rke2.yaml --limit prod-cp-01` through `openbao/with-approle.sh ansible` (see the README). It installs the pinned release with the same config and token, and starts an **empty** cluster.
3. Copy the snapshot from nfs-01 (above), then restore it as in the case above (stop, `--cluster-reset --cluster-reset-restore-path`, start). The empty cluster's data is replaced by the snapshot's.

### Then, both cases

```bash
sudo /var/lib/rancher/rke2/bin/kubectl --kubeconfig /etc/rancher/rke2/rke2.yaml get nodes
```

- The workers should return to `Ready` on their own. A worker that stays `NotReady` for more than a few minutes: `sudo systemctl restart rke2-agent` on it.
- Objects created after the snapshot are gone. Once Flux runs (2.12), it re-applies everything in `homelab-gitops`. Until then, re-apply by hand.
- Prove it works: `mise exec -- ansible-playbook ansible/playbooks/rke2-verify.yaml` (homelab-infra), then `snapshots.yaml -e snapshots_run_now=true` to confirm the copy job still runs.

## What this doesn't cover

nfs-01 runs on pve-01, together with prod-w-03 and vault-01. Losing pve-01 loses the copies on nfs-01, while the five newest snapshots stay on prod-cp-01 (pve-04). An off-site copy (Garage, AWS S3 Object Lock, 1.11a–e) is deferred.
