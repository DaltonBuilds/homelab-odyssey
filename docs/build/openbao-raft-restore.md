# OpenBao — restore from a Raft snapshot

Tracked by [HOMELAB-97](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-97) (runbook) and [HOMELAB-96](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-96) (the snapshots). Fast-path slice of Phase 1.11. **Not yet rehearsed:** the drill on scratch VMs is 1.11g, deferred. Treat every step below as unproven until it has been run once, and read the whole page before acting.

A Raft snapshot is the only way back for the PKI intermediate key, every KV secret, the auth configuration and (later) Transit keys. Use one when the cluster's **data** is lost or wrong. Don't use one for an unseal failure: see [auto-unseal recovery](openbao-unseal-recovery.md).

## Where the snapshots are

| What | Where |
|---|---|
| Snapshots, every 6 h (02/08/14/20 local) | nfs-01 `/tank/openbao-raft/openbao-raft-<UTC time>-<node>.snap`, with a `.sha256` beside each. Kept 30 days; the newest 20 are never pruned. |
| Older or pruned snapshots | ZFS snapshots of the dataset, every 6 h, kept 28 days: `/tank/openbao-raft/.zfs/snapshot/auto-*/` on nfs-01 |
| The job | `openbao-raft-snapshot.timer` on vault-01/02/03; only the active node acts. `journalctl -u openbao-raft-snapshot.service` |
| Health | `ansible-playbook ansible/playbooks/snapshots-verify.yaml` (homelab-infra) |

The directory belongs to uid 64096, mode 0700, and only the three vault nodes can mount the export. A file named `*.snap` passed a check against the archive's own `SHA256SUMS` before it was renamed into place (`bao` 2.6 has no `snapshot inspect`).

A snapshot holds the whole barrier, encrypted with the root key, which the GCP KMS key wraps. **The same KMS key and key version must still exist**, or no snapshot can be used. The snapshot also restores the recovery keys and root token that `pass` holds in `homelab/vault/recovery-keys`.

## Which case is this?

- **One node lost** (its VM or disk), with two still serving: **don't restore.** Remove the dead peer from the active node (`bao operator raft remove-peer vault-0N`), rebuild it with `vault-vm.yaml` and `vault-baseline.yaml` (`--limit vault-0N`), and it rejoins through `retry_join` and replicates from the leader. If the rebuilt node carries an old data directory, wipe that node's directory only, never the others'.
- **Data wrong, cluster up** (a secret or mount deleted or overwritten): restore into the running cluster (A). **Everything written since the snapshot is lost.**
- **Cluster lost** (all three nodes, or Raft can't elect a leader and can't be recovered): rebuild and restore (B).

## Get a snapshot onto a node

From vault-01/02/03, which can mount the export (read-only here):

```bash
sudo mkdir -p /mnt/openbao-raft
sudo mount -t nfs4 -o vers=4.2,ro 192.168.40.51:/tank/openbao-raft /mnt/openbao-raft
cd /mnt/openbao-raft && ls -lt | head          # newest first
sudo sha256sum -c openbao-raft-<time>-<node>.snap.sha256
sudo install -m 0400 -o "$USER" openbao-raft-<time>-<node>.snap ~/restore.snap   # bao runs as you, not root
cd / && sudo umount /mnt/openbao-raft
```

For a node that isn't an export client (a scratch VM with another address), copy through SSH without a stop on the workstation's disk: `ssh nfs-01 'sudo cat /tank/openbao-raft/<file>' | ssh <node> 'umask 077; cat > ~/restore.snap'`, then check the hash on the node.

To use a pruned snapshot, take it from `/tank/openbao-raft/.zfs/snapshot/auto-<time>/` on nfs-01 in the same way.

## A. Restore into the running cluster

Run from a plain terminal (no session recording, no AI-assisted shell). The root token comes from `pass`, as in `openbao/openbao-auth.sh`.

1. Find the active node: `bao read sys/leader` on any node. The restore must go to the active node.
2. Put the snapshot there (above).
3. Log in with the root token on the active node (as `openbao-auth.sh` does, through the token helper), then:
   ```bash
   bao operator raft snapshot restore ~/restore.snap
   ```
   Without `-force`: a snapshot from this same cluster validates against its keyring. If it's refused as being from another cluster, stop and work out why before you use `-force`.
4. The cluster applies the snapshot and the standbys follow it. Tokens issued after the snapshot no longer exist, including your login: log in again if you need to.
5. Clean up: `shred -u ~/restore.snap`, `rm ~/.vault-token`.

Then **After either restore** below.

## B. Rebuild the cluster, then restore

1. Rebuild the three VMs and the baseline as in Phases 0.4–0.5: `vault-vm.yaml`, then `vault-baseline.yaml`. Same pinned 2.6.x release (`group_vars/vault.yaml`), same `gcpckms` seal config, the TLS listener (0.7d).
2. Initialize the new cluster on one node: `bao operator init -recovery-shares=1 -recovery-threshold=1`. These keys and root token are **throwaway**: the snapshot replaces them. Don't save them over the `pass` entry.
3. Put the snapshot on that node (above), log in with the throwaway root token, and restore with `-force`. It's required here, because the snapshot's keyring isn't this new cluster's:
   ```bash
   bao operator raft snapshot restore -force ~/restore.snap
   ```
4. The node unseals with the snapshot's root key through the same KMS key. Check with `bao status` (`Sealed false`). Join or restart the other two and check `bao operator raft list-peers`: three voters.
5. From here, the root token and recovery keys in `pass` (`homelab/vault/recovery-keys`) are valid again, and the throwaway ones aren't.
6. Clean up as in A.

## After either restore

Everything issued after the snapshot is gone. Put it back, then prove the cluster works:

```bash
# homelab-infra, workstation on VLAN 10
bao status && bao operator raft list-peers
openbao/openbao-auth.sh check                       # AppRole logins and scopes; if a secret_id is gone: credentials ROLE
openbao/openbao-auth.sh snapshot-credentials        # plain terminal: per-node snapshot secret_ids
mise exec -- ansible-playbook ansible/playbooks/vault-verify.yaml
mise exec -- ansible-playbook ansible/playbooks/snapshots.yaml -e snapshots_run_now=true
```

- **PKI:** issue a test certificate from `pki_int`. Certificates issued after the snapshot are still valid, but the CA no longer has a record of them (serials, CRL).
- **KV:** read the canaries and anything written recently. Re-enter secrets written after the snapshot.
- **Listener certificates:** the agent's next renewal works through `auth/cert` as before. `vault-verify.yaml` checks it.
- **Clients:** Kubernetes auth, ESO and cert-manager (Tier 2) re-authenticate on their own once their roles exist again.

## What this doesn't cover

nfs-01 runs on pve-01 with vault-01. Losing pve-01 loses the snapshots and one vault node. The other two keep serving, so the cluster survives. An off-site copy (Garage, AWS S3 Object Lock, 1.11a–e) is deferred.
