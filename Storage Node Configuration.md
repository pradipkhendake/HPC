# HPC Cluster Storage Node Configuration (LVM + NFSv4)

This guide covers configuring the dedicated **Storage Node** (`storage.param.com` / `192.168.100.20`) for the `param.com` HPC cluster on Ubuntu Linux using **LVM** and **NFSv4**.

- **Storage Backend**: Dedicated 25 GB virtual SCSI disk (`/dev/sdb`) partitioned with MBR/LVM (`8e`) into a single Volume Group (`nfs-vg`, 8 MiB Physical Extent size) and three Logical Volumes.
- **NFSv4 Pseudo-Root (`/exports`)**: Exports shared user home directories (`/exports/home`), project/scratch storage (`/exports/project`), and a read-only software stack (`/exports/opt`) over the internal cluster network (`192.168.100.0/24`).

---

## Planned Disk, LVM & NFS Mapping

| Layer / Share | Device / LV Name | Size (8 MiB PE) | Storage Node Mount | NFSv4 Export Policy |
| :--- | :--- | :--- | :--- | :--- |
| Root Pseudo-FS | *(directory)* | — | `/exports` | `*(ro,fsid=0,crossmnt,no_subtree_check)` |
| Home Directories | `/dev/nfs-vg/home-nfs` | 5 GiB (640 LE) | `/exports/home` | `compute-*.param.com(rw,sync,no_subtree_check,no_root_squash,fsid=1)` |
| Project / Scratch Data | `/dev/nfs-vg/project-data` | 8 GiB (1024 LE) | `/exports/project` | `192.168.100.0/24(rw,async,no_subtree_check,no_root_squash,fsid=2)` |
| Software Stack | `/dev/nfs-vg/opt-env` | 2 GiB (256 LE) | `/exports/opt` | `192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)` |

---

## Step 1: Set Hostname & Add a 25 GB Virtual Disk (VMware)

Set the system hostname:

```bash
sudo hostnamectl set-hostname storage.param.com
```

Add the secondary storage disk in VMware:

1. Power off (or hot-add on) the `storage.param.com` VM.
2. Open **VM → Settings → Add → Hard Disk → SCSI/NVMe → Create a new virtual disk → 25 GB**.
3. Keep the network adapter on **Bridged** or **NAT** temporarily so `apt` can download packages before switching to Host-Only (`VMnet1`) in Step 7.

Verify the new 25 GB disk (`/dev/sdb`) is detected:

```bash
lsblk
```

Expected disk entries:

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   50G  0 disk
├─sda1   8:1    0    1M  0 part
└─sda2   8:2    0   50G  0 part /
sdb      8:16   0   25G  0 disk
```

---

## Step 2: Install Required Packages

```bash
sudo apt update
sudo apt install -y lvm2 nfs-kernel-server bind9-dnsutils
```

---

## Step 3: Partition `/dev/sdb` with `fdisk`

Launch `fdisk` on `/dev/sdb`:

```bash
sudo fdisk /dev/sdb
```

Follow this partition sequence inside `fdisk`:

| Action | Keys to Enter in `fdisk` | Result |
| :--- | :--- | :--- |
| View empty table | `p` | Confirms clean `/dev/sdb` |
| Primary partition 1 (`/home` PV) | `n` → `p` → `1` → `Enter` (default `2048`) → `+5G` | Creates `sdb1` (5G) |
| Extended container | `n` → `e` → `2` → `Enter` (default) → `+15G` (or `Enter`) | Creates `sdb2` (15G) |
| Logical partition 5 (`/opt` PV) | `n` → `l` → `Enter` (default) → `+2G` | Creates `sdb5` (2G) |
| Logical partition 6 (`/project` PV) | `n` → `l` → `Enter` (default) → `+10G` | Creates `sdb6` (10G) |
| Set type to Linux LVM (`8e`) | `t` → `1` → `8e` | Sets `sdb1` = Linux LVM |
| Set type to Linux LVM (`8e`) | `t` → `5` → `8e` | Sets `sdb5` = Linux LVM |
| Set type to Linux LVM (`8e`) | `t` → `6` → `8e` | Sets `sdb6` = Linux LVM |
| Review & write | `p` → `w` | Saves table (leave `sdb2` untouched and unformatted) |

Inform the kernel of the new partition table and verify:

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
sudo fdisk -l /dev/sdb
```

Expected output:

```text
NAME   MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
sdb      8:16   0  25G  0 disk
├─sdb1   8:17   0   5G  0 part
├─sdb2   8:18   0   1K  0 part
├─sdb5   8:21   0   2G  0 part
└─sdb6   8:22   0  10G  0 part
```

```text
Device     Boot    Start      End  Sectors Size Id Type
/dev/sdb1           2048 10487807 10485760   5G 8e Linux LVM
/dev/sdb2       10487808 41945087 31457280  15G  5 Extended
/dev/sdb5       10489856 14684159  4194304   2G 8e Linux LVM
/dev/sdb6       14686208 35657727 20971520  10G 8e Linux LVM
```

---

## Step 4: Configure LVM (PV, VG, LV), Format & Mount

### 4.1 Create Physical Volumes (PV)

```bash
sudo pvcreate /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo pvs
```

Expected output:

