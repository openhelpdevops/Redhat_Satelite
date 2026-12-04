# RHEL 10 PXE and Kickstart installation with Red Hat Satellite 6.19

This lab provisions one blank Proxmox VM from `satellite.kubinfra.com`. Satellite generates the boot configuration and Kickstart for the VM, serves the RHEL 10 installation content, and registers the installed guest with an activation key. The main walkthrough uses **SeaBIOS PXE over IPv4**. A new VM can use this path even when the Proxmox server itself boots with UEFI.

## Lab values

| Item | Value |
| --- | --- |
| Satellite and its integrated Capsule | `satellite.kubinfra.com`, `192.168.0.35` |
| Satellite organization and location | `KUBINFRA`, `Warsaw-Lab` |
| Lab LAN | `192.168.0.0/24`, gateway `192.168.0.1` |
| IdM / FreeIPA DNS | `ipa.kubinfra.com`, `192.168.0.30` |
| Guest name and domain | `rhel10-pxe01` in `kubinfra.com` |
| Example LAN reservation | `192.168.0.80`. Confirm that it is available before reserving it. |
| Example VM NIC MAC | `52:54:00:10:00:80`. Copy the actual MAC from Proxmox and use it in both DHCP and Satellite. |
| Example installation release | RHEL `10.1`, `x86_64`. Use any RHEL 10 minor release that appears for **both** Kickstart repositories. |
| Content view and environment | `CV_RHEL10_PXE` in `Library` |
| Activation key | `AK_RHEL10_PXE` |

Choose your network before creating the Satellite subnet or VM.

