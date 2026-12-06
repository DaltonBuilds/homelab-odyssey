[← Docs index](../README.md) · **Operation Long Haul v5**

[← Network Reference](02-network-reference.md)  ·  [Tier 1 · Platform Provisioning →](tier-1-platform-provisioning.md)

---

## Tier 0 — Foundation

**Purpose:** Establish the substrate everything else depends on. By the end of Tier 0, you have all seven physical hypervisors online (pve-01/02 standing platform + dev, pve-03 spare + vault-03 host, pve-04/05/06 hosting the homelab-prod node VMs, pve-07 GPU + build + mgmt-02 host), a redundant BGP routing fabric, and a fully-configured OpenBao HA cluster with PKI, Transit, SSH OTP, and Database engines ready to issue credentials. **No Kubernetes exists yet.** Nothing in higher tiers can begin until Tier 0 verification passes.

**Why this tier exists separately:** v3 treated Vault as an application — Phase 6, after the cluster existed. That created a circular dependency (Ansible needed secrets to build the cluster; Vault lived in the cluster Ansible built). v4 inverts this: Vault is foundation, every later tier consumes it.

### Tier 0 Phases

- **0.1** — Proxmox installation, Ansible host baseline and secure remote management on all seven physical hypervisors
- **0.2** — Switch / VLAN configuration verification
- **0.3** — VyOS deployment and BGP fabric
- **0.4** — Vault VM provisioning (bootstrap-mode, manual)
- **0.5** — Vault HA cluster initialization (Shamir → migrate to GCP KMS)
- **0.6** — Vault auto-unseal via GCP KMS
- **0.7** — PKI: offline root, OpenBao intermediate, TLS listener with automated renewal
- **0.8** — Transit engine: encryption-as-a-service
- **0.9** — SSH OTP engine: ephemeral host access
- **0.10** — Database engine: enabled, connection definitions deferred to Tier 4
- **0.11** — AppRole authentication for Terraform and Ansible
- **0.12** — Workstation `pass` store updated with Vault AppRole `secret_id`
- **0.13** — Tier 0 verification gate

---

### Phase 0.1: Proxmox Installation (All Physical Hypervisors)

**Start with [Day one — Proxmox + UniFi](proxmox-day-one.md): prepare management networking first, install the seven confirmed hosts, and join `homelab-pve` before provisioning guests.** The host-specific checklist below supplements that procedure. Host management keeps the working UniFi gateway; later VyOS gateway changes require explicit routing verification.