```text
  PV         VG Fmt  Attr PSize  PFree
  /dev/sdb1     lvm2 ---   5.00g  5.00g
  /dev/sdb5     lvm2 ---   2.00g  2.00g
  /dev/sdb6     lvm2 ---  10.00g 10.00g
```

### 4.2 Create Volume Group (VG) with 8 MiB Physical Extent Size

```bash
sudo vgcreate -s 8M nfs-vg /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo vgs
```

Expected output:

```text
  VG     #PV #LV #SN Attr   VSize   VFree
  nfs-vg   3   0   0 wz--n- <16.98g <16.98g
```

### 4.3 Create Logical Volumes (LV) by Logical Extent (`-l`)

```bash
sudo lvcreate -l 256 -n opt-env nfs-vg
sudo lvcreate -l 1024 -n project-data nfs-vg
sudo lvcreate -l 640 -n home-nfs nfs-vg
sudo lvs
```

Expected output:

```text
  LV           VG     Attr       LSize
  home-nfs     nfs-vg -wi-a----- 5.00g
  opt-env      nfs-vg -wi-a----- 2.00g
  project-data nfs-vg -wi-a----- 8.00g
```

### 4.4 Format Logical Volumes with `ext4`

```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
sudo mkfs.ext4 /dev/nfs-vg/opt-env
sudo mkfs.ext4 /dev/nfs-vg/project-data
```

### 4.5 Create Export Directories & Persist Mounts in `/etc/fstab`

Create the NFSv4 export tree:

```bash
sudo mkdir -p /exports/{home,project,opt}
```

Edit `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Append these three lines:

```text
/dev/nfs-vg/home-nfs      /exports/home     ext4  defaults  0 0
/dev/nfs-vg/opt-env       /exports/opt      ext4  defaults  0 0
/dev/nfs-vg/project-data  /exports/project  ext4  defaults  0 0
```

Reload systemd, mount all volumes, and set base ownership and permissions:

```bash
sudo systemctl daemon-reload
sudo mount -a
sudo chown -R nobody:nogroup /exports
sudo chmod -R 777 /exports
```

---

## Step 5: Configure NFS Server & ID Mapping

### 5.1 Configure `/etc/default/nfs-kernel-server`

```bash
sudo nano /etc/default/nfs-kernel-server
```

```conf
# Runtime priority of server (see nice(1))
RPCNFSDPRIORITY=0
RPCNFSDCOUNT=8

# Do you want to start the svcgssd daemon? It is only required for Kerberos
# exports. Valid alternatives are "yes" and "no"; the default is "no".
NEED_SVCGSSD=""
```

### 5.2 Configure `/etc/idmapd.conf`

```bash
sudo nano /etc/idmapd.conf
```

```ini
[General]
# Verbosity = 0
# Set your own domain here, if it differs from FQDN minus hostname
Domain = param.com

[Mapping]
# Nobody-User = nobody
# Nobody-Group = nogroup
```

---

## Step 6: Configure `/etc/exports` & Start NFS Service

Edit `/etc/exports`:

```bash
sudo nano /etc/exports
```

```conf
# NFSv4 Pseudo-Root
/exports          *(ro,fsid=0,crossmnt,no_subtree_check)

# User Home Directories (integrity matters)
/exports/home     compute-*.param.com(rw,sync,no_subtree_check,no_root_squash,fsid=1)

# Scratch / Project Space (speed matters, transient data)
/exports/project  192.168.100.0/24(rw,async,no_subtree_check,no_root_squash,fsid=2)

# Shared Software Stack (read-only, safe)
/exports/opt      192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)
```

Export all shares, restart/enable the NFS server, and verify exports:

```bash
sudo exportfs -rav
sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
sudo systemctl status nfs-kernel-server --no-pager
showmount -e localhost
```

---

## Step 7: Switch to Static Host-Only Network (`VMnet1`)

### 7.1 Switch the VMware Network Adapter

In VMware, go to **VM → Settings → Network Adapter**, select **Custom: Specific virtual network**, choose **VMnet1 (Host-only)**, and click **OK**.

### 7.2 Inspect & Update Netplan Configuration

Confirm `01-network-manager-all.yaml` only defines the renderer:

```bash
sudo cat /etc/netplan/01-network-manager-all.yaml
```

Edit `/etc/netplan/00-installer-config.yaml`:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.100.20/24
      nameservers:
        search:
          - param.com
        addresses:
          - 192.168.100.128
```

### 7.3 Apply Netplan & Verify Network Settings

```bash
sudo netplan try
sudo netplan apply
sudo systemctl restart NetworkManager
ip -br a
resolvectl status ens33
```

---

## Step 8: Restart NFS & Verify Cluster DNS Resolution

Run these verification checks on `storage.param.com`:

```bash
sudo systemctl restart nfs-kernel-server
ping -c 3 192.168.100.128
ping -c 3 head.param.com
dig +short storage.param.com
dig +short nfs.param.com
dig +short -x 192.168.100.20
```

---

## Troubleshooting (DNS Port 53 Timeout)

If `dig @192.168.100.128` times out, the firewall on `head.param.com` may be blocking DNS traffic on port `53`. Switch to the **`head.param.com`** terminal and allow DNS queries from the internal cluster subnet:

```bash
sudo ufw status
sudo ufw allow from 192.168.100.0/24 to any port 53
sudo ufw reload
sudo ufw status
```

Then re-run the `dig` verification commands from Step 8 on `storage.param.com`.