| Network | When to use it | Key settings |
| --- | --- | --- |
| Existing LAN | Your current DHCP server can send PXE boot settings for this VM. | VM and Satellite on the LAN. Reserve `192.168.0.80` and use IPA DNS. |
| Isolated Proxmox bridge | Your home router offers ordinary DHCP but has no PXE settings. | Follow [the isolated bridge setup](#appendix-a--pxe-on-an-isolated-proxmox-bridge). Then use the same Satellite content and host steps with the private values. |

> Use a new VM with a single blank virtual disk. A host in Satellite **Build** mode can automatically start an installation that erases its target disk. Check the VM name, disk, and NIC MAC before the first network boot.

## How the boot works

```mermaid
sequenceDiagram
    participant VM as Proxmox VM
    participant DHCP as DHCP server
    participant TFTP as Satellite TFTP
    participant SAT as Satellite web and content
    VM->>DHCP: Request an IPv4 lease
    DHCP-->>VM: IP, DNS, TFTP address, pxelinux.0
    VM->>TFTP: Request PXELinux and the MAC-specific menu
    TFTP-->>VM: Menu, installer kernel, and initrd
    VM->>SAT: Anaconda requests Kickstart via inst.ks
    SAT-->>VM: Kickstart and RHEL 10 installation content
    VM->>SAT: Register with AK_RHEL10_PXE and report build complete
    VM->>VM: Boot from the installed virtual disk
```

PXE gets the installer running. Kickstart answers the installation questions, including disk layout, networking, package selection, and post-install tasks. The activation key gives the installed guest access to its Satellite-managed RPM repositories.

## 1. Check Satellite and enable its TFTP service

Run this on **Satellite**. The Satellite operating system and the provisioned guest can be different RHEL major versions.

```bash
hostname -f
sudo satellite-maintain service status
getent ahostsv4 satellite.kubinfra.com
getent ahostsv4 cdn.redhat.com
df -h / /var/lib/pulp /var/lib/tftpboot
```

The Satellite FQDN should resolve to `192.168.0.35` from the LAN. Check the filesystem containing `/var/lib/pulp` before syncing. If `/var/lib/tftpboot` does not exist yet, repeat that check after enabling TFTP. Resolve any CDN DNS error or low disk space before syncing repositories.

In the Satellite UI, select **KUBINFRA** and **Warsaw-Lab**. Open **Infrastructure → Capsules**, select the integrated Capsule for `satellite.kubinfra.com`, and check its features. If TFTP is missing and this server will host TFTP, enable it on Satellite during a maintenance window.

```bash
sudo satellite-installer \
  --foreman-proxy-tftp true \
  --foreman-proxy-tftp-managed true
```

Refresh the Capsule features in the UI if TFTP does not appear after the installer finishes. Check that the integrated Capsule is available under the chosen organization and location. On Satellite, verify that UDP `69` is listening and the loader files exist.

```bash
sudo ss -lun 'sport = :69'
sudo ls -l /var/lib/tftpboot/{pxelinux.0,ldlinux.c32}
sudo firewall-cmd --get-active-zones
```

If `ldlinux.c32` is missing, use the matching Syslinux build before booting the VM. Step 8 shows where to look for these files.

If firewalld is active and TFTP is blocked, add the service to the **provisioning interface's zone**. The example uses `public`. Use the actual zone and apply the rule on your provisioning network.

```bash
sudo firewall-cmd --zone=public --add-service=tftp
sudo firewall-cmd --permanent --zone=public --add-service=tftp
```

| Traffic | What to allow |
| --- | --- |
| VM ↔ DHCP server | UDP `67/68` on the boot network. |
| VM → Satellite TFTP | UDP `69` to start the transfer, with return traffic for the TFTP session. Use the firewalld `tftp` service. |
| VM → DNS | UDP and TCP `53` to IPA or to the isolated bridge's DNS helper. |
| VM → Satellite web/content | TCP `80/443` as used by the rendered installer and content URLs. If the rendered template uses the Capsule on `8000`, allow TCP `8000` and check for a listener. |
| Satellite → Red Hat CDN | HTTPS for content synchronization on a connected Satellite. |

## 2. Enable and synchronize the RHEL 10 repositories

1. In **Content → Subscriptions**, confirm that `KUBINFRA` has an imported subscription manifest with access to RHEL 10. Use **Manage Manifest** to import or refresh one if needed.
2. Open **Content → Red Hat Repositories**. Search for `Red Hat Enterprise Linux 10`. Expand each repository set, choose the architecture and release in the table, and click **+** to enable it. Find Satellite Client 6 by searching for it separately.
3. Go to **Content → Sync Status**. Select all five repositories, click **Synchronize Now**, and wait for each sync to succeed.

| Repository | Selection | Used for |
| --- | --- | --- |
| Red Hat Enterprise Linux 10 for x86_64 - BaseOS (Kickstart) | `x86_64`, `10.1` in this example | Anaconda installation tree, including boot images and the base packages. |
| Red Hat Enterprise Linux 10 for x86_64 - AppStream (Kickstart) | `x86_64`, the same `10.1` | Companion installation packages for the same point release. |
| Red Hat Enterprise Linux 10 for x86_64 - BaseOS (RPMs) | `x86_64`, release `10` | Base OS RPMs and updates after registration. |
| Red Hat Enterprise Linux 10 for x86_64 - AppStream (RPMs) | `x86_64`, release `10` | AppStream RPMs and updates after registration. |
| Red Hat Satellite Client 6 for RHEL 10 x86_64 (RPMs) | `x86_64` | Satellite client tools, including `katello-host-tools`. |

**Download Policy in the UI.** Open **Content → Products → the product name → Repositories → the individual repository name**. Look for the pencil next to **Download Policy** on the repository details page. **Immediate** downloads and caches content during synchronization. **On Demand** can save disk space for the regular RPM repositories when the connected Satellite can reach Red Hat. For this lab, the requirement is a successfully synchronized Kickstart tree with the installer images and packages available. If the policy control is absent on a particular repository, check its sync result and installation tree. Avoid changing the global default just to run this lab.

## 3. Publish a content view and create the activation key

1. Open **Content → Lifecycle → Content Views → Create Content View**. Create a regular content view named `CV_RHEL10_PXE`.
2. In its **Repositories** tab, add all five synchronized repositories from step 2. Verify both Kickstart repositories appear in the view.
3. Click **Publish new version** and wait for the publish task to complete. Select `Library` for this lab whenever Satellite asks for the lifecycle environment. If you use an existing `Dev` environment instead, promote the version there and use `Dev` consistently on the host group or host and the activation key.
4. Open **Content → Lifecycle → Activation Keys → Create Activation Key**. Name it `AK_RHEL10_PXE`, assign the published pair of `Library` and `CV_RHEL10_PXE`, and save.
5. On the key's **Repository Sets** tab, check that the RHEL 10 BaseOS, AppStream, and Satellite Client 6 **RPM** repositories are enabled for the guest. Apply an **Enabled** override for any of these that defaults to disabled. Keep the release version unset for this lab unless you specifically intend to pin updates to entitled content for a minor release.

If you already use Hammer on Satellite, verify the repositories, content view, and activation key.

```bash
hammer repository list --organization "KUBINFRA"
hammer content-view info --name "CV_RHEL10_PXE" --organization "KUBINFRA"
hammer activation-key info --name "AK_RHEL10_PXE" --organization "KUBINFRA"
```

The Kickstart tree determines the initial installed minor version. A later update from the standard release `10` RPM repositories can advance the VM to a newer RHEL 10 minor release.

## 4. Check the operating system and templates

Go to **Hosts → Provisioning Setup → Operating Systems** and open the RHEL `10.1` entry created from the synced Kickstart content. Look for the release you actually synced. If it is missing, verify that the BaseOS Kickstart sync in `KUBINFRA` completed before creating an OS entry manually.

| OS setting or template kind | Expected value |
| --- | --- |
| OS family | **Red Hat** |
| Architecture | `x86_64` |
| Release | Major `10`, minor `1` for the `10.1` example |
| Provisioning template | `Kickstart default` |
| PXELinux template | `Kickstart default PXELinux` |
| Partition table | `Kickstart default` for the single blank disk |

Satellite normally associates these defaults when it creates the OS from synced content. If a template is missing, open **Hosts → Templates → Provisioning Templates**, select the template, and add the RHEL 10 OS under **Association**. Then return to the OS entry, open its **Templates** tab, select the default for the relevant template kind, and save. Use the OS entry's **Partition Table** tab to associate the partition table if needed. If a resource is filtered out, check its organization and location assignments.

For the first run, leave the supplied Kickstart template and partition table in place. The host wizard uses them to render the per-host Kickstart, including the installation source, disk layout, and registration settings. If you later customize a shared template, clone it before editing and associate the clone with the intended OS or host group.

## 5. Prepare the Proxmox VM, DHCP, and DNS

If using the isolated bridge, complete Appendix A and use its DHCP and DNS settings in place of steps 5.2 and 5.3.

### 5.1 Create the VM and record its MAC

In Proxmox, choose **Create VM** and create `rhel10-pxe01` with the following example settings. Leave it powered off until Satellite shows the host is ready to build.

| Proxmox setting | Value |
| --- | --- |
| OS media | **Do not use any media** |
| BIOS | **SeaBIOS** |
| CPU | 2 vCPUs. Choose CPU type **host** for this single-node lab, or a supported **x86-64-v3** model. RHEL 10 requires this ISA level on x86_64. |
| Memory | 4 GiB |
| Disk | One blank 40 GiB disk, for example `scsi0` with a VirtIO SCSI controller |
| Network | One VirtIO NIC, `net0`. Use the LAN bridge, often `vmbr0`. Use `vmbr10` if following Appendix A. |
| Initial boot order | **VM → Options → Boot Order**. Enable and move `net0` to first, then `scsi0` to second. |

Copy the actual `net0` MAC from **VM → Hardware → Network Device**. The same MAC must appear on the DHCP reservation and the Satellite provisioning interface.

### 5.2 Set the DHCP reservation and PXE options on the LAN

On the LAN's **existing DHCP server**, add a reservation for the VM's MAC. Apply the boot settings to that reservation or an equivalent policy matching this VM. If your router has no place to configure the PXE server and boot file, use Appendix A.

| DHCP setting | LAN value |
| --- | --- |
| Client MAC | The actual Proxmox `net0` MAC |
| Reserved address | `192.168.0.80`, after confirming it is free |
| Subnet mask and gateway | `255.255.255.0` and `192.168.0.1` |
| DNS server | `192.168.0.30` |
| `next-server` / TFTP server | `192.168.0.35`. Some interfaces label this **Boot Server** or **Option 66**. Prefer the actual `next-server` IPv4 field when offered. |
| `filename` / boot file | `pxelinux.0`. Some interfaces label this **Boot File Name** or **Option 67**. |

Keep a single DHCP authority on the LAN. Satellite will provide the TFTP files and installer content while the existing DHCP service provides the lease and boot settings.

### 5.3 Add the LAN DNS records in FreeIPA

Add the A record in **IPA → Network Services → DNS → DNS Zones → kubinfra.com**. In the reverse zone for `192.168.0.0/24`, add a PTR for the same address if that zone is managed by IPA. The following commands are the CLI equivalent. Run them on IPA or an enrolled admin host with the `ipa` CLI. Check for an existing record before adding one.

```bash
kinit admin
ipa dnsrecord-add kubinfra.com rhel10-pxe01 --a-rec=192.168.0.80
ipa dnszone-show 0.168.192.in-addr.arpa.
ipa dnsrecord-add 0.168.192.in-addr.arpa. 80 \
  --ptr-rec=rhel10-pxe01.kubinfra.com.
```

Run the PTR add only if the reverse zone lookup succeeds. Use the existing reverse-zone administrator if another server owns the zone.

```bash
dig @192.168.0.30 +short satellite.kubinfra.com A
dig @192.168.0.30 +short rhel10-pxe01.kubinfra.com A
dig @192.168.0.30 +short -x 192.168.0.80
```

### 5.4 Add the domain and subnet to Satellite

1. Go to **Infrastructure → Domains**. Reuse `kubinfra.com` or create it and make it available in `KUBINFRA` and `Warsaw-Lab`. For manually maintained FreeIPA records, leave the domain's **DNS Capsule** unset unless you already integrated IPA DNS and intend Satellite to create the records.
2. In **Infrastructure → Subnets**, create `KUBINFRA-LAN` or reuse the existing entry for `192.168.0.0/24`. Assign the values below and save. For Appendix A, use that subnet's private values instead.
3. Check that both the subnet and Capsule are visible in the correct organization and location.

| Satellite subnet field | LAN value |
| --- | --- |
| Network / prefix | `192.168.0.0/24`, netmask `255.255.255.0` |
| Gateway and primary DNS | `192.168.0.1` and `192.168.0.30` |
| Boot mode | **DHCP** |
| IPAM | **None**, so you can enter the DHCP reservation yourself |
| Domains | `kubinfra.com` |
| Capsules → TFTP | `satellite.kubinfra.com` |
| Capsules → Templates | `satellite.kubinfra.com` if it advertises the Templates feature. Use the rendered URL to confirm the Kickstart endpoint. |
| Capsules → DHCP and reverse DNS | Leave both unset for the external DHCP and manually administered DNS in this example. |
| Organizations / Locations | `KUBINFRA` / `Warsaw-Lab` |

From a Linux machine on the boot network with a TFTP client, confirm you can retrieve the loader. Install the `tftp` package on a RHEL test machine if needed. Use the actual TFTP IP for your path.

```bash
tftp -m binary 192.168.0.35 -c get pxelinux.0 /tmp/satellite-pxelinux.0
ls -lh /tmp/satellite-pxelinux.0
```

## 6. Create the Satellite host and queue the install

### 6.1 Create a reusable host group

Open **Configure → Host Groups → Create Host Group** and name the group `HG_RHEL10_PXE`. Apply these settings in the group. Enter any remaining values on the individual host.

| Field | Value |
| --- | --- |
| Content Source | Integrated Capsule `satellite.kubinfra.com` |
| Content view environment | `CV_RHEL10_PXE` in `Library` |
| Domain and subnet | `kubinfra.com` and `KUBINFRA-LAN`, or `KUBINFRA-PXE-ISOLATED` for Appendix A |
| Architecture and OS | `x86_64`, the RHEL `10.1` OS entry for the example |
| Media Selection | **Synced Content** |
| Media | The **RHEL 10.1 BaseOS Kickstart** entry from the selected content view and lifecycle environment |
| Partition Table | `Kickstart default` |
| PXE Loader | **PXELinux BIOS** |
| Organizations / Locations | `KUBINFRA` / `Warsaw-Lab` |

On **Parameters**, add the parameter `kt_activation_keys` with type **String** and value `AK_RHEL10_PXE`. You can set it directly on the host if the group does not supply it. The field value is the activation key name.

### 6.2 Create the managed host record

1. In **Hosts → Create Host** or **Hosts → All Hosts → Create Host**, enter the short name `rhel10-pxe01`, select `KUBINFRA`, `Warsaw-Lab` and `HG_RHEL10_PXE`. If asked **Deploy on**, select **Bare Metal** for the already-created VM. Proxmox manages its virtual hardware and power.
2. Under **Interfaces**, edit the first NIC. Select `kubinfra.com` and your chosen subnet. Enter the reserved IPv4 address and the actual `net0` MAC. Check **Managed**, **Primary**, and **Provision**. Save the interface.
3. Under **Operating System**, verify **Synced Content**, the matching **BaseOS Kickstart** media, and **PXELinux BIOS**. Set a strong root password for initial console access. Click **Resolve** in the provisioning templates area to confirm Satellite finds `Kickstart default` and `Kickstart default PXELinux`.
4. Confirm `kt_activation_keys` is present or inherited. Submit the host while the VM is off. Open the host details and check that it is in **Build** mode or shows a pending installation. If it was saved without Build mode, select **Build** for this blank VM and confirm the action.

### 6.3 Verify the generated boot menu before powering on

On **Satellite**, check the generated filename. Use the real MAC in lowercase, replace its colons with hyphens, and add the `01-` prefix.

```bash
sudo ls -l /var/lib/tftpboot/pxelinux.cfg/01-52-54-00-10-00-80
sudo ls -lh /var/lib/tftpboot/boot/
```

Open the MAC-specific file locally on Satellite. It should contain an installation entry with installer kernel and initrd paths and an `inst.ks=` argument that points to a Satellite or Capsule endpoint. The actual boot file names and URL come from Satellite. Inspect the host's rendered **Provision** template in its **Templates** view, if available.

| What the rendered Kickstart controls | What to check |
| --- | --- |
| Installation source | The `url` installation tree includes the selected BaseOS Kickstart release. Check the AppStream source if the template declares it separately. |
| Networking and storage | The guest will use the intended interface and hostname. The partitioning commands target the new blank VM disk. |
| `%packages` | The template selects the OS packages to install. |
| `%post` | The template contains registration and build-completion steps. |

Keep rendered URLs and Kickstart contents private. They can include provisioning tokens and password hashes.

## 7. Boot, install, and verify

1. Open the VM **Console** in Proxmox and start the VM. Watch for the DHCP lease, PXELinux menu, and Anaconda starting. Anaconda should proceed through storage and package installation with the supplied Kickstart answers.
2. Watch the Satellite host. Successful provisioning calls back to Satellite, clears build mode, and switches the PXE entry to local boot. The VM reboots from disk. If the installed system already exists on disk and Satellite still shows Build, prioritize the disk before another boot and check the callback as described below.
3. After the install, set **Proxmox → VM → Options → Boot Order** to `scsi0` first. Leave `net0` available as a secondary device if you want to reprovision later.
4. Log in using the Proxmox console and verify the OS, disk layout, and Satellite registration on the **RHEL 10 guest**.

```bash
cat /etc/redhat-release
hostname -f
ip -br -4 addr
ip -4 route
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
getent ahostsv4 satellite.kubinfra.com
sudo subscription-manager identity
sudo subscription-manager repos --list-enabled
sudo dnf repolist
sudo dnf makecache --refresh
```

The VM should report RHEL 10, `rhel10-pxe01.kubinfra.com`, and the reserved IP. Check for `rhel-10-for-x86_64-baseos-rpms` and `rhel-10-for-x86_64-appstream-rpms`. In Satellite, open the host and verify that it appears under `KUBINFRA` / `Warsaw-Lab`, has registered to the selected content view environment, and is no longer waiting to build.

## 8. Troubleshoot by the last successful step

| Symptom | Check |
| --- | --- |
| The firmware received no IP | Confirm `net0` is first and attached to the right bridge/VLAN, the NIC MAC matches the reservation, and DHCP responds on that network. |
| IP assigned, `PXE-E53` or no boot file | Inspect the DHCP offer for the TFTP address and `pxelinux.0`. A router can hand out IPs without sending the boot fields. |
| TFTP timeout | Verify `pxelinux.0` with the TFTP download test, TFTP Capsule selection, firewall zone, and return traffic. |
| `Failed to load ldlinux.c32` or missing menu modules | Check `ldlinux.c32` and any modules referenced by the generated config under the TFTP root. On RHEL 9, look in `/usr/share/syslinux/` for the installed modules. Use modules from the same Syslinux build as `pxelinux.0` and run `restorecon` on any files you place under the TFTP root. |
| Loader starts but goes straight to local boot or shows a generic menu | Confirm Build mode, the NIC marked **Provision**, and the MAC-specific file under `pxelinux.cfg`. In build mode the file should point to the installer. |
| Installer reports that the CPU lacks x86-64-v3 | In Proxmox, use `host` on a compatible physical CPU or a supported `x86-64-v3` CPU model, then power the VM off and start it again. |
| `inst.ks` download fails or install becomes interactive | Check the exact `inst.ks` host and port, DNS from the installer, its IP and clock, the template Capsule, and the current Build token. Use a fresh Build entry if the token expired. |
| No BaseOS media to select, or Anaconda cannot find its install source | Check `x86_64`, exact minor release, both Kickstart syncs, content-view publish, the selected lifecycle environment, and HTTP access to the actual tree. A BaseOS tree should expose `.treeinfo`, installer images, and package metadata. |
| Install works but there are no repositories | Verify `kt_activation_keys`, organization, registration identity, matching content view environment, and enabled RPM repository sets. Check server certificate trust and clock if registration failed. |
| Installation repeats or Build stays pending | If the OS is already on disk, set disk first before restarting. Inspect the installer post-script and the request to Satellite that reports build completion. |
| Repository sync or publish fails | Check CDN resolution and HTTPS access from Satellite, the manifest, sync task details, and free space where `/var/lib/pulp` resides. |

On the **Proxmox node**, use the actual boot bridge to capture DHCP and initial TFTP requests during the first boot.

```bash
sudo tcpdump -ni vmbr0 -s0 -vv 'udp and (port 67 or port 68 or port 69)'
```

On **Satellite**, inspect the server and TFTP logs.

```bash
sudo tail -n 100 /var/log/foreman/production.log /var/log/foreman-proxy/proxy.log
sudo journalctl -u tftp.socket -u tftp.service --since "15 minutes ago"
```

On **the installer console**, access the shell on the second virtual console, typically **Ctrl+Alt+F2**. Check `ip -br -4 addr`, `ip route`, `/tmp/anaconda.log`, `/tmp/program.log` and `/tmp/packaging.log`. From the installed guest, retained Anaconda logs are normally under `/var/log/anaconda/`.

## Appendix A — PXE on an isolated Proxmox bridge

Use this setup if the LAN router cannot advertise PXE options. The DHCP helper answers on a separate internal bridge. Satellite keeps its normal LAN connection for the UI, IPA and Red Hat CDN, and uses a second NIC for the isolated client's TFTP and web requests.

| Isolated-network setting | Value |
| --- | --- |
| Proxmox bridge | `vmbr10` with no physical bridge ports |
| Satellite second NIC | `192.168.70.35/24`, no default route on this NIC |
| DHCP/DNS helper on the bridge | `192.168.70.1/24` |
| Target VM NIC | `192.168.70.80/24`, reserved by MAC |
| TFTP next server | `192.168.70.35` |
| Guest's DNS answer for `satellite.kubinfra.com` | `192.168.70.35` |
| Satellite subnet record | `KUBINFRA-PXE-ISOLATED`, `192.168.70.0/24` |

1. On the Proxmox node, open **System → Network → Create → Linux Bridge**. Create `vmbr10` and leave **Bridge ports** and IP addressing empty. Apply the configuration. Put the **target VM's only NIC** on `vmbr10`. Add a **second** virtual NIC to the Satellite VM on `vmbr10`.
2. On Satellite, identify the new NIC and give it the private address. The example uses `ens19`. Set no gateway or DNS on this connection, so Satellite retains its LAN route and DNS.

   ```bash
   nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
   sudo nmcli connection add type ethernet ifname ens19 con-name satellite-pxe \
     ipv4.method manual ipv4.addresses 192.168.70.35/24 \
     ipv4.never-default yes ipv6.method disabled
   sudo nmcli connection up satellite-pxe
   ip -br -4 addr
   ip -4 route
   ```

   If using firewalld, allow `tftp` and Satellite's HTTP(S) services in the new NIC's zone. For a dedicated zone, create `satellite-pxe`, reload firewalld to load it, then bind it to the NetworkManager connection.

   ```bash
   sudo firewall-cmd --permanent --new-zone=satellite-pxe
   sudo firewall-cmd --permanent --zone=satellite-pxe --add-service=tftp
   sudo firewall-cmd --permanent --zone=satellite-pxe --add-service=http
   sudo firewall-cmd --permanent --zone=satellite-pxe --add-service=https
   sudo firewall-cmd --reload
   sudo nmcli connection modify satellite-pxe connection.zone satellite-pxe
   sudo nmcli connection up satellite-pxe
   sudo firewall-cmd --get-active-zones
   ```

   If the rendered Kickstart URL uses port `8000`, add it to the same zone.

   ```bash
   sudo firewall-cmd --zone=satellite-pxe --add-port=8000/tcp
   sudo firewall-cmd --permanent --zone=satellite-pxe --add-port=8000/tcp
   ```

3. Use a small Linux helper VM on `vmbr10`. On a RHEL helper, install the packages before moving the NIC off the LAN if it needs repository access. Then configure the NIC on `vmbr10` using the local Proxmox console. The example uses `ens18` and a fresh NetworkManager connection. You can also edit an existing connection to set `192.168.70.1/24` with the gateway blank.

   ```bash
   sudo dnf install dnsmasq bind-utils tftp
   ```

   ```bash
   nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
   sudo nmcli connection add type ethernet ifname ens18 con-name pxe-helper \
     ipv4.method manual ipv4.addresses 192.168.70.1/24 \
     ipv4.never-default yes ipv6.method disabled
   sudo nmcli connection up pxe-helper
   ```

4. On the helper, put these settings in `/etc/dnsmasq.d/satellite-pxe.conf`. Ensure `/etc/dnsmasq.conf` includes that directory, for example with `conf-dir=/etc/dnsmasq.d,.rpmnew,.rpmsave,.rpmorig`. Use a dedicated helper or check existing includes for a DHCP configuration before enabling the service.

   Replace the example NIC name and MAC with the actual values.

   ```ini
   interface=ens18
   bind-interfaces
   no-resolv
   no-hosts
   domain=kubinfra.com

   host-record=satellite.kubinfra.com,192.168.70.35
   host-record=rhel10-pxe01.kubinfra.com,192.168.70.80

   dhcp-range=192.168.70.0,static,255.255.255.0
   dhcp-host=52:54:00:10:00:80,192.168.70.80,12h
   dhcp-option=option:dns-server,192.168.70.1
   dhcp-option=option:router
   dhcp-boot=pxelinux.0,satellite.kubinfra.com,192.168.70.35
   ```

   Test the configuration and start the service. If firewalld is active on the helper, allow `dhcp` and `dns` on its private interface's zone. These rules assume that zone is `public`.

   ```bash
   sudo dnsmasq --test
   sudo systemctl enable --now dnsmasq
   sudo systemctl status dnsmasq --no-pager
   sudo firewall-cmd --get-active-zones
   sudo firewall-cmd --zone=public --add-service={dhcp,dns}
   sudo firewall-cmd --permanent --zone=public --add-service={dhcp,dns}
   ```

5. In FreeIPA, add or update the guest A record to `192.168.70.80` so Satellite can resolve the guest through its own DNS. Use this command for a new record from an IPA admin session. The Satellite A record in FreeIPA keeps the LAN address `192.168.0.35`. The isolated DNS helper supplies `192.168.70.35` to clients on `vmbr10`.

   ```bash
   ipa dnsrecord-add kubinfra.com rhel10-pxe01 --a-rec=192.168.70.80
   ```

6. In Satellite, use `KUBINFRA-PXE-ISOLATED` for the provisioning interface. Set the subnet to `192.168.70.0/24`, primary DNS to `192.168.70.1`, and leave the gateway blank. Set **Boot mode** to **DHCP**, **IPAM** to **None**, and set the TFTP and available Templates Capsule as in step 5.4. The DHCP Capsule stays unset because the helper provides the lease. Enter `192.168.70.80` for the guest in Satellite and keep the `kubinfra.com` domain.
7. On the helper or another test system on `vmbr10`, check the DNS response and TFTP transfer.

   ```bash
   dig @192.168.70.1 +short satellite.kubinfra.com A
   tftp -m binary 192.168.70.35 -c get pxelinux.0 /tmp/satellite-pxelinux.0
   ```

   Check for a DNS answer of `192.168.70.35`. Return to step 6 of the main guide for host creation. Before powering on the target, inspect the generated installer URLs. They must use the Satellite FQDN or an address reachable on the isolated network.

The guest can install, register, and fetch content from Satellite on this bridge without a default gateway. Use the Proxmox console to log in. LAN access to the guest requires a routed provisioning network or a separate guest management interface configured after installation.

**Satellite-managed DHCP is also available on a dedicated provisioning subnet.** If your subnet already uses it, associate the **DHCP Capsule** and choose **DHCP** IPAM. Satellite will create its reservation and boot fields. When enabling it on a new subnet, follow the installer-managed DHCP procedure and bind DHCP to the isolated interface. Use one DHCP provider per broadcast domain. [Red Hat Satellite 6.19 DHCP integration](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/integrating_provisioning_infrastructure_services/configuring-dhcp-integration)

## Appendix B — UEFI VM settings

For an OVMF VM, use **OVMF (UEFI)** in Proxmox, add an EFI disk, and select **PXE IPv4** if you use the firmware boot menu. Match the Satellite loader and template to the firmware.

| Firmware setting | Satellite PXE Loader | Template kind and example |
| --- | --- | --- |
| SeaBIOS | **PXELinux BIOS** | PXELinux, `Kickstart default PXELinux` |
| OVMF with Secure Boot off | **Grub2 UEFI** | PXEGrub2, `Kickstart default PXEGrub2` |
| OVMF with Secure Boot on | **Grub2 UEFI SecureBoot** | PXEGrub2, `Kickstart default PXEGrub2` |

1. For a RHEL 10 guest on your RHEL 9 Satellite, prepare the RHEL 10 `grub2-efi-x64` and `shim-x64` boot binaries on the TFTP Capsule as described in section 8.4 of the Satellite guide. The version-specific layout stores `grubx64.efi` and `shimx64.efi` under `/var/lib/tftpboot/bootloader-universe/pxegrub2/redhat/10.1/x86_64/` for the example release, with `boot.efi` and `boot-sb.efi` symlinks. [Red Hat Satellite 6.19 UEFI provisioning and PXE loader options](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/using-network-boot-to-provision-hosts)
2. Associate `Kickstart default PXEGrub2` with the RHEL 10 operating system. Select the corresponding UEFI loader on the Satellite host and enter Build mode.
3. Set the DHCP boot filename to the **actual TFTP-relative path** for the selected loader and verify a TFTP download before starting the VM. With per-host layout, look for `host-config/<mac-with-hyphens>/grub2/boot.efi` or `boot-sb.efi`. With the flat layout, look for `grub2/grubx64.efi` or `grub2/shimx64.efi`. Use `boot-sb.efi` or the corresponding shim for Secure Boot. [Satellite boot loader layout](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/boot-loader-management-and-file-structure)
4. Boot the VM and perform the same installation and registration checks in step 7.

## References

- Satellite 6.19 network setup, network boot workflow, and TFTP file layout. [Networking](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/preparing-networking-for-host-management) · [Network boot provisioning](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/using-network-boot-to-provision-hosts) · [Boot loader management](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/boot-loader-management-and-file-structure)
- Satellite 6.19 installation trees, Red Hat repositories, and download policies. [Provisioning content](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/preparing-provisioning-content) · [Required repositories](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_content/required-red-hat-repositories) · [Download policies](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_content/optimizing-content-synchronization-and-storage)
- Satellite 6.19 content views, activation keys, and template associations. [Content views](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_content/managing-content-views-and-content-view-environments) · [Activation keys](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_content/managing_activation_keys_content-management) · [Provisioning templates](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/provisioning_hosts/preparing-templates-for-provisioning)
- RHEL 10 processor requirements and automated installation. [Supported architectures](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/10.1_release_notes/architectures) · [Preparing a PXE installation source](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automatically_installing_rhel/preparing-a-pxe-installation-source) · [Starting Kickstart installations](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automatically_installing_rhel/starting-kickstart-installations)
- VM firmware, boot order, and DHCP helper configuration. [Proxmox qm options](https://github.com/proxmox/pve-docs/blob/master/generated/qm.1-synopsis.adoc) · [dnsmasq manual](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