**Goal:** Every physical machine running Proxmox VE, accessible from workstation, ready to host VMs. *(v5.2: this now includes the M920q trio and M920x #2, which formerly ran bare-metal Ubuntu — see ADR-008. v5.4: and pve-07, the former workstation tower — see ADR-011.)*

**Ubuntu media baseline (2026-09):** use the Ubuntu Server **26.04.1 live-server amd64 ISO** for manual installs, and the separate Ubuntu Server **26.04 amd64 cloud image** (`ubuntu-26.04-server-cloudimg-amd64.img`) for cloud-init VMs, including the Vault VMs *(2026-10-28 — HOMELAB-21)*. The 26.04.1 point release is the install ISO version; Ubuntu publishes the cloud image under the 26.04 filename. The live-server ISO was previously staged on pve-01; re-upload it after the failed-drive rebuild. Because `local` storage is node-local, stage media on each host that will use it:

| Media | Hosts | Planned use |
| --- | --- | --- |
| Ubuntu Server 26.04.1 live-server ISO | — | Not used for the Vault VMs *(2026-10-28 — HOMELAB-21)* |
| Ubuntu Server 26.04 cloud image, pinned serial | pve-01, pve-02, pve-03 (staged by Ansible under `/var/lib/vz/import/`) | vault-01, vault-02, vault-03 |
| VyOS LTS ISO | pve-01, pve-02 | bgp-01, bgp-02 |
| Talos `metal-amd64.iso` | pve-01, pve-02, pve-07 | mgmt-01, mgmt-03, mgmt-02 |
| Ubuntu Server 26.04 amd64 cloud image | pve-01 through pve-07, before those VMs are provisioned | Later Ubuntu cloud-init VMs |

> **Ubuntu 26.04 + Proxmox cloud-init network gotcha *(2026-10-28 — HOMELAB-21)*:** Proxmox's generated network config renames the NIC to `eth0`. On 26.04's first boot the dracut initrd has already brought the NIC up as `ens18`, so the rename fails (`[busy]`), netplan's static config never matches, and the VM boots on DHCP. Supply the network config as a `cicustom` snippet that matches the NIC by MAC **without** `set-name`. `local` storage has `snippets` enabled for this. Every later Ubuntu cloud-init VM, including the Tier 1 OpenTofu ones, needs the same treatment.

Record the downloaded image builds and checksums. The [Ubuntu Server ISO](https://ubuntu.com/download/server) and [Ubuntu cloud image](https://cloud-images.ubuntu.com/releases/resolute/release/) are different artifacts.

**Expanded foundation scope (2026-10-03, ADR-013):** implement the [Ansible baseline and managed Tailscale remote-access plan](proxmox-baseline.md) before resuming substantial BGP/OpenBao work. Adopt existing hosts in place; pve-01 was recovered on 2026-10-10. The baseline works without OpenBao or VyOS. Keep the subscription reminder and replace recurring use of the community post-install helper with repository-owned roles. Router placement was decided on 2026-10-11 ([HOMELAB-37](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-37)): an unprivileged LXC on pve-03; see the baseline specification.

#### pve-01 (M920 SFF, 64GB / 2TB NVMe — recovered 2026-10-10)

Owner update 2026-09-27: the 1TB SATA drive failed and is considered unrecoverable. It was replaced by a 2TB NVMe and pve-01 rejoined the cluster on 2026-10-10 ([HOMELAB-20](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-20)). For any future reinstall, use Proxmox with ext4 root, preserving hostname `pve-01` and IP `192.168.40.50`; follow the [recovery checklist](pve-01-recovery.md) to rejoin the existing cluster before recreating bgp-01. Do not create a new cluster.

- [ ] Confirm pve-01 reachable at `192.168.40.50`
- [ ] Update Proxmox to latest stable patch release: `apt update && apt dist-upgrade`
- [ ] Verify VLAN-aware `vmbr0`, native management VLAN 40, and tagged guest VLANs 50/60 for VyOS

#### pve-02 (new M920x, 32GB / 1TB)

- [ ] Download latest stable Proxmox VE ISO, flash to USB
- [ ] Install Proxmox on the 1TB SSD, ext4 root filesystem (not ZFS — ZFS lives in the NFS VM only)
- [ ] Set management IP: `192.168.40.55`, gateway `192.168.40.1` (UniFi, confirmed)
- [ ] Hostname: `pve-02`
- [ ] Complete installation, reboot
- [ ] Access UI from workstation: `https://192.168.40.55:8006`
- [ ] Apt update + dist-upgrade
- [ ] Configure VLAN-aware `vmbr0`, native management VLAN 40, and tagged guest VLANs 50/60 for VyOS
- [ ] Confirm `192.168.40.55` is outside the edge-router DHCP range
- [ ] Upload the Ubuntu Server 26.04.1 live-server amd64 ISO and VyOS LTS ISO to local storage; re-stage the Ubuntu ISO on pve-01 after recovery

#### pve-03 (M920x #2, 32GB / 1TB — spare + quorum) *(v5.2)*

Formerly the unassigned "spare" M920x. Now a standing Proxmox host: idle capacity plus the home of the relocated **`vault-03`** *(renumbered from `vault-02` on 2026-10-28)* *(v5.4: decided — `mgmt-02` went to pve-07 instead, so the two relocated quorum nodes sit on different hosts. See ADR-011 and the resolved failure-domain note in Network Architecture.)*

- [ ] Install Proxmox VE on the 1TB SSD, ext4 root
- [ ] Management IP `192.168.40.58`, gateway `192.168.40.1` (UniFi, confirmed); hostname `pve-03`; apt update + dist-upgrade
- [ ] Configure `vmbr0` to accept trunked VLAN 40 (add VLAN 50 if you place a prod-tier VM here)
- [ ] Stage the Ubuntu Server 26.04.1 live-server amd64 ISO and 26.04 amd64 cloud image on local storage
- [ ] Confirm the management IP is outside the edge-router DHCP range

#### pve-04 / pve-05 / pve-06 (3× M920q, 16GB / 512GB each — homelab-prod node hosts) *(v5.2)*

Each M920q hosts exactly **one** homelab-prod node VM (pve-04 → prod-cp-01, pve-05 → prod-w-01, pve-06 → prod-w-02), provisioned by OpenTofu in Phase 1.3 — one VM per box preserves the per-machine failure boundary the bare-metal layout had, while making the node reproducible and snapshottable.

- [ ] Install Proxmox VE on each 512GB SSD, ext4 root (no ZFS — keeps host RAM overhead to ~1–1.5GB on these 16GB boxes)
- [ ] Management IPs: `192.168.40.59` (pve-04), `192.168.40.64` (pve-05), `192.168.40.65` (pve-06), gateway `192.168.40.1` (UniFi, confirmed)
- [ ] Hostnames `pve-04` / `pve-05` / `pve-06`; apt update + dist-upgrade
- [ ] Configure `vmbr0` to accept trunked VLAN 50 (the homelab-prod cluster VLAN) — and VLAN 40 for the management interface
- [ ] Stage the Ubuntu Server 26.04 amd64 cloud image on local storage on each
- [ ] Confirm all three management IPs are outside the edge-router DHCP range

#### pve-07 (Tower — Ryzen 9 7900X, 64GB / 2× 2TB WD_BLACK SN850X NVMe / RTX 5070) *(v5.4)*

The former home-office workstation, reassigned to the fleet (ADR-011). This is the fleet's only GPU host, only ZFS-root host, and the most capable single machine in the inventory. It carries three standing roles: `mgmt-02` (relocated quorum node), the amd64 build host, and — from Tier 5 — `prod-gpu-01`.

**Pre-install (do these before flashing — order matters):**

- [ ] Confirm nothing on the existing Fedora install is needed. *(Confirmed at planning time: nothing to rescue. Both NVMe sticks get wiped.)*
- [x] **Matching drives verified 2026-09-13:** two WD_BLACK SN850X 2000GB NVMes; owner-provided `lsblk` confirms both models and capacities.
- [ ] **Verify both M.2 slots run at full lanes with the RTX 5070 populated.** On AM5, the second M.2 is often chipset-attached; a mirror across one CPU-attached and one chipset-attached slot is workable but caps mirror write throughput. Check the board manual's lane-sharing table — this is a "know it now" item, not a blocker
- [ ] Enable **IOMMU / AMD-Vi** and **SVM** in UEFI; disable Secure Boot (or enroll keys) as required for the passthrough path
- [ ] Note the onboard NIC's link speed (Ryzen 7000 boards commonly ship 2.5GbE). If it is 2.5GbE and the switch port is 1GbE, that ceiling matters later if a Garage replica or nfs-01 lands here

**Install:**

- [ ] Install Proxmox VE selecting **ZFS RAID1 (mirror)** across both 2TB WD_BLACK SN850X NVMe sticks — **~1.8TiB practically usable** after ZFS overhead. *(Deliberate exception to ADR-008's ext4-on-single-disk pattern; rationale and the full space budget are in ADR-011.)*
- [ ] **Retain the VM budget (ADR-011):** ~50GiB host allowance + 60GiB `mgmt-02` + 200GiB build VM + 250GiB `prod-gpu-01`. The verified ~1.8TiB mirror leaves roughly 1.2–1.3TiB uncommitted before future data and free-space reserve. Keep that headroom for snapshots, caches, and measured growth; defer extra standing storage services.
- [ ] Management IP `192.168.40.66`, gateway `192.168.40.1` (UniFi, confirmed); hostname `pve-07`; apt update + dist-upgrade
- [ ] **Cap the ARC:** write `options zfs zfs_arc_max=10737418240` (10GB) to `/etc/modprobe.d/zfs.conf`, then `update-initramfs -u` and reboot. 64GB shared between `mgmt-02`, a build VM, `prod-gpu-01`, and an uncapped ARC will otherwise get tight
- [ ] Configure `vmbr0` to accept trunked VLANs **40 and 50** (40 for `mgmt-02` and management, 50 for `prod-gpu-01`)
- [ ] Stage the Ubuntu Server 26.04 amd64 cloud image **and** the Talos `metal-amd64.iso` (this host runs both a Talos mgmt node and Ubuntu-based RKE2/build VMs)
- [ ] Confirm the management IP is outside the edge-router DHCP range

**GPU passthrough prep** *(config only — no VM consumes the GPU until Tier 5):*

- [ ] Follow the [GPU passthrough preflight](pve-07-gpu-passthrough.md). Verify firmware IOMMU support and the active bootloader before changing kernel parameters. AMD IOMMU is normally enabled by the kernel when firmware exposes it; `iommu=pt` is optional. Use `update-grub` for GRUB or `proxmox-boot-tool refresh` for systemd-boot after editing the appropriate configuration.
- [ ] Confirm the GPU sits in its own IOMMU group: `for d in /sys/kernel/iommu_groups/*/devices/*; do echo "$(basename $(dirname $(dirname $d))) $(basename $d)"; done | sort -n`
- [ ] Blacklist the host drivers (`nouveau`, `nvidia`) and bind `vfio-pci` to the GPU's PCI IDs (both the VGA function and its HDMI audio function) via `/etc/modprobe.d/`
- [ ] `lspci -nnk` shows `Kernel driver in use: vfio-pci` on the GPU after reboot
- [ ] **Do not install NVIDIA drivers on the Proxmox host** — the driver belongs inside the guest that receives the passthrough

> **Sequencing note.** Roles 1–2 (mgmt-02, build host) need only the install above. The GPU is *prepared* here and *consumed* in Tier 5. Deliberately do not make `prod-gpu-01` the first node you prove the RKE2 CIS profile on — GPU Operator driver container + `profile: cis` + SELinux enforcing on a fresh Blackwell driver branch is a known-friction stack, and you want the CIS profile already working on boring hardware (pve-04/05/06) before adding a new variable. See ADR-011.

#### Verification

- [ ] All seven hosts pass the Ansible baseline checks; a second convergence run has no unintended changes. Updates/reboots and disruptive operations remain explicit.
- [ ] Restricted Tailscale remote UI, browser console and SSH access passes external-network tests; unauthorized access is denied and local recovery works with the router stopped. See the [baseline acceptance criteria](proxmox-baseline.md).
- [ ] All seven Proxmox web UIs load from workstation
- [ ] `ping` succeeds to every hypervisor management IP (`.50`, `.55`, `.58`, `.59`, `.64`, `.65`, `.66` on VLAN 40)
- [ ] Ubuntu 26.04 cloud image + VyOS/Talos ISOs visible in the relevant Proxmox storage pools
- [ ] All seven hosts joined to `homelab-pve`; `pvecm status` reports seven nodes, seven expected votes, quorum four, and `Quorate: Yes`; no HA-managed guests
- [ ] `zpool status` on pve-07 shows a healthy 2-way mirror; `arc_summary` reflects the capped `zfs_arc_max` *(v5.4)*
- [ ] `lspci -nnk` on pve-07 shows the RTX 5070 bound to `vfio-pci` *(v5.4)*

---

### Phase 0.2: Switch / VLAN Configuration

**Goal:** The managed switches trunk all required VLANs to every Proxmox host and your workstation.

This is the most boring and most critical phase. BGP, cluster separation, everything downstream assumes VLAN trunking is correct.

> **Current topology (owner update 2026-09-19):** the two office wall-jack ports feed the AP and the 8-port UniFi Flex switch separately. All seven Proxmox hosts, including pve-07, connect directly to the Flex switch. Its eighth port is the uplink to the upstream switch, leaving no spare Flex port. Configure the Flex host ports and shared inter-switch uplink for the required VLANs; verify the two wall-jack paths and actual port numbers.

- [ ] Identify port assignments across **both** switches for pve-01 through pve-07 on the Flex switch, its inter-switch uplink, the AP's separate wall-jack path, the workstation's actual network path, and the edge-router uplink. The M920q prod hosts pve-04/05/06 and pve-07 need tagged VLAN 50.
- [ ] In UniFi Port Manager, set hypervisor ports to **Native VLAN 40** and custom **Tagged VLAN Management** for guest VLANs: pve-01/02 need 50 and 60 for the VyOS routers; pve-04/05/06/07 need 50; pve-03 needs no extra guest VLAN initially. Add 70 to the chosen ephemeral host and every upstream link before a drill. Workstation access port: native VLAN 10.
- [ ] Confirm the **inter-switch link** carries 10/40/50/60 and matches native VLAN settings at both ends; add 70 before ephemeral use. Preserve existing switch/AP management.
- [ ] Create VLAN interfaces on the edge router for VLANs 50 and 60 (if not already present for 10/40)
- [ ] Confirm the owner-adjusted DHCP ranges on VLANs 40, 50, 60, and 70 leave planned static addresses and VIPs outside the pools. VLANs 50 and 60 need DHCP for disposable first-boot tests; later workload VMs use static cloud-init addressing. Exclude `192.168.40.12` and each planned `*.240–255` LoadBalancer block. A future VIP has no client MAC to reserve in UniFi; an out-of-range address is sufficient.
- [x] Prepare `/28` static routes on the edge router for the three LoadBalancer blocks below. These `/28` destinations sit inside the VLAN `/24` networks and do not change their subnet masks. Apply the routes only after the VyOS VRRP next hop is live in Phase 0.3. *Applied 2026-10-28 ([HOMELAB-18](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-18)) in UniFi under Settings → Routing → Create New Route → Static, type Next Hop. Clients on the same VLAN as a block do not use these routes; see [HOMELAB-42](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-42). Removed 2026-12-06: Cilium announces LB IPs to UniFi directly ([ADR-014](01-adrs.md#adr-014--loadbalancer-ips-over-bgp-to-the-unifi-gateway-not-vyos-2026-12-06)).*
  - `192.168.50.240/28 → 192.168.40.12`
  - `192.168.60.240/28 → 192.168.40.12`
  - `192.168.40.240/28 → 192.168.40.12`

#### Verification

- [ ] From a test VM on pve-01 tagged to VLAN 50, can reach the edge router and the internet
- [ ] From a test VM on pve-02 tagged to VLAN 60, same
- [ ] **From a test VM on pve-07 tagged to VLAN 50, same** — this checks pve-07's Flex host port and the shared inter-switch uplink, so do not skip it
- [ ] Delete test VMs

> **Blog note:** This phase rarely makes it into homelab writeups but is exactly the kind of L2 hygiene that breaks "production-grade" claims when skipped. Document your switch model and config — the next time you replace it, future-you will thank you.

---

> ### Project tracking
>
> Use YouTrack Cloud project `Homelab` (`HOMELAB`) and the [work breakdown](work-breakdown.md). Custom issue types are configured; the YouTrack MCP integration is connected. No tracker VM is required for Tier 0. Continue with Phase 0.3.

---

### Phase 0.3: VyOS BGP Fabric

**Goal:** Two VyOS routers running, peered with each other via iBGP, providing a VRRP next hop for the LoadBalancer routes on VLAN 40, ready to peer with Cilium speakers in Tier 2.

**Confirmed gateway correction (2026-09-12):** UniFi owns `192.168.40.1`; the planned VyOS VLAN 40 VIP is now `192.168.40.12`. Before assigning .12, confirm it is unused in UniFi and outside the DHCP range; no preexisting client MAC is needed for a DHCP-range exclusion. Proxmox and platform guests retain UniFi as their gateway. **Confirmed 2026-10-28:** UniFi also owns `.1` and is the gateway on VLANs 50 and 60, so VyOS runs a VRRP group on VLAN 40 only.

> **As built (2026-10-28, [HOMELAB-17](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-17)–[19](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-19)).** Both routers run VyOS `2026.10.07-0712-rolling` and are configured by the `vyos_router` Ansible role in [homelab-infra](https://github.com/DaltonBuilds/homelab-infra) (`ansible/playbooks/vyos-router.yaml`). That role is the source of truth for the configuration; 0.3b below shows the equivalent commands. Ansible reaches the routers over SSH through the Tailscale subnet router, which advertises `.10`/`.11` (never the VIP `.12`). Open Tier 2 decisions on LoadBalancer reachability and the peering path are tracked in [HOMELAB-42](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-42).

#### 0.3a — Provision both VyOS VMs

For each VyOS VM, use the Proxmox UI for this one (Terraform won't manage Tier 0 infrastructure — that would create the same circular dependency we're eliminating with Vault):

- [x] **bgp-01** (guest 100) on pve-01: 1 vCPU, 1GB RAM, 8GB disk, virtual NIC on `vmbr0` with untagged/native VLAN 40 and tagged VLANs 50/60 passed as a trunk (no Proxmox access VLAN tag). The trunk leaves room for VLAN 50/60 sub-interfaces; none are configured yet (see 0.3b). Boot from VyOS ISO.
- [x] **bgp-02** (guest 102) on pve-02: same specs
- [x] Install VyOS to disk on both (`install image` in the live ISO console)
- [x] On first reboot, set a different password on each router, establish SSH access, and add a known SSH public key using the bootstrap sequence below
- [x] Snapshot both VMs in Proxmox after verifying the fresh install and access (`fresh-install`) — gives you a clean restore point before VRRP/BGP changes
- [x] Run the same build on both routers. Rolling builds change between snapshots. bgp-02 was installed from an older ISO (`2026.09.17`) and upgraded on 2026-10-28 with `add system image <iso-url>` and a reboot; the ISO left in a VM's CD drive is not what it boots (disk is first in the boot order). `show system image` shows the installed images. The Ansible preflight refuses a router that is not on the pinned build.

**Validated console-to-SSH bootstrap (2026-09-20):** Proxmox noVNC did not provide usable paste into the VyOS text console. Do the short network setup in each VM's console, then use the workstation's terminal for the longer configuration. In Proxmox, check **VM → Hardware → Network Device**: bridge `vmbr0`, no Proxmox VLAN access tag. Check **host → System → Network**: `vmbr0` is VLAN aware. The switch path must carry native VLAN 40 and tagged VLANs 50/60. `vmbr0` alone does not prove the trunk is correct.

After `install image` and reboot, use the VyOS console on **bgp-01** (`.10`) and **bgp-02** (`.11`) respectively. Confirm both addresses are unused before assigning them. Set a unique password for each router during install, or change one from configuration mode with `set system login user vyos authentication plaintext-password '<unique-password>'`, followed by `commit` and `save`. Do not put passwords or private keys in Git. The commands below show bgp-01; substitute `.11` in both address lines for bgp-02.

```bash
configure
set interfaces ethernet eth0 address '192.168.40.10/24'
set protocols static route 0.0.0.0/0 next-hop 192.168.40.1
set service ssh port '22'
set service ssh listen-address '192.168.40.10'
commit
save
exit
```

The default route is needed for replies to a workstation on another VLAN, such as VLAN 10. Without it, both SSH and ping to the new router address timed out in the first deployment. From each VyOS console, confirm `show interfaces ethernet eth0` shows the assigned address and an up link, then ping `192.168.40.1`. From the workstation, run `ssh vyos@192.168.40.10` (or `.11`) and authenticate with that router's password. If it still times out, check the VM NIC, VLAN path, and UniFi policy before troubleshooting SSH credentials.

In the workstation terminal, read the **public** key (for example, `cat ~/.ssh/id_ed25519.pub`) and add it on both routers. For an `ssh-ed25519 AAAA... comment` line, the VyOS `type` is `ssh-ed25519` and the `key` value is **only** the middle `AAAA...` field; including the type or comment in `key` fails validation. Paste the full base64 field on one line:

```bash
configure
set system login user vyos authentication public-keys workstation type ssh-ed25519
set system login user vyos authentication public-keys workstation key '<base64-field-only>'
commit
save
exit
```

Open a new SSH session to each router to verify key login before relying on it. Take named fresh-install snapshots after this access check; a snapshot is a rollback point on that VM's storage, not a backup of the Proxmox host. Rolling back also restores the credentials saved in the snapshot.

#### 0.3b — Base VyOS configuration

Apply with Ansible from homelab-infra, standby router first:

```bash
mise exec -- ansible-playbook ansible/playbooks/vyos-router.yaml --check --diff --limit bgp-02
mise exec -- ansible-playbook ansible/playbooks/vyos-router.yaml --diff --limit bgp-02
mise exec -- ansible-playbook ansible/playbooks/vyos-router.yaml --diff
```

The role sends only the lines missing from the running config, commits them with a comment, and saves. A second run reports no changes. The equivalent configuration on **bgp-01**:

```bash
configure

# Hostname, and a resolver: without one the default time*.vyos.net NTP servers never resolve
set system host-name 'bgp-01'
set system name-server '192.168.40.1'

# Management is untagged/native VLAN 40 on eth0; UniFi stays the default gateway
set interfaces ethernet eth0 address '192.168.40.10/24'
set protocols static route 0.0.0.0/0 next-hop '192.168.40.1'

# LoadBalancer blocks UniFi routes to the VIP. Until BGP learns them, drop them here instead of
# looping back to UniFi through the default route. Distance 254 loses to any BGP route.
set protocols static route 192.168.40.240/28 blackhole distance '254'
set protocols static route 192.168.50.240/28 blackhole distance '254'
set protocols static route 192.168.60.240/28 blackhole distance '254'

# VRRP on VLAN 40 only: bgp-01 is master (priority 200), bgp-02 backup (priority 100)
set high-availability vrrp group VLAN40 interface 'eth0'
set high-availability vrrp group VLAN40 vrid '40'
set high-availability vrrp group VLAN40 priority '200'
set high-availability vrrp group VLAN40 address 192.168.40.12/24

# BGP: ASN 65000, iBGP to the other VyOS router
set protocols bgp system-as '65000'
set protocols bgp parameters router-id '192.168.40.10'
set protocols bgp neighbor 192.168.40.11 remote-as '65000'
set protocols bgp neighbor 192.168.40.11 description 'iBGP to bgp-02'
set protocols bgp neighbor 192.168.40.11 address-family ipv4-unicast

# eBGP peer groups, staged empty for the Tier 2 Cilium speakers (VyOS calls these peer-group)
set protocols bgp peer-group homelab-prod remote-as '65001'
set protocols bgp peer-group homelab-prod address-family ipv4-unicast
set protocols bgp peer-group homelab-dev remote-as '65002'
set protocols bgp peer-group homelab-dev address-family ipv4-unicast

commit
save
exit
```

SSH (`service ssh listen-address`) stays as set during the bootstrap. For **bgp-02**: host name `bgp-02`, address and router ID `192.168.40.11`, VRRP priority `100`, iBGP neighbor `192.168.40.10`.

**Changes from the original plan:**

- **No VLAN50/VLAN60 VRRP groups.** UniFi owns `.1` on those VLANs, so groups claiming those addresses would conflict with the gateway.
- **No VLAN 50/60 sub-interfaces (`.2`/`.3`) yet.** With a leg on those VLANs, VyOS would route between them and bypass UniFi's inter-VLAN firewall. How the Tier 2 speakers peer (sub-interfaces with VyOS firewall rules, multihop over VLAN 40, or UniFi as a BGP peer) is decided in [HOMELAB-42](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-42).
- **`peer-group`, not `neighbor-group`.** `neighbor-group` is not VyOS syntax, so VyOS rejects the `set` command. Neighbors and peer groups also need `address-family ipv4-unicast` to exchange IPv4 routes.
- **Resolver and blackholes added**, for the reasons in the comments above.

#### 0.3c — Verify BGP fabric

`vyos-router-verify.yaml` checks hostname, VRRP group and priority, the default route via UniFi, the blackholes and name resolution, plus the MASTER/BACKUP roles, which router holds the VIP, and iBGP in both directions. Results on 2026-10-28:

- [x] SSH to bgp-01: `show ip bgp summary` — confirms iBGP session to bgp-02 is `Established`
- [x] SSH to bgp-02: same
- [x] `show vrrp` on both — confirms bgp-01 is master and bgp-02 is backup for the VLAN40 group
- [x] `ping 192.168.40.12` succeeds from a VLAN 40 host (pve-01), whose ARP entry resolves the VIP to bgp-01's NIC. The workstation reaches the routers over Tailscale, which deliberately does not route the VIP.
- [x] Test failover: power off bgp-01 in Proxmox → bgp-02 becomes VRRP master → `ping 192.168.40.12` resumes. **Measured 3.53 s** with a 0.2 s ping from pve-02: within the 5 s gate. The default 1 s advertisement interval gives about 3 × 1 s plus skew ≈ 3.6 s; shorten `advertise-interval` if faster failover is needed. Power bgp-01 back on: it preempts back to master with no lost pings, and iBGP re-establishes within about 30 s.
- [x] Keep all Proxmox host gateways at `192.168.40.1` (UniFi); do not move them to the VyOS VIP.

After a silent peer loss, iBGP stays listed as up until its hold timer expires (180 s by default). That is expected: BGP plays no part in VIP failover.

> **Blog note — VRRP vs ECMP:** A more sophisticated production setup uses ECMP with both routers active simultaneously rather than VRRP active/passive. For homelab scale, VRRP is dramatically simpler to reason about and the failover latency is acceptable. Document this tradeoff in an ADR — it's exactly the kind of "I considered X but chose Y because" reasoning interviewers probe.

---

### Phase 0.4: Vault VM Provisioning (Bootstrap Mode)

**Goal:** Three Vault VMs (vault-01/02/03) running Ubuntu Server 26.04.1, hardened baseline, OpenBao binary installed (pinned 2.6.x), ready to initialize.

> **Bootstrap pragmatism:** These three VMs are provisioned by Ansible (`homelab-infra` `vault-vm.yaml`), not Terraform. Reason: Terraform will be Vault-authenticated starting in Tier 1, and the Vault that authenticates it has to exist first. Plain Ansible over SSH has no such dependency. After Tier 0 completes, OpenTofu imports these VMs (never recreates them) and all future provisioning, including replacing or scaling them, goes through Terraform-with-Vault. *(2026-10-28 — HOMELAB-21)* *(Originally hand-provisioned in the Proxmox UI.)*

> **OpenBao naming convention (read once — applies to the whole doc):** The secrets server is **OpenBao** (Linux Foundation fork of HashiCorp Vault, API-compatible — ADR-006). Everything else keeps the familiar Vault naming on purpose: hostnames stay `vault-01/02/03`, DNS stays `vault.homelab.internal`, `pass` paths stay `homelab/vault/*`, and prose references to "Vault" / "the Vault tier" mean this OpenBao cluster. Only three things differ day-to-day: the CLI is **`bao`**, the systemd unit is **`openbao`**, and config lives in **`/etc/openbao/`**. Env vars stay `VAULT_*` throughout — the `bao` CLI falls back to them when `BAO_*` is unset, and every downstream client (Terraform provider, Ansible `hashi_vault`, ESO, cert-manager, cosign) expects them anyway.

#### 0.4a — Create the three Vault VMs

For each (specs are identical):

| VM         | Hypervisor | vCPU | RAM | Disk | IP             |
| ---------- | ---------- | ---- | --- | ---- | -------------- |
| vault-01   | pve-01  | 2    | 2GB | 20GB | 192.168.40.20  |
| vault-02   | pve-02  | 2    | 2GB | 20GB | 192.168.40.21  |
| vault-03   | **pve-03** *(2026-10-28: renumbered; vault-02 was here)* | 2    | 2GB | 20GB | 192.168.40.22  |

> **One Raft node per hypervisor *(v5.4 — ADR-011)*.** One node moved off pve-01 to pve-03 so no single hypervisor hosts two of the three OpenBao nodes; on 2026-10-28 the names were renumbered so `vault-0N` lives on `pve-0N`. Do not "simplify" this back onto pve-01 when creating the VMs — the whole point of the Tier 1 single-host-loss drill is that this spread holds. `mgmt-02` moves to pve-07 in the same change.

*(2026-10-28 — HOMELAB-22: replaces the hand-built ISO install.)* `homelab-infra` `ansible/playbooks/vault-vm.yaml`, one node at a time (vault-03, then vault-02, then vault-01). See that repo's README for details.

- [x] Stage the pinned Ubuntu 26.04 cloud image (serial `20261016`) on each host and verify its SHA256 against Ubuntu's `SHA256SUMS`
- [x] `qm create` guests 120/121/122 on `local-lvm`, with Proxmox cloud-init: `dalton` user, workstation SSH key, no password, so password SSH auth stays off
- [x] Attach per-VM `cicustom` snippets: a static network config matched by MAC (see the gotcha above), and vendor data that installs `qemu-guest-agent` on first boot
- [x] Grow the disk to 20GB, boot, wait for first-boot cloud-init via the guest agent
- [x] Over SSH: apt dist-upgrade, reboot, confirm the agent, check the trusted SSH host key against the key read through the agent, require key-only SSH

#### 0.4b — Baseline OS hardening

*(2026-10-28 — HOMELAB-26/27)* Implemented by `homelab-infra` `ansible/playbooks/vault-baseline.yaml` (role `vault_baseline`), one node at a time, checked by `vault-verify.yaml`. The commands below are the reference for what it does. Differences:

- The cloud image already ships without swap, with chrony, and with password SSH off. The role holds those and adds the rest.
- SSH settings go in a drop-in, `/etc/ssh/sshd_config.d/10-homelab-hardening.conf`, which wins over the image's `60-cloudimg-settings.conf`. On Ubuntu the unit is `ssh`, not `sshd`.
- The 8201 peer rule is three single-address rules; UFW does not accept the comma-separated source below.
- Allowed and denied paths were tested with temporary listeners: 8200 open from VLAN 10 and 40; 8201 open from a peer; 8201 refused from the workstation and from pve-01; other ports refused.


```bash
# Hostname (already set via cloud-init, verify)
hostnamectl

# Disable swap (Vault recommendation — prevent secrets paging to disk)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# SSH hardening (already mostly done by cloud-init; verify)
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# Time sync (Vault TLS + Raft consensus is time-sensitive)
sudo timedatectl set-timezone America/Denver
sudo systemctl enable --now chrony

# Firewall — Vault VMs only accept SSH from VLAN 40, Vault API/cluster from VLAN 40
# (Note: this is OK to use on Vault VMs because they're NOT k8s nodes; Cilium eBPF
# conflict only applies inside the cluster. Defense-in-depth on the Vault tier is appropriate.)
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.40.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.40.0/24 to any port 8200 proto tcp  # Vault API
sudo ufw allow from 192.168.10.0/24 to any port 8200 proto tcp  # workstation → Vault API (v5.1: was missing; every Tier 0 `bao` command runs from here)
sudo ufw allow from 192.168.50.0/24 to any port 8200 proto tcp  # homelab-prod → Vault
sudo ufw allow from 192.168.60.0/24 to any port 8200 proto tcp  # homelab-dev → Vault
sudo ufw allow from 192.168.40.20,192.168.40.21,192.168.40.22 to any port 8201 proto tcp  # Raft cluster (inter-node)
sudo ufw enable
```

#### 0.4c — Install OpenBao binary

*(2026-10-28 — HOMELAB-26/27)* Implemented by the same playbook: **OpenBao 2.6.5**, pinned by version and SHA256 in `group_vars/vault.yaml`, held with `dpkg --set-selections`. The release's `checksums.txt` was verified with its Sigstore bundle (`cosign verify-blob`) against OpenBao's GitHub release workflow. The commands below are the manual equivalent.

> **What the package does:** `postinst` creates the `openbao` user, a self-signed TLS key/cert in `/opt/openbao/tls` and an empty `/opt/openbao/data`, and does **not** enable or start the service. The unit's `CapabilityBoundingSet=CAP_SYSLOG` leaves out `CAP_IPC_LOCK` because OpenBao 2.0 removed mlock support. See the note in 0.5a.

On each Vault VM:

```bash
# OpenBao ships signed .deb packages on its GitHub releases (no vendor apt repo).
# Pin the version explicitly — upgrades happen deliberately, never via blanket
# `apt upgrade`. Check https://github.com/openbao/openbao/releases for the
# latest 2.6.x patch release before starting, and use that.
BAO_VERSION="2.6.0"

# The asset is openbao_<version>_linux_amd64.deb, not bao_… (2026-10-28).
wget "https://github.com/openbao/openbao/releases/download/v${BAO_VERSION}/openbao_${BAO_VERSION}_linux_amd64.deb"
wget "https://github.com/openbao/openbao/releases/download/v${BAO_VERSION}/checksums.txt"
grep " openbao_${BAO_VERSION}_linux_amd64.deb$" checksums.txt | sha256sum -c -

sudo dpkg -i "openbao_${BAO_VERSION}_linux_amd64.deb"

# The package installs the `bao` binary, an `openbao` system user/group, config
# at /etc/openbao/openbao.hcl, and an `openbao.service` systemd unit.
# Service is installed but not enabled yet — we need to write config first
sudo systemctl disable openbao
```

> **Air-gap note:** The download-verify-install flow (vs. a live apt repo) is itself the air-gapped delivery pattern. Once Garage exists (Tier 1), vendor the pinned `.deb` + `checksums.txt` into a bucket so a Vault-tier rebuild never depends on GitHub being reachable.

#### Verification

- [ ] All three Vault VMs reachable via SSH from workstation
- [ ] `bao version` on each shows the pinned 2.6.x version, identical across all three
- [ ] `ufw status` on each shows the expected rules
- [ ] `timedatectl` shows synced clocks within a few hundred ms across all three

---

### Phase 0.5: Vault HA Cluster Initialization

**Goal:** Vault HA cluster operational with Raft storage and Shamir-key unseal. We migrate to GCP KMS auto-unseal in Phase 0.6 — initialize with Shamir first so the migration is exercised, not assumed.

> **Why Shamir first, then migrate to auto-unseal:** Practicing the migration is the whole point. Going straight to auto-unseal hides the failure modes and the recovery procedure. The migration from Shamir → auto-unseal is the same operation you'd run to *change* KMS providers in the future (e.g., GCP KMS → AWS KMS for a disaster scenario, or rotating the KMS key). It's a high-value rehearsal.

#### Bootstrap transport *(2026-10-29 — HOMELAB-31)*

The earlier sample mixed schemes. It disabled listener TLS but advertised `https://` API addresses, and joined over `http://`. The bootstrap settings are now:

- **Listener: plain HTTP (`tls_disable = 1`) until Phase 0.7d.** The cluster's real certificate comes from its own PKI, which doesn't exist yet. The package's self-signed pair in `/opt/openbao/tls` isn't used. Adopting it would mean reissuing it with IP SANs and distributing a CA that 0.7d replaces a few days later anyway.
- **`api_addr` and every `retry_join` use `http://`**, so they match the listener.
- **`cluster_addr` stays `https://`.** OpenBao ignores its scheme: Raft and request forwarding on 8201 always use TLS with cluster-generated certificates, whatever the listener's TLS setting.
- **No secrets cross the network over HTTP.** Init, unseal and root-token login run on the node against `http://127.0.0.1:8200`, reached over SSH. Init output goes over that SSH session straight into `pass` (0.5b).
- **Narrow the API firewall for bootstrap.** Phase 0.4 opened 8200 to VLANs 10, 40, 50 and 60 (`vault_baseline_api_sources`). Until 0.7d, a plaintext API should reach only VLAN 40 and the workstation's VLAN 10. 0.7d re-adds 50 and 60.
- **No `disable_mlock` line.** OpenBao 2.0.0 removed mlock support ([GH-363](https://openbao.org/docs/release-notes/2-0-0)), and 2.6.5's `bao operator diagnose` reports `disable_mlock` as an unknown field. That is also why the packaged unit has no `CAP_IPC_LOCK`. Swap off (0.4b) and the unit's `MemorySwapMax=0` keep secrets from paging to disk. Don't grant `CAP_IPC_LOCK` in a drop-in: OpenBao's known-issues page warns it can break integrated storage. *(Corrected 2026-10-29; the first draft set `disable_mlock = true`.)*

Ansible (`vault_baseline` in homelab-infra) templates this file, keeps the data directory and firewall in shape, and starts the service. Init, unseal and `bao audit enable` stay manual; Ansible never handles shares or tokens.

#### 0.5a — Vault configuration file (each node)

`/etc/openbao/openbao.hcl` on each Vault VM, templated by Ansible. It replaces the package's default file. Per node, only `api_addr`, `cluster_addr` and `node_id` change:

```hcl
# /etc/openbao/openbao.hcl  (vault-01 example)

ui            = true
cluster_addr  = "https://192.168.40.20:8201"   # scheme ignored; cluster traffic is always TLS
api_addr      = "http://192.168.40.20:8200"    # https:// from Phase 0.7d

listener "tcp" {
  address         = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"
  # Plain HTTP until Phase 0.7d issues the cluster's certificate from its own PKI.
  # Secret-bearing commands use 127.0.0.1 over SSH only.
  tls_disable = 1
}

storage "raft" {
  path    = "/opt/openbao/data"
  node_id = "vault-01"

  retry_join {
    leader_api_addr = "http://192.168.40.20:8200"
  }
  retry_join {
    leader_api_addr = "http://192.168.40.21:8200"
  }
  retry_join {
    leader_api_addr = "http://192.168.40.22:8200"
  }
}

telemetry {
  prometheus_retention_time = "30s"
  disable_hostname           = true
}

log_level = "info"
```

The `retry_join` blocks are identical on all three nodes. Each node tries every listed address, including its own, and joins whichever one answers as an initialized leader, so the order doesn't matter.

- [ ] `/opt/openbao/data` on each node, owned by `openbao`, mode 0750. The package creates it; Ansible asserts the owner and mode.
- [ ] Narrow `vault_baseline_api_sources` to VLANs 40 and 10 (see "Bootstrap transport").
- [ ] Roll out with `vault-baseline.yaml`: `--check`, then push the config to the canary vault-03 → vault-02 → vault-01 with the service still disabled. Then set `vault_baseline_openbao_enabled: true` and start all three. Start order doesn't matter: nothing is initialized yet, and init happens on vault-01 only.
- [ ] Each node: `systemctl is-active openbao` → `active`; `journalctl -u openbao` shows no config or permission errors. Sealed and uninitialized is expected at this point.

#### 0.5b — Initialize the cluster (vault-01 only)

Run init on vault-01 against its localhost listener, over SSH from the workstation. The output travels inside the SSH session, is held only in a shell variable, and goes into `pass` (GPG-encrypted) before the variable is cleared. It is never written to disk in plaintext on either machine.

> **Never pipe init straight into `pass` *(2026-10-30 — HOMELAB-32)*.** The first attempt did, on a workstation without `pass`. zsh still ran the `ssh` side of the pipeline, so vault-01 initialized and the shares went into a closed pipe. With no keys, the only fix was resetting the never-used data directory. Holding the output in a variable means a failing `pass` step loses nothing: fix it and pipe `"$OUT"` again.

```bash
# From the workstation. Use a plain terminal: no session recording, no AI-assisted shell.

# 1. Prove the store works first (needs pass + a GPG key; brew install pass pinentry-mac)
echo test | pass insert -m homelab/smoke && pass show homelab/smoke && pass rm -f homelab/smoke
pass ls homelab/vault-init-shamir 2>/dev/null && echo "STOP: entry exists"   # expect no output

# 2. vault-01 must be uninitialized
ssh dalton@192.168.40.20 'VAULT_ADDR=http://127.0.0.1:8200 bao status | grep Initialized'   # expect false

# 3. Init, store, check without printing, clear
OUT=$(ssh dalton@192.168.40.20 'VAULT_ADDR=http://127.0.0.1:8200 bao operator init -key-shares=5 -key-threshold=3 -format=json') \
  && printf '%s' "$OUT" | pass insert -m homelab/vault-init-shamir \
  && pass show homelab/vault-init-shamir | jq -e '.unseal_keys_b64 | length == 5' >/dev/null \
  && echo ok && unset OUT
```

No `ok`? **Keep the terminal open.** `$OUT` still holds the keys; fix the problem and rerun only the `printf … | pass insert` line. Back up the GPG key too (`gpg --export-secret-keys --armor <KEY-ID>` to offline media in the safe). Without it the `pass` entry is unreadable, and the paper copy holds only 3 of the 5 shares.

> **CRITICAL — this entry is the cluster's only key:** it contains 5 unseal keys + the initial root token. Until Phase 0.6 migrates to auto-unseal, these unseal keys are the *only* way to bring Vault back up after a restart.
>
> **Storage plan:** (1) GPG-encrypted in `pass` under `homelab/vault-init-shamir` (done by step 3 above; confirm with `pass ls homelab`, not `pass show`). (2) Print a paper copy of unseal keys 1, 2, 3 and store it in a physical safe; print from an offline step, not a shared printer queue. (3) After the Phase 0.6 migration, archive: these Shamir keys are superseded by the auto-unseal recovery keys.

#### 0.5c — Unseal all three nodes

```bash
# On each Vault VM in turn (ssh in first): vault-01, then vault-02 and vault-03 once retry_join has joined them
export VAULT_ADDR=http://127.0.0.1:8200

bao operator unseal   # no argument: it prompts and the share never reaches shell history
bao operator unseal
bao operator unseal

bao status
# Expect: Sealed=false, HA Enabled=true, Raft Applied Index increasing
```

> **Shamir means manual unseal after every restart,** including restarts from Ansible runs and PVE host reboots, until Phase 0.6.

#### 0.5d — Verify Raft cluster health

```bash
# On vault-01, over SSH
export VAULT_ADDR=http://127.0.0.1:8200
bao login   # no argument: prompts for the initial root token

bao operator raft list-peers
# Expect three voters: one leader, two followers

rm -f ~/.vault-token   # bao login caches the root token here; don't leave it on the node
```

#### 0.5e — Enable the file audit device *(v5.1 — gap fix)*

Later tiers assume an audit trail exists (Phase 1.6's OTP verification, the Tier 1/2 gates, the Sloth SLO on `vault_audit_log_request_failure`) — but nothing previously enabled one. Enable it now, immediately after init, so everything from PKI bootstrap onward is on the record.

> **Declared in config, not enabled over the API *(2026-10-30 — HOMELAB-34)*.** OpenBao 2.6 rejects `bao audit enable` with *"cannot enable audit device via API; use declarative, config-based audit device management instead"*. The device goes in `openbao.hcl`, identical on every node. The active node applies it at startup or on SIGHUP. `systemctl reload openbao` sends SIGHUP and does **not** reseal, so no unseal is needed. Ansible's `vault_baseline` templates the stanza, creates the directory and reloads changed nodes.

```hcl
# In /etc/openbao/openbao.hcl on all three nodes (Ansible template)
audit "file" "file" {
  description = "Local file audit log, rotated by logrotate (HOMELAB-34)"
  options {
    file_path = "/opt/openbao/audit/audit.log"
  }
}
```

```bash
# Audit-log directory on ALL three nodes (Ansible; the active node writes its own copy)
sudo install -d -o openbao -g openbao -m 0750 /opt/openbao/audit
sudo systemctl reload openbao   # Ansible does this when the config changes
sudo journalctl -u openbao | grep "enabled audit backend"   # expect path=file/ type=file
```

> **Failure semantics — know this before it bites:** with a single audit device, if OpenBao cannot write to it (disk full, permissions), it **blocks all requests** rather than proceed unaudited. That is the compliance-correct behavior — and the reason the Vault-VM disk alerts in Phase 3.5e are not optional. Keep audit-disk headroom alerting tight.

Logrotate on each node (audit logs grow fast; a HUP makes OpenBao reopen the file). Ansible's `vault_baseline` installs this file too (HOMELAB-34). The packaged unit's `ExecReload` sends SIGHUP to the main process only, so the rule uses `systemctl reload` rather than `systemctl kill`, which signals the whole cgroup *(2026-10-29)*:

```bash
sudo tee /etc/logrotate.d/openbao-audit << 'LOGEOF'
/opt/openbao/audit/audit.log {
  daily
  rotate 14
  compress
  delaycompress
  missingok
  notifempty
  create 0600 openbao openbao
  postrotate
    if systemctl is-active --quiet openbao; then systemctl reload openbao; fi
  endscript
}
LOGEOF
```

Downstream: the raw audit log ships to Loki via Alloy on the substrate VMs (Phase 3.5a) and joins the immutable audit-retention story (3.12). Secrets never appear in it — request/response fields are HMAC'd by design.

#### Verification

- [ ] `bao status` on all three nodes: unsealed, HA enabled
- [ ] `bao operator raft list-peers`: 3 voters listed
- [ ] Kill the Raft leader (e.g., `sudo systemctl stop openbao` on vault-01) — a new leader is elected within ~5 seconds. Restart vault on vault-01 and confirm it rejoins as a follower.
- [ ] `vault-init.json` encrypted in `pass` AND a paper copy of 3 unseal keys exists physically
- [ ] `bao audit list` shows the file device (or the active node's journal shows `enabled audit backend: path=file/`); entries appear in `/opt/openbao/audit/audit.log` as you run commands; logrotate config present on all three nodes

---

### Phase 0.6: Migrate to GCP KMS Auto-Unseal

**Goal:** Vault no longer requires manual unseal after restarts. Unseal happens automatically using a GCP Cloud KMS key. The Shamir unseal keys from Phase 0.5 become **recovery keys**.

> **Reconciled 2026-10-30 (HOMELAB-44) against [OpenBao's seal docs](https://openbao.org/docs/concepts/seal/) and [gcpckms docs](https://openbao.org/docs/configuration/seal/gcpckms/).** Corrections to the earlier draft:
> - **Migration order:** standbys go first, one at a time, with `-migrate`. Then the active node steps down and a migrated standby performs the migration. The old draft restarted the active node first.
> - **Recovery keys:** the existing shares become the recovery keys; no new ones are generated.
> - **Status:** expect `Seal Type gcpckms`, `Recovery Seal Type shamir`.
> - **Permissions:** the seal also needs `cloudkms.cryptoKeys.get`, which `roles/cloudkms.cryptoKeyEncrypterDecrypter` lacks, so the binding uses a three-permission custom role.
> - **Secrets:** shares are never typed on the command line, and the SA key never goes through `/tmp`. Ansible installs it from `pass`.
> - **Portability:** the script runs on macOS.

> **Recovery keys cannot unseal.** They authorize operations like `bao operator generate-root`, but they can't decrypt the root key. After this phase, unsealing depends on GCP KMS being reachable, the key versions existing and the service-account key being valid. If any of those fails, a restarted node stays sealed and no key you hold will open it. Running nodes keep serving. The accepted-risk record and the per-failure runbook are in 0.6f.

**Decisions (HOMELAB-43):**
- **Project:** a dedicated GCP project, `daltonbuilds-homelab-vault` (number 598884619232; IDs are global and `homelab-vault` was taken). If the unseal SA key leaks, nothing else lives there. Created 2026-10-30.
- **Tooling:** the GCP resources come from a checked-in, idempotent `gcloud` script in homelab-infra (`gcp/vault-kms.sh`, HOMELAB-45/46). Tier 1 [1.3] imports them into OpenTofu, as it does for the Ansible-created vault VMs.
- **Credential:** one SA JSON key. Workload Identity Federation with X.509 removes the long-lived key, but it needs this cluster's PKI (Phase 0.7). Tracked in Future Upgrades.

#### 0.6a — Create the project and KMS key (HOMELAB-45)

The script does the following; re-running it changes nothing:

```bash
GCP_PROJECT=daltonbuilds-homelab-vault
GCP_REGION=us-central1

gcloud projects create "$GCP_PROJECT" --name="Homelab Vault"
gcloud billing projects link "$GCP_PROJECT" --billing-account=<BILLING-ACCOUNT-ID>
gcloud services enable cloudkms.googleapis.com --project="$GCP_PROJECT"

gcloud kms keyrings create vault-unseal --location="$GCP_REGION" --project="$GCP_PROJECT"

# Next rotation in 90 days. BSD date (macOS) first, GNU date as the fallback.
NEXT=$(date -u -v+90d +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '+90 days' +%Y-%m-%dT%H:%M:%SZ)
gcloud kms keys create vault-unseal-key \
  --location="$GCP_REGION" --keyring=vault-unseal --project="$GCP_PROJECT" \
  --purpose=encryption --protection-level=software \
  --rotation-period=90d --next-rotation-time="$NEXT"
```

> **Never disable or destroy an old key version.** Rotation adds a new primary version. OpenBao keeps decrypting with the version that originally wrapped its root key, so destroying that version is permanent loss of the cluster. Destruction is scheduled (a waiting period applies), and a scheduled version can be restored during that window (0.6f).

#### 0.6b — Least-privilege service account (HOMELAB-46)

```bash
SA=vault-unseal-sa@${GCP_PROJECT}.iam.gserviceaccount.com
gcloud iam service-accounts create vault-unseal-sa --display-name="OpenBao auto-unseal" --project="$GCP_PROJECT"

# Exactly what the gcpckms seal uses: encrypt, decrypt, and key metadata at startup
gcloud iam roles create vaultUnseal --project="$GCP_PROJECT" --title="OpenBao auto-unseal" \
  --permissions=cloudkms.cryptoKeyVersions.useToEncrypt,cloudkms.cryptoKeyVersions.useToDecrypt,cloudkms.cryptoKeys.get

# Bound on the one key only. No project-level roles for this SA.
gcloud kms keys add-iam-policy-binding vault-unseal-key \
  --location="$GCP_REGION" --keyring=vault-unseal --project="$GCP_PROJECT" \
  --member="serviceAccount:${SA}" --role="projects/${GCP_PROJECT}/roles/vaultUnseal"
```

The JSON key is the one credential that lives on the Vault VMs. Create it straight into `pass`, held in a shell variable first (the Phase 0.5b lesson):

```bash
# Plain terminal: no session recording, no AI-assisted shell
KEY=$(gcloud iam service-accounts keys create - --iam-account="$SA" --project="$GCP_PROJECT") \
  && printf '%s' "$KEY" | pass insert -m homelab/vault/gcp-kms-sa \
  && pass show homelab/vault/gcp-kms-sa | jq -e '.type == "service_account"' >/dev/null \
  && echo ok && unset KEY
```

> **Defense-relevant note:** this service account has *exactly three* permissions on *exactly one* key. If the JSON key leaks, an attacker can encrypt and decrypt blobs with that key. They can't list other resources, escalate or pivot, and with no network path to the cluster they can't use the key against it. Rotate the SA key on a schedule: create a new key, redeploy via Ansible, restart nodes one at a time (each auto-unseals), then delete the old key.

#### 0.6c — Install the credential and pre-flight every node (HOMELAB-47)

`vault_baseline` installs `/etc/openbao/gcp-kms.json` (`openbao:openbao 0400`) on all three nodes from `pass` at run time (`lookup('pipe', 'pass show homelab/vault/gcp-kms-sa')`, with `no_log: true`). The key never sits in a workstation file or `/tmp`. Verify checks presence, owner, mode and checksum, never content.

Before touching the running seal, prove each node can reach KMS and encrypt and decrypt with it. `vault-kms-preflight.yaml` runs a **throwaway OpenBao server** on each node as a transient systemd unit (loopback ports 18200/18201, Raft in a scratch directory, the gcpckms seal). Initializing it makes KMS encrypt a root key, and restarting it must auto-unseal, which makes KMS decrypt. It then removes everything and checks that all three nodes hold the same credential. The running cluster isn't touched:

```bash
mise exec -- ansible-playbook ansible/playbooks/vault-kms-preflight.yaml
# expect, per node: seal type gcpckms, initialized True, sealed False after restart
```

> **Not `bao operator diagnose` *(2026-11-08)*.** In OpenBao 2.6.5, diagnose's `setSeal()` never assigns `barrierWrapper`, so "Check Autounseal Encryption" panics with a nil pointer for every auto seal. It only works for Shamir, where the check is skipped.

> **gpg-agent needs a pinentry** for Ansible's `pass` lookup: `pinentry-program /opt/homebrew/bin/pinentry-mac` in `~/.gnupg/gpg-agent.conf`. Without it GPG fails with "No such file or directory".

#### 0.6d — The `seal` stanza (Ansible template)

A per-host variable, `vault_baseline_openbao_seal: gcpckms` (default `shamir`), adds this block to `openbao.hcl`:

```hcl
seal "gcpckms" {
  credentials = "/etc/openbao/gcp-kms.json"
  project     = "daltonbuilds-homelab-vault"
  region      = "us-central1"
  key_ring    = "vault-unseal"
  crypto_key  = "vault-unseal-key"
}
```

A seal change takes effect only on **restart**; a reload doesn't apply it. The role never restarts OpenBao, so each node gets the stanza as one step of 0.6e.

> **OpenBao seal deprecation gate (v5.1):** the built-in `gcpckms` seal is **deprecated in OpenBao 2.6 and removed in 2.7**; from 2.7 it exists only as an external KMS plugin (openbao-plugins). This build pins 2.6.x, where the stanza works as-is. **Migrating to the external plugin is a hard prerequisite for any upgrade past 2.6.x.** It's the same seal-migration operation rehearsed here. Tracked in Future Upgrades. Related caution: OpenBao 2.5.0 shipped a seal-breaking bug (fixed in 2.5.1). Always pin exact versions and rehearse upgrades on a scratch single-node instance first.

#### 0.6e — Perform the seal migration (HOMELAB-48)

Prerequisites: Phase 0.5 verified, including the failover test; 0.6c passed on all three nodes; you're on the LAN with the Shamir shares in `pass`. Expect a short period without an active node when the leader steps down.

```bash
# 0. Backup and plan (owner, root token; snapshot stays off the nodes)
#    bao operator raft snapshot save → store it safely; record size and time only
#    bao status on each node → note which one is active

# 1. Each STANDBY, one at a time:
ansible-playbook ansible/playbooks/vault-baseline.yaml --limit <standby> -e vault_baseline_openbao_seal=gcpckms
ssh <standby> 'sudo systemctl restart openbao'
ssh -t <standby> 'VAULT_ADDR=http://127.0.0.1:8200 bao operator unseal -migrate'   # ×3, prompted; Shamir shares
#    Confirm unsealed and back as a follower before the next standby.

# 2. Step down the ACTIVE node (owner, root token); a migrated standby takes over and migrates
ssh -t <active> 'export VAULT_ADDR=http://127.0.0.1:8200; bao login; bao operator step-down; rm -f ~/.vault-token'
#    Watch the new active node's journal for seal migration success.

# 3. The old active node: apply the stanza, restart, and it auto-unseals
ansible-playbook ansible/playbooks/vault-baseline.yaml --limit <old-active> -e vault_baseline_openbao_seal=gcpckms
ssh <old-active> 'sudo systemctl restart openbao'

# 4. Every node
bao status    # Seal Type gcpckms, Recovery Seal Type shamir, Sealed false
```

> **Expect `500`s on migrated standbys *(seen 2026-11-08, HOMELAB-48)*.** Between a standby's `unseal -migrate` and the active node's migration, that standby answers `sys/seal-status` and `sys/health` with 500 *"barrier seal type of shamir does not match loaded type of gcpckms"*. It's unsealed and replicating Raft meanwhile; the error clears when the active node migrates. On this cluster: about 0.56 s without a leader at step-down, migration took 0.37 s, and the old active node auto-unsealed 0.74 s after its restart.
>
> The pre-migration Raft snapshot was skipped deliberately on 2026-11-08 because the cluster held no data. Take it whenever the cluster holds real secrets.

Then set `vault_baseline_openbao_seal: gcpckms` in `group_vars/vault.yaml`, check that a repeat `--check` shows no changes, and run `vault-verify.yaml`.

#### 0.6f — Recovery keys and the KMS-loss runbook (HOMELAB-49)

- [ ] The Shamir shares are now the **recovery keys**: `pass mv homelab/vault-init-shamir homelab/vault/recovery-keys` (the entry still holds the initial root token too) and relabel the paper copy in the safe. Same values; there are no new keys to capture.
- [ ] Record the accepted risk (ADR-006 amendment): unsealing now depends on GCP KMS, and recovery keys cannot unseal.
- [ ] Runbook, by failure, in [OpenBao auto-unseal recovery](openbao-unseal-recovery.md):
  - internet or GCP outage: running nodes keep serving; don't restart healthy nodes; restarted ones unseal once KMS is reachable again;
  - SA key revoked or expired: new key (0.6b), redeploy via Ansible, restart one node at a time;
  - key version scheduled for destruction: restore it within the waiting period;
  - project deleted: undelete within its recovery window;
  - permanent key loss: the data can't be recovered, **Raft snapshots included**, because a snapshot needs the same seal. Re-initialize and re-enter secrets from their sources. Protect the key, not the backups.

#### Verification (HOMELAB-50)

- [ ] Power off all three Vault VMs simultaneously, wait 30 seconds, power them back on. They auto-unseal without any manual intervention; record boot-to-unsealed time per node; three voters and one leader return.
- [ ] Restart one standby's service: it auto-unseals and rejoins. Stop the active node: a new leader within about 5 s; the old one restarts and auto-unseals.
- [ ] `bao status` shows `Seal Type gcpckms` and `Recovery Seal Type shamir` on every node
- [ ] Audit log still writing on the active node; rotation still works
- [ ] Recovery keys safely stored in two places (encrypted digital + physical paper), relabelled
- [ ] Running version is pinned 2.6.x (built-in `gcpckms` seal still present; the seal-plugin migration is a hard gate before any 2.7+ upgrade; see Future Upgrades)

---

### Phase 0.7: PKI — Offline Root, OpenBao Intermediate, TLS Listener

**Goal:** OpenBao becomes the homelab's internal certificate authority, and its own API moves from the Phase 0.5 plain-HTTP bootstrap to TLS with a certificate it issues and renews itself. Later tiers depend on this: cert-manager's Vault issuer and ESO (Tier 2), node and agent trust at `/etc/ssl/certs/homelab-root-ca.pem` (Tiers 1–3), and `https://vault.homelab.internal:8200`.

> **Reconciled 2026-11-08 (HOMELAB-52)** with the HOMELAB-51 decisions and what Phases 0.5–0.6 taught us. Each correction was checked against OpenBao 2.6.5 on a scratch dev server. Corrections to the earlier draft:
> - **The root is offline.** The draft generated it inside OpenBao (`pki_root`) and then "disabled the mount until rotation time". **`bao secrets disable` deletes the mount's data, keys included**, so that would have destroyed the root key. Disabling never "parks" a CA. The root is now made outside OpenBao by a ceremony script (0.7b), following [OpenBao's PKI considerations](https://openbao.org/docs/secrets/pki/considerations/).
> - **ECDSA, not Ed25519** (below).
> - **The listener certificate gets its own role.** The draft asked `internal-services` (`max_ttl=24h`) for `ttl=720h`. OpenBao doesn't reject that; it silently caps the TTL at `max_ttl`, so the cluster would have served a 24-hour certificate that nobody renewed.
> - **No key material in `/tmp`, in `scp` or in workstation files.** No root token on the command line, and no administration over plain HTTP to `192.168.40.20`.
> - **One rolling restart, not two.** `leader_ca_cert_file` points at the CA chain, not the server bundle.
> - **Localhost operations move to `https://127.0.0.1:8200`**, so the certificate carries `127.0.0.1` and `localhost`.
> - **AIA/CRL URLs use the cluster name**, not one node over HTTP.
> - **No `tls_auto_reload`.** OpenBao 2.6.5 warns `unknown or unsupported field tls_auto_reload` and ignores it, and the listener keeps serving the old certificate after the file changes. **SIGHUP (`systemctl reload openbao`) reloads it** without a restart or reseal. Renewal (0.7e) relies on that.

**Decisions (HOMELAB-51, HOMELAB-52):**

- **Offline root, OpenBao intermediate.** The root key is generated once on the workstation, signs the intermediate, and then lives only encrypted: in `pass` and in the safe. The intermediate key is generated inside OpenBao and never leaves it. Day-to-day issuance uses only the intermediate.
- **ECDSA P-384 root; P-256 intermediate and leaves, in every role.** Not Ed25519: browser support for Ed25519 certificates is still unreliable, and later tiers serve web UIs with these certificates (OpenBao, Grafana, Keycloak). P-384 suits the one long-lived key; P-256 is fast, universally supported, and enough for certificates that live 24 hours to 5 years.
- **`tls_min_version = "tls13"`.** Every planned client supports TLS 1.3: the Go stack (cert-manager, ESO, the OpenTofu provider, Alloy, `bao` itself) and Python (Ansible's `hashi_vault`). There is no legacy client to accommodate. Verified: `openssl s_client -tls1_2` gets `alert protocol version`. Revisit only for a client that genuinely can't do 1.3.
- **Name constraints on the intermediate, DNS only.** Permitted names are `homelab.internal`, `cluster.local` and `localhost` (each covers its subdomains). IPs stay unconstrained so node, loopback, pod and Tailscale IP SANs keep validating. The constraints limit what a compromised intermediate could sign; Go and OpenSSL both reject a leaf outside them. OpenBao itself will still *issue* such a leaf, so the roles remain the first control.
- **No revocation path for the intermediate.** Nothing hosts a CRL for an offline root, and Go clients don't check intermediate CRLs anyway. A compromised intermediate means a new root, distributed everywhere. The name constraints bound the damage until then.
- **Automated listener renewal from day one** (0.7e): an OpenBao Agent per node, cert auth, and a reload on change.

#### OpenBao administration in this phase

All of it runs over SSH against the active node's localhost. The root token goes from `pass` to the node without being typed or shown, and it stays in the node's `~/.vault-token` only for the session:

```bash
N=192.168.40.2X   # the active node (bao status → HA Mode active)
A=http://127.0.0.1:8200            # until 0.7d
# A='https://127.0.0.1:8200 VAULT_CACERT=/etc/openbao/ca.pem'   # from 0.7d on; expands to both variables
# (from 0.7d, /etc/environment sets both on the nodes, so VAULT_ADDR=$A is optional)

# Root token from pass straight into the node's token helper; it's never on screen or in argv
pass show homelab/vault/recovery-keys | jq -r .root_token | ssh dalton@$N "VAULT_ADDR=$A bao login -no-print -"
ssh -t dalton@$N "export VAULT_ADDR=$A; exec bash"     # interactive admin shell for the blocks below
ssh dalton@$N 'rm -f ~/.vault-token'                   # when done
```

`bao login -no-print -` reads the token from stdin and doesn't display it (verified on 2.6.5). Only public material crosses to the workstation: CSRs and certificates. Private keys are generated where they're used (the root on the workstation, the intermediate and listener keys on the nodes) and never travel.

#### 0.7a — Reconcile this phase (HOMELAB-52)

This section. Phase 0.7 had to be fixed before anything ran, as HOMELAB-31 and HOMELAB-44 did for 0.5 and 0.6.

#### 0.7b — Offline root CA ceremony (HOMELAB-53)

`pki/root-ca.sh` in homelab-infra (README, "Offline root CA") does the whole ceremony on the workstation. It needs no LAN. Run it in a plain terminal: no session recording, no AI-assisted shell.

```bash
cd ~/build/homelab-infra
pki/root-ca.sh create          # P-384 key → pass homelab/pki/root-ca-key; root → pki/homelab-root-ca.crt
pki/root-ca.sh backup > /Volumes/<usb>/homelab-root-ca-key.pem   # passphrase-encrypted PKCS#8 for the safe
pki/root-ca.sh check /Volumes/<usb>/homelab-root-ca-key.pem      # proves the pass entry and the safe copy match the root
```

- **The root:** `CN=Homelab Root CA`, 10 years, `basicConstraints=critical,CA:TRUE,pathlen:1`, `keyUsage=critical,keyCertSign,cRLSign`, SKI/AKI, a random serial, and no AIA or CRL distribution point.
- **The key is never unencrypted on disk.** It's held in a shell variable, stored into `pass`, and fed to `openssl` through a pipe. `create` smoke-tests `pass` first and refuses to overwrite an existing entry or certificate.
- **Custody: two copies.** (1) `pass` → `homelab/pki/root-ca-key`. (2) The safe: AES-256 PKCS#8 under a passphrase kept apart from it, on an encrypted USB stick or printed. The owner confirms both with `check`.
- **The certificate is public:** commit `pki/homelab-root-ca.crt`, and record its SHA-256 fingerprint, subject and validity on HOMELAB-53.

#### 0.7c — Intermediate CA and issuance roles (HOMELAB-54)

**Run it with `pki/openbao-pki.sh apply`** in homelab-infra. Every step below is in that script, in this order. The script logs in as above, finds the active node itself, can be re-run safely, and ends with `check` (test issuance from both roles, refusals, chain, `no_store`). The commands are shown here so each step is understood. Typing them by hand is the fallback.

**Mount and CSR.** The key stays in OpenBao; `generate/internal` never returns it.

```bash
# On the node (admin shell)
bao secrets enable -path=pki_int pki
bao secrets tune -max-lease-ttl=43800h pki_int        # 5 years, the intermediate's lifetime
```

```bash
# Workstation: the CSR is public; sign it with the root (the 0.7b script prompts first)
ssh dalton@$N "VAULT_ADDR=$A bao write -field=csr pki_int/intermediate/generate/internal \
  common_name='Homelab Intermediate CA' key_type=ec key_bits=256 key_name=homelab-intermediate-2026" > pki_int.csr
pki/root-ca.sh sign pki_int.csr > pki/homelab-intermediate-2026.crt

# Import intermediate + root as the chain
cat pki/homelab-intermediate-2026.crt pki/homelab-root-ca.crt \
  | ssh dalton@$N "VAULT_ADDR=$A bao write pki_int/intermediate/set-signed certificate=-"
```

`sign` signs for 5 years with `pathlen:0` and the name constraints above, and prints the certificate's metadata for the ticket. Commit `pki/homelab-intermediate-2026.crt` (public). Ansible builds `/etc/openbao/ca.pem` from the two committed files in 0.7d. Delete `pki_int.csr`.

**Issuers.** `set-signed` imports two issuers: the intermediate (with its key, which becomes the default) and the root (certificate only). Name both and pin the default:

```bash
# On the node
bao list -detailed pki_int/issuers                       # note both IDs
bao write pki_int/issuer/<intermediate-id> issuer_name=homelab-intermediate-2026
bao write pki_int/issuer/<root-id>         issuer_name=homelab-root
bao write pki_int/config/issuers default=homelab-intermediate-2026
```

**AIA, CRL and OCSP URLs on the cluster name, templated per issuer.** These URLs don't resolve until Tier 2 adds the `vault.homelab.internal` static mapping to VyOS. That's harmless: every consumer is given the full chain, and few clients fetch AIA or CRLs.

```bash
bao write pki_int/config/cluster \
  path=https://vault.homelab.internal:8200/v1/pki_int \
  aia_path=https://vault.homelab.internal:8200/v1/pki_int
bao write pki_int/config/urls enable_templating=true \
  issuing_certificates='{{cluster_aia_path}}/issuer/{{issuer_id}}/der' \
  crl_distribution_points='{{cluster_aia_path}}/issuer/{{issuer_id}}/crl/der' \
  ocsp_servers='{{cluster_path}}/ocsp'
```

**Auto-tidy** clears expired certificates and revoked entries:

```bash
bao write pki_int/config/auto-tidy enabled=true interval_duration=12h safety_buffer=72h \
  tidy_cert_store=true tidy_revoked_certs=true tidy_revoked_cert_issuer_associations=true tidy_expired_issuers=true
```

**Role `internal-services`:** service certificates for Tier 2+, issued by cert-manager.

```bash
bao write pki_int/roles/internal-services issuer_ref=default \
  key_type=ec key_bits=256 key_usage=DigitalSignature \
  allowed_domains="homelab.internal,svc.cluster.local,homelab-prod.homelab.internal,homelab-dev.homelab.internal,mgmt.homelab.internal" \
  allow_subdomains=true require_cn=false \
  ttl=24h max_ttl=24h no_store=true
```

- **`no_store=true`:** OpenBao recommends it for TTLs under 30 days. Certificates aren't written to storage, so they can't be listed or revoked by serial; at 24 hours, expiry is the revocation.
- **Least privilege comes in Tier 2.** `homelab.internal` with subdomains also covers `vault.homelab.internal`, so this role could mint a certificate that impersonates OpenBao. When cert-manager arrives, split it per consumer (for example, per cluster domain) and exclude `vault*.homelab.internal`.
- **Use full Kubernetes names.** Bare names like `svc-name.ns.svc` fall outside both the role and the intermediate's name constraints; use `*.svc.cluster.local`.

**Role `openbao-listener`:** only the cluster's own names, and its own TTL.

```bash
bao write pki_int/roles/openbao-listener issuer_ref=default \
  key_type=ec key_bits=256 key_usage=DigitalSignature server_flag=true client_flag=true \
  allowed_domains="vault.homelab.internal,vault-01.homelab.internal,vault-02.homelab.internal,vault-03.homelab.internal,localhost" \
  allow_bare_domains=true allow_subdomains=false allow_glob_domains=false allow_wildcard_certificates=false allow_localhost=true \
  allow_ip_sans=true allowed_ip_sans_cidr="127.0.0.1/32,192.168.40.20/32,192.168.40.21/32,192.168.40.22/32" \
  ttl=720h max_ttl=720h
```

- **30 days, renewed at about 3.3 days left** by the agent (0.7e). OpenBao 2.6.5's `pkiCert` renews at 1/9 of the lifetime left, and that isn't configurable. A stopped agent leaves about 3 days of headroom; `vault-verify.yaml` fails below 2.
- **The client flag is deliberate:** the same certificate is the node's cert-auth identity for renewal.
- **Stored, not `no_store`,** so a listener certificate can be revoked by serial.
- Anything else is refused: `common name evil.homelab.internal not allowed by this role`, `the IP address "192.168.40.99" is not allowed in this role`.

**Test both roles and inspect the results** (key P-256; SANs and TTLs as specified; chain validates to the root; a `no_store` serial isn't readable at `pki_int/cert/<serial>`):

```bash
# Workstation: only the certificate field crosses; the test key is discarded with the response
test_issue() {   # <role> <bao write arguments>
  ssh dalton@$N "VAULT_ADDR=$A bao write -field=certificate pki_int/issue/$*" \
    | tee >(openssl x509 -noout -subject -ext subjectAltName -enddate >&2) \
    | openssl verify -CAfile pki/homelab-root-ca.crt -untrusted pki/homelab-intermediate-2026.crt
}
test_issue internal-services common_name=test.homelab.internal
test_issue openbao-listener common_name=vault-01.homelab.internal alt_names=localhost ip_sans=127.0.0.1
```

Record the issuer IDs, subjects, validity, fingerprints and role settings on HOMELAB-54; all of it is non-secret.

#### 0.7d — Cut the API over to TLS (HOMELAB-55)

**Bootstrap certificates.** Each node's first listener certificate is issued **on that node** by a checked-in script, over SSH to localhost, with the root token logged in as above. The key never leaves the node. It writes cert + chain + key as one file, `/etc/openbao/tls/listener.pem` (`openbao:openbao 0400`), via a temporary file in the same directory and a rename. The server reads both halves from that one file (`tls_cert_file` and `tls_key_file` both point at it; verified on 2.6.5), so the pair can never be out of step. The script output shows only metadata: subject, SANs, serial, expiry.

The script is `pki/openbao-pki.sh listener` in homelab-infra (README, "OpenBao TLS listener"). OpenBao's response, key included, goes through a pipe on the node: from `bao` to `jq` to a root shell. That shell checks that cert and key match before the rename, so a refused or partial issue never replaces the live file. Re-running it skips a node with more than 10 days left. On a node already serving the file it reloads OpenBao, which makes it the manual renewal until 0.7e. It also copes with an expired certificate: it then talks to the node's own loopback without verification, warns, and reissues.

**Ansible (`vault_baseline`) changes, all at once:**

- **Trust:** the root at `/usr/local/share/ca-certificates/homelab-root-ca.crt`, then `update-ca-certificates`, giving `/etc/ssl/certs/homelab-root-ca.pem` (Ubuntu names the link `.pem` whatever the source extension), the path later tiers use. The chain (intermediate + root) at `/etc/openbao/ca.pem` (`0444`). Both come from the committed files in `pki/`.
- **Listener and addresses:**

```hcl
api_addr = "https://192.168.40.20:8200"          # per node

listener "tcp" {
  address         = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"
  tls_cert_file   = "/etc/openbao/tls/listener.pem"   # leaf + intermediate + root, then the key
  tls_key_file    = "/etc/openbao/tls/listener.pem"
  tls_min_version = "tls13"
}

storage "raft" {
  # ...
  retry_join {
    leader_api_addr     = "https://192.168.40.20:8200"
    leader_ca_cert_file = "/etc/openbao/ca.pem"       # the CA chain, not the server bundle
  }
  # same for .21 and .22
}
```

- **Firewall:** VLANs 50/60 are `vault_baseline_api_tls_sources`. The role opens them on a node only after that node answers over TLS, and removes them while it's plain HTTP. So "re-open last" happens per node, right after that node's TLS check, and a plaintext listener is never exposed.
- **Cleanup:** remove the package's unused `/opt/openbao/tls` pair.
- **Localhost:** `VAULT_ADDR=https://127.0.0.1:8200` and `VAULT_CACERT=/etc/openbao/ca.pem` in `/etc/environment`, once the node serves TLS. pam_env reads it for every SSH session, interactive or not, and for `sudo`, so `/etc/profile.d` isn't needed and `ssh host 'bao …'` works with no flags.

**Rollout: one restart per node, auto-unseal makes each one hands-off.** `-e vault_baseline_openbao_restart=true` lets the role restart a node whose running config is stale, once. It refuses the active node (via `sys/leader`). After the restart it waits for the node to unseal and rejoin as a standby, and verify checks TLS before the play moves on.

```bash
cd ~/build/homelab-infra
pki/openbao-pki.sh listener                 # 1. all three certificates; plain terminal

# A function, not a variable: zsh does not word-split unquoted variables.
b() { mise exec -- ansible-playbook ansible/playbooks/vault-baseline.yaml -e vault_baseline_openbao_tls=true "$@"; }
b --check --diff --limit vault-03          # 2.
b -e vault_baseline_openbao_restart=true --diff --limit vault-03   # 3. standbys, one at a time
b -e vault_baseline_openbao_restart=true --diff --limit vault-02
pki/openbao-pki.sh step-down                # 4. the active node hands over
b -e vault_baseline_openbao_restart=true --diff --limit vault-01   # 5. the old active node
```

Then set `vault_baseline_openbao_tls: true` in `group_vars/vault.yaml`. A repeat `--check` must show `changed=0`, and `vault-verify.yaml` must pass. Mixed HTTP and HTTPS nodes are fine between restarts: Raft and forwarding use 8201's own TLS, and joined nodes ignore `retry_join`.

Update the unseal-recovery runbook and the README for HTTPS localhost. The KMS pre-flight's throwaway server keeps its own loopback HTTP listener.

**Workstation:** `VAULT_CACERT` points at the committed root (homelab-infra `mise.toml` `[env]`: `VAULT_CACERT = "{{config_root}}/pki/homelab-root-ca.crt"`). Optionally add it to the macOS keychain so browsers trust the UI.

```bash
for H in 192.168.40.20 192.168.40.21 192.168.40.22; do
  curl -sS --cacert pki/homelab-root-ca.crt -o /dev/null -w "$H %{http_code}\n" https://$H:8200/v1/sys/health
done   # 200 from the active node, 429 from standbys: both mean TLS validated
```

`vault-verify.yaml` checks the handshake against the CA, the certificate SANs, days to expiry, the trust store and the firewall rule set.

#### 0.7e — Automated listener renewal (HOMELAB-56)

**Design:**

- **The agent.** Each node runs `bao agent` (shipped in the openbao package) as a oneshot, `openbao-agent.service` with `exit_after_auth = true`, started by `openbao-agent.timer`: 5 minutes after boot, then every 6h with up to 30 minutes of random delay. It runs as `openbao` with the server unit's hardening, except `ProtectSystem=strict` with only `/etc/openbao/tls` writable (the server's `full` makes `/etc` read-only) and `ProtectHome=tmpfs` (`bao` exits on EACCES for `~/.bao`, but skips ENOENT).
- **Login.** The agent logs in with **cert auth**, using the node's current listener certificate (it has the client flag), so there's no static secret. The cert-auth role trusts the `pki_int` issuer and allows only `vault-0[1-3].homelab.internal`. It issues a short-TTL token with one policy, `openbao-listener-renew`: `create`/`update` on `pki_int/issue/openbao-listener` and nothing else. A checked-in, idempotent script applies the auth mount, role and policy with the root token.
- **Renewal.** A `pkiCert` template whose destination is `listener.pem`. `pkiCert` reads the live file first and issues a new certificate only when 1/9 of the current one's lifetime or less is left: 3.3 days of 30, hardcoded in openbao-template v1.0.1. The write is atomic (a temporary file in the same directory, then a rename), `0400`, and keeps no `.bak` (it would hold the old key). The chain comes from `/etc/openbao/ca.pem`: `pkiCert` keeps only one CA certificate and, reading the live file, would keep the root and drop the intermediate. An unchanged render is byte-identical, so most runs write nothing.
- **Why a timer, not a long-running agent.** Between checks, a long-running agent sleeps 87–92% of the time remaining. In about one cycle in three it wakes just above the 1/9 threshold, then next renews with only 8–11 hours left. A oneshot every 6h renews at 3.1–3.3 days left, every cycle (decided 2026-11-15, HOMELAB-56).
- **Reload.** Because 2.6.5 has no `tls_auto_reload`, the server must be told. The cleanest path keeps the agent unprivileged: a root-owned systemd `openbao-tls.path` unit watches `listener.pem` and triggers `systemctl reload openbao` (SIGHUP: no restart, no reseal; the same reload logrotate already uses). Verified on 2.6.5: after SIGHUP the listener serves the new serial. 0.7e must prove the path unit fires on the agent's rename and that one reload per renewal is all it triggers.

**Failure modes (runbook):**

| Failure | Effect | Action |
|---|---|---|
| Agent runs failing, or the timer stopped | The current certificate runs to expiry: about 3.3 days of headroom from the renewal point | `vault-verify.yaml` fails on the timer or the last run, and below 2 days left; `journalctl -u openbao-agent`, fix, `systemctl start openbao-agent` |
| OpenBao sealed or unreachable | That run fails after its retries | Fix the cluster; the next timer run renews |
| Certificate expired | **The agent can't log in:** its identity is the expired certificate | `LISTENER_FORCE=1 pki/openbao-pki.sh listener <node>` (root token from `pass`; it handles the expired loopback) |
| Reload unit missing or failed | A new file on disk, the old certificate served | `vault-verify.yaml` compares the served serial with the file serial; `systemctl reload openbao` |

**Proof:** with a temporarily short TTL (for example 10m), observe at least one automatic renewal per node. The listener serves the new serial with no restart, and OpenBao and clients are unaffected. Then restore 30 days. *Done 2026-11-15 (vault-03, two renewals) and 2026-11-21 (vault-01, vault-02): one reload per renewal, served serial = file serial, same PID, unsealed throughout (HOMELAB-56).*

Restore in this order: issue a 30-day certificate with the script first, then re-apply the normal settings. The other way round, the agent leaves the short certificate alone at 6h checks and it expires.

#### Where the trust anchors live

| Copy | Location | Installed by |
|---|---|---|
| Root certificate (source of truth) | homelab-infra `pki/homelab-root-ca.crt` | committed in 0.7b |
| Intermediate certificate | homelab-infra `pki/homelab-intermediate-2026.crt` | committed in 0.7c |
| Root key | `pass` `homelab/pki/root-ca-key` + encrypted copy in the safe | 0.7b ceremony; never on a node |
| Vault nodes: system trust | `/etc/ssl/certs/homelab-root-ca.pem` | `vault_baseline` (0.7d) |
| Vault nodes: chain for OpenBao and `bao` | `/etc/openbao/ca.pem` | `vault_baseline` (0.7d) |
| Workstation | `VAULT_CACERT` → the repo file; optionally the keychain | 0.7d |
| Tier 1+ VMs | `/etc/ssl/certs/homelab-root-ca.pem` | Tier 1 Ansible, from the repo file |
| Kubernetes | `homelab-root-ca` ConfigMap / `caBundle` | Tier 2, from the repo file |

The root certificate is public and needs no `pass` entry. OpenBao has no `pki_root` mount; consumers read the root from the repo, or from `pki_int/issuer/homelab-root`.

#### Verification (HOMELAB-57)

- [x] `pki/root-ca.sh check <safe copy>`: the root, the `pass` entry and the safe copy agree; the fingerprint matches HOMELAB-53. *2026-11-21: root and `pass` entry agree, and the fingerprint matches. The safe copy was not re-read this time; it last passed `check <copy>` at the 2026-11-09 ceremony (HOMELAB-53). Re-check it at the next ceremony or whenever it comes out of the safe.*
- [x] `curl --cacert pki/homelab-root-ca.crt https://192.168.40.2X:8200/v1/sys/health` validates on all three nodes; `openssl s_client -tls1_2` is refused. *2026-11-21: 429/429/200, TLS 1.2 refused on all three.*
- [x] `bao read pki_int/issuer/default` is `homelab-intermediate-2026`, P-256, chaining to the root, with the name constraints. *2026-11-21, `pki/openbao-pki.sh check`.*
- [x] Test issuance from both roles, as in 0.7c; the listener role refuses names and IPs outside its list. *2026-11-21, `pki/openbao-pki.sh check`.*
- [x] Each node's agent has renewed at least once (served serial = file serial, no restart); `vault-verify.yaml` passes with ≥ 2 days of headroom. *vault-03 2026-11-15, vault-01/02 2026-11-21 (HOMELAB-56).*
- [x] Cold restart (all three off, then on) and leader failover still work under TLS; `retry_join` reconnects over HTTPS. *Cold restart 2026-11-21: `qm stop` on all three, unsealed 12–14 s after start, leader elected 16 s later, 3 voters healthy, audit writing, no `http://` in the boot logs. A joined node reconnects over Raft and doesn't need `retry_join`: the config renders `https://` and each node logs `raft retry join initiated`. A real join over HTTPS waits for the first node rebuild. Planned failover and standby restarts: HOMELAB-55 rollout, 2026-11-14.*
- [x] The API reaches VLANs 50/60 again; the package's `/opt/openbao/tls` pair is gone. *Node firewalls allow 8200 from both VLANs, and the pair is gone on all three. The end-to-end test waits for a Tier 1 host (see the handoff).*
- [x] Handoff notes for 0.8 (below)

#### Handoff to 0.8 (HOMELAB-57)

**CA hierarchy.** All certificates are in homelab-infra `pki/`, and all of it is public.

| | Subject | Key | Valid until | SHA-256 |
|---|---|---|---|---|
| Root | `CN=Homelab Root CA` | P-384, `pathlen:1` | 2036-11-09 | `2A:2B:A6:2F:A1:C5:95:70:FD:17:55:AB:A9:37:88:62:EB:8F:BB:A3:68:7B:00:15:3D:19:ED:2B:BE:00:5C:B8` |
| Intermediate `homelab-intermediate-2026` | `CN=Homelab Intermediate CA` | P-256, `pathlen:0`, DNS constraints `homelab.internal`, `cluster.local`, `localhost` | 2031-11-14 | `36:BA:F3:B4:D3:01:B1:58:8D:8A:41:86:C1:48:85:B8:25:BD:C7:54:36:D8:94:4C:84:FB:03:AD:5F:F4:45:FA` |

- **Root key:** `pass` `homelab/pki/root-ca-key`, plus a passphrase-encrypted copy in the safe. It has never been on a node or in OpenBao. The next ceremony is a new intermediate (`pki/root-ca.sh sign`) well before 2031-11-14; plan it for 2031-05. Leaf lifetimes are capped by the intermediate's.
- **Roles on `pki_int`:**
  - `internal-services`: 24h, `no_store`, for Tier 2+ via cert-manager. Split it per consumer and exclude `vault*.homelab.internal` when cert-manager arrives.
  - `openbao-listener`: 30d, stored, the three nodes' names and IPs only, with the client flag.
- **Trust distribution:** see [Where the trust anchors live](#where-the-trust-anchors-live). Every consumer gets the full chain, because AIA and CRL URLs on `vault.homelab.internal` don't resolve until Tier 2's VyOS static mapping.

**Renewal.** See 0.7e: a oneshot OpenBao Agent on a 6h timer, cert auth with the listener certificate itself (`auth/cert`, role `openbao-listener`, policy `openbao-listener-renew`, 1h tokens bound to `127.0.0.1/32`). It renews at about 3.3 days left, and a root `openbao-tls.path` sends SIGHUP. The failure modes table is above. Certificates expire independently per node, so one node's agent failing affects only that node.

**Client conventions.**
- **On the nodes:** `/etc/environment` sets `VAULT_ADDR=https://127.0.0.1:8200` and `VAULT_CACERT=/etc/openbao/ca.pem`, so `ssh dalton@<node> bao …` needs no flags.
- **Workstation:** homelab-infra `mise.toml` sets `VAULT_CACERT` to the committed root. Admin work stays on the active node's localhost over SSH, with the root token piped from `pass`, until 0.8+ replaces root-token use with scoped policies.
- **Tier 1+:** trust `/etc/ssl/certs/homelab-root-ca.pem`.

**Who owns what.**

| Owner | What |
|---|---|
| Ansible (`vault_baseline`) | trust store and `ca.pem`, listener and `retry_join` config, firewall (8200 to VLANs 40/10/50/60, 8201 to peers), `/etc/environment`, the agent and its units, `vault-verify.yaml` |
| Scripts, root token, plain terminal | `pki/root-ca.sh` (ceremony, `sign`, `check`); `pki/openbao-pki.sh apply`, `check`, `listener` (first issue and expired-cert recovery), `agent-auth`, `cluster`, `step-down` |
| Manual | root key custody and the ceremony; planned restarts (`-e vault_baseline_openbao_restart=true`, standbys first); cold restarts |

**Readiness.**
- **Transit (0.8):** nothing in 0.7 blocks it. Enable `transit/` and write its policies on the active node like the PKI steps. `pki/openbao-pki.sh cluster` gives a quick before/after health check.
- **Workload Identity Federation (Future Upgrades):** the CA, trust distribution and TLS are in place. Anything that must reach OpenBao by name needs `vault.homelab.internal` from Tier 2 first.

**Open items carried forward.**
- **VLAN 50/60 reachability is verified only at the node firewalls.** UniFi routes between those VLANs and VLAN 40, and its policy hasn't been exercised: no host exists there yet. Test from the first Tier 1 host on VLAN 50 or 60.
- **Raft leader loss takes about 15s, not ~5s.** OpenBao's Raft runs with a 15s heartbeat and election timeout. In the cold restart, vault-03 started its election 16s after unseal. The Tier 0 gate's leader-loss item expects ~5s. Either lower `performance_multiplier`, or correct the expectation before that gate is run.
- **The `gcpckms` seal is deprecated in the binary.** OpenBao 2.6.5 warns that the built-in mechanism moves to an external plugin and will be removed in the next minor release. That's the ADR-006 seal-plugin spike, and it gates any upgrade past 2.6.x.

---

### Phase 0.8: Transit Engine — Encryption as a Service

**Goal:** Applications can encrypt and decrypt arbitrary blobs using Vault-managed keys without ever holding the key material themselves. Will be used in Tier 4 by your custom OTel-instrumented app (and notably by Harbor for Cosign signing key storage).

```bash
bao secrets enable -path=transit transit

# Create one key per use case rather than reusing a single key
bao write -f transit/keys/cosign-harbor \
  type=ecdsa-p256 \
  exportable=false \
  allow_plaintext_backup=false

bao write -f transit/keys/app-data-encryption \
  type=aes256-gcm96 \
  exportable=false

# Smoke test
echo -n "hello" | base64 | xargs -I {} bao write transit/encrypt/app-data-encryption plaintext={}
# Returns: ciphertext = vault:v1:...
```

> **Why `exportable=false`:** The key material never leaves Vault. Apps make API calls to encrypt/decrypt — they can't snapshot the key, persist it, or leak it via a memory dump. The encryption operation itself becomes auditable.

#### Verification

- [ ] `bao list transit/keys` returns `cosign-harbor` and `app-data-encryption`
- [ ] Round-trip encrypt → decrypt of a test string succeeds

---

### Phase 0.9: SSH OTP Engine — Ephemeral Host Access

**Goal:** Replace static SSH key access for sudo operations on the cluster and platform VMs with one-time passwords issued by Vault. Every privileged SSH session is audited. *(The Vault SSH role keeps the name `otp-baremetal` for continuity — the enrolled nodes are Linux VMs, not literal bare metal; see ADR-008.)*

> **Scope clarification:** We're enabling the SSH OTP engine in Vault and pre-staging the configuration. Actually *enrolling* hosts (installing `vault-ssh-helper` on each, setting up PAM) happens in Tier 1 alongside the rest of OS hardening — it requires Ansible to be Vault-authenticated, which needs Phase 0.11 done first. This phase just gets the engine ready.

```bash
bao secrets enable -path=ssh ssh

# Create the OTP role — defines who can request OTPs for which hosts
bao write ssh/roles/otp-baremetal \
  key_type=otp \
  default_user=dalton \
  cidr_list=192.168.40.0/24,192.168.50.0/24,192.168.60.0/24
```

#### Verification

- [ ] `bao read ssh/roles/otp-baremetal` returns the role config
- [ ] (Full end-to-end OTP test deferred to Tier 1 after vault-ssh-helper is installed)

---

### Phase 0.10: Database Engine — Enabled and Pre-Staged

**Goal:** The database secrets engine is mounted and ready. Specific Postgres connection definitions land in Tier 4 when CloudNativePG creates the actual databases.

```bash
bao secrets enable -path=database database
```

That's all for this phase — no connections to configure yet. The engine is ready to accept connection definitions when CloudNativePG instances exist in Tier 4.

---

### Phase 0.11: AppRole Authentication for Terraform & Ansible

**Goal:** Terraform and Ansible can authenticate to Vault using AppRole. The `secret_id` for each lives in `pass` on your workstation. No more `ansible-vault`, no more credentials in `terraform.tfvars`.

#### 0.11a — Enable AppRole and create policies

```bash
bao auth enable approle

# Policy for Terraform — needs to read SSH keys, cloud-init secrets, GCP credentials, etc.
bao policy write terraform-provisioner - <<EOF
path "secret/data/terraform/*" {
  capabilities = ["read"]
}
path "ssh/creds/otp-baremetal" {
  capabilities = ["create", "read", "update"]
}
EOF

# Policy for Ansible — broader read access for OS-level secrets, plus SSH OTP for privileged ops
bao policy write ansible-orchestrator - <<EOF
path "secret/data/ansible/*" {
  capabilities = ["read"]
}
path "ssh/creds/otp-baremetal" {
  capabilities = ["create", "read", "update"]
}
path "pki_int/issue/internal-services" {
  capabilities = ["create", "update"]
}
EOF

# Enable the KV v2 engine for general secrets (Terraform + Ansible consume from here)
bao secrets enable -version=2 -path=secret kv
```

#### 0.11b — Create AppRoles

```bash
bao write auth/approle/role/terraform \
  token_policies="terraform-provisioner" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=0 \
  secret_id_num_uses=0

bao write auth/approle/role/ansible \
  token_policies="ansible-orchestrator" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=0 \
  secret_id_num_uses=0

# Fetch the role IDs (these are not secret — they identify which AppRole you're authenticating as)
bao read -field=role_id auth/approle/role/terraform/role-id > ~/terraform-role-id.txt
bao read -field=role_id auth/approle/role/ansible/role-id   > ~/ansible-role-id.txt

# Generate secret IDs (these ARE secret — the AppRole "password")
bao write -force -field=secret_id auth/approle/role/terraform/secret-id > ~/terraform-secret-id.txt
bao write -force -field=secret_id auth/approle/role/ansible/secret-id   > ~/ansible-secret-id.txt
```

> **`secret_id_ttl=0` and `secret_id_num_uses=0`:** Long-lived secret IDs that don't expire and have no use count limit. Appropriate for workstation-resident automation credentials. For *workload* AppRoles (issued to ESO running inside clusters), use short TTLs and require periodic re-issuance — but that's a Tier 2 concern.

#### Verification

- [ ] Test Terraform AppRole login:
  ```bash
  ROLE_ID=$(cat ~/terraform-role-id.txt)
  SECRET_ID=$(cat ~/terraform-secret-id.txt)
  bao write auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"
  # Returns a token. That token has only the terraform-provisioner policy.
  ```
- [ ] Test Ansible AppRole login: same procedure with ansible IDs

---

### Phase 0.12: `pass` Store Updated With Vault Credentials

**Goal:** AppRole credentials live in `pass`, accessible from any workstation with your GPG key. The v3 `pass`/Chezmoi flow is unchanged — we're just adding new entries.

- [ ] Insert into pass:
  ```bash
  pass insert -m homelab/vault/terraform-role-id     < ~/terraform-role-id.txt
  pass insert -m homelab/vault/terraform-secret-id   < ~/terraform-secret-id.txt
  pass insert -m homelab/vault/ansible-role-id       < ~/ansible-role-id.txt
  pass insert -m homelab/vault/ansible-secret-id     < ~/ansible-secret-id.txt
  pass insert -m homelab/vault/recovery-keys         # paste recovery keys 1-5 from Phase 0.6f
  pass git push
  ```
- [ ] Securely wipe the workstation copies:
  ```bash
  shred -u ~/terraform-role-id.txt ~/terraform-secret-id.txt ~/ansible-role-id.txt ~/ansible-secret-id.txt
  ```
- [ ] Update Chezmoi to deploy these as files when needed (templates live under `private_dot_config/homelab-secrets/`)

> **Workflow going forward:** Terraform and Ansible read the AppRole credentials from `pass` at runtime, exchange them with Vault for short-lived tokens, and use those tokens for all secret access. Nothing sensitive is ever written to disk persistently outside of `pass`. This is the *exact* pattern you'd see in a mature production shop.

---

### Phase 0.13: Tier 0 Verification Gate

You may not advance to Tier 1 until **every** item below passes.

#### Hypervisor & network

- [ ] All seven Proxmox hosts operational, accessible from workstation, joined to `homelab-pve` with healthy quorum and no HA-managed guests *(v5.4: pve-07 included — plus a healthy ZFS mirror and the GPU bound to `vfio-pci`)*
- [ ] Both switches use the Phase 0.2 native/tagged port matrix; the Flex-to-upstream link carries 10/40/50/60 (and 70 when used), with matching native VLAN settings. Test guest traffic from pve-07 through its Flex host port and the inter-switch uplink.
- [x] `ping 192.168.40.12` succeeds (VRRP virtual IP responds). *Verified 2026-10-28 from VLAN 40 hosts; Tailscale does not route the VIP to a remote workstation.*

#### BGP fabric

*Verified 2026-10-28 ([HOMELAB-19](https://daltonbuilds.youtrack.cloud/issue/HOMELAB-19)); rerun `vyos-router-verify.yaml` before passing the gate.*

- [x] bgp-01 and bgp-02 both running on separate hypervisors
- [x] iBGP session between them is `Established`
- [x] VRRP failover test passes (kill master → backup takes over within 5 seconds → restore master → role returns). *Measured 3.53 s.*
- [x] Edge router has static routes for all three LB pools pointing to `192.168.40.12`

#### Vault HA

- [ ] All three Vault VMs healthy: `bao status` from each shows unsealed, HA enabled, Raft index advancing
- [ ] `bao operator raft list-peers` shows three voters
- [ ] Cold-restart test passes (power off all three, power on, all auto-unseal without intervention)
- [ ] Raft leader-loss test passes (stop leader, new leader elected within ~5s, old leader rejoins as follower on restart)
- [ ] Vault listener is on TLS 1.3 with a cert issued by `pki_int` (`https://`, not `http://`), renewed by the OpenBao Agent; `vault-verify.yaml` shows ≥ 2 days of headroom

#### Engines configured

- [ ] PKI: `bao list pki_int/roles` shows `internal-services` and `openbao-listener`; the default issuer chains to the offline root in homelab-infra `pki/`; no `pki_root` mount exists
- [ ] Transit: `bao list transit/keys` shows `cosign-harbor` and `app-data-encryption`
- [ ] SSH: `bao read ssh/roles/otp-baremetal` returns the role
- [ ] Database: engine is enabled (no connections yet — expected)
- [ ] KV v2: `bao secrets list` shows `secret/` at version 2
- [ ] Audit: `bao audit list` shows the file device; `/opt/openbao/audit/audit.log` present and rotating on all three nodes

#### Authentication

- [ ] AppRole login for `terraform` succeeds and returns a token with only `terraform-provisioner` policy
- [ ] AppRole login for `ansible` succeeds and returns a token with only `ansible-orchestrator` policy
- [ ] Both `role_id`s and `secret_id`s stored in `pass`, paper recovery keys in physical safe, root CA key in `pass` and its encrypted copy in the safe (`pki/root-ca.sh check`)

#### Hygiene

- [ ] No plaintext Vault credentials anywhere on workstation (`shred -u` confirmed on all generated key files)
- [ ] GCP KMS service account has *only* `roles/cloudkms.cryptoKeyEncrypterDecrypter` on *only* the `vault-unseal-key` resource (verify in GCP IAM Policy Analyzer or `gcloud projects get-iam-policy`)
- [ ] Vault VM firewalls (`ufw`) restrict API access to the three workload VLANs only

When all of the above pass: **Tier 0 is complete.** The substrate exists. Everything from Tier 1 onward stands on it.
