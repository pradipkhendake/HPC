# HPC Cluster DNS Server Configuration (BIND9 Split-Horizon)

This guide covers configuring a dual-homed **BIND9 Split-Horizon DNS Server** (`head.param.com`) for the `param.com` HPC cluster on Ubuntu Linux.

- **Internal View (`internal`)**: Provides full cluster hostname resolution, recursion, dynamic updates from DHCP, and reverse lookups for internal and DMZ subnets.
- **External View (`external`)**: Exposes only the public gateway/login endpoint (`login.param.com`) and external DNS interface (`head.param.com`), disables recursion, disables zone transfers, and blocks reverse lookups.

---

## Network Architecture & IP Plan

| Interface | VMware Adapter | Mode | Network | Static IP | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ens33` | Network Adapter 1 (`VMnet8`) | NAT | `192.168.110.0/24` | `192.168.110.128/24` | External / DMZ / Login Network |
| `ens37` | Network Adapter 2 (`VMnet1`) | Host-Only | `192.168.100.0/24` | `192.168.100.128/24` | Internal Cluster Network |

### Cluster Node IP Allocation (`param.com`)

| Hostname | Alias (CNAME) | IP Address | Network |
| :--- | :--- | :--- | :--- |
| `head.param.com` | `cluster-head` | `192.168.100.128` / `192.168.110.128` | Internal Cluster / External DMZ |
| `storage.param.com` | `nfs` | `192.168.100.20` | Internal Cluster |
| DHCP Server (DDNS) | — | `192.168.100.30` | Internal Cluster |
| `master1.param.com` | — | `192.168.100.50` | Internal Cluster |
| `master2.param.com` | — | `192.168.100.60` | Internal Cluster |
| `compute-01.param.com` | — | `192.168.100.101` | Internal Cluster |
| `compute-02.param.com` | — | `192.168.100.102` | Internal Cluster |
| `compute-03.param.com` | — | `192.168.100.103` | Internal Cluster |
| `login.param.com` | `submit`, `www` | `192.168.110.70` | External / DMZ / Login |

---

## Step 1: Virtual Network Setup (VMware)

1. Open **Edit → Virtual Network Editor** in VMware.
2. Configure two virtual networks:
   - **N/W 1 (`VMnet8` – NAT)**: Subnet `192.168.110.0/24` (Gateway: `192.168.110.2`) — External / DMZ
   - **N/W 2 (`VMnet1` – Host-Only)**: Subnet `192.168.100.0/24` — Internal Cluster
3. Attach both adapters to the DNS VM:
   - **Network Adapter**: Custom (`VMnet8`)
   - **Network Adapter 2**: Custom (`VMnet1`)

---

## Step 2: Hostname & Static IP Configuration (Netplan)

Set the system hostname:

```bash
sudo hostnamectl set-hostname head.param.com
```

Edit the Netplan configuration file:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Add the following configuration (replace `macaddress` with your `ens33` MAC address):

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.110.128/24
      routes:
        - to: default
          via: 192.168.110.2
      nameservers:
        search: [param.com]
        addresses:
          - 192.168.110.128
          - 192.168.110.2
      match:
        macaddress: 00:0c:29:d0:82:e6
      set-name: ens33
    ens37:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.100.128/24
```

Test and apply the network configuration:

```bash
sudo netplan try
sudo netplan apply
```

Verify the assigned IP addresses:

```bash
ip -br a
```

Expected output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens33            UP             192.168.110.128/24 fe80::20c:29ff:fed0:82e6/64
ens37            UP             192.168.100.128/24 fe80::20c:29ff:fed0:82f0/64
```

---

## Step 3: Install BIND9

```bash
sudo apt update
sudo apt install bind9 bind9-utils -y
```

Verify the configuration directory:

```bash
cd /etc/bind
ls
```

---

## Step 4: Configure Access Control Lists (`named.conf.acl`)

Create `/etc/bind/named.conf.acl`:

```bash
sudo nano /etc/bind/named.conf.acl
```

```conf
// Access Control Lists
acl "internal-network" {
    192.168.110.0/24;  // DMZ / Login Network
    192.168.100.0/24;  // Internal Cluster Network
    127.0.0.1;         // Localhost (IPv4)
    ::1;               // Localhost (IPv6)
};

acl "external-clients" {
    any;               // Everyone else (researchers via VPN/SSH)
};

acl "trusted-servers" {
    192.168.100.50;    // master-1
    192.168.100.60;    // master-2
};
```

---

## Step 5: Configure Global Options (`named.conf.options`)

Edit `/etc/bind/named.conf.options`:

```bash
sudo nano /etc/bind/named.conf.options
```

```conf
options {
    directory "/var/cache/bind";

    // Listen on internal, external/DMZ, and loopback interfaces
    listen-on { 192.168.100.128; 192.168.110.128; 127.0.0.1; };
    listen-on-v6 { none; };

    // Default query handling (controlled by views)
    allow-query { any; };

    // Forward external / unknown queries to upstream resolvers
    forwarders {
        8.8.8.8;       // Google DNS
        8.8.4.4;       // Google DNS
        1.1.1.1;       // Cloudflare DNS
    };

    // DNSSEC Validation
    dnssec-validation auto;

    // Security: Rate limiting
    rate-limit {
        responses-per-second 50;
        window 5;
    };

    // Security: Hide BIND version
    version "not disclosed";
};
```

---

## Step 6: Configure Split-Horizon Views (`named.conf.local`)

Edit `/etc/bind/named.conf.local`:

```bash
sudo nano /etc/bind/named.conf.local
```

```conf
include "/etc/bind/named.conf.acl";
// include "/etc/bind/named.conf.options"; // Already included in /etc/bind/named.conf

// ============================================================
// View 1: INTERNAL - Full cluster visibility
// ============================================================
view "internal" {
    match-clients { "internal-network"; };

    // Allow recursion for internal clients
    allow-recursion { "internal-network"; };

    // Internal forward zone with ALL records
    zone "param.com" IN {
        type master;
        file "/etc/bind/zones/internal/db.param.com.internal";
        allow-transfer { "trusted-servers"; };
        also-notify { 192.168.100.60; };
        // Enable dynamic updates for compute nodes
        allow-update { 192.168.100.30; }; // Only DHCP server IP
    };

    // Internal reverse zones
    zone "100.168.192.in-addr.arpa" IN {
        type master;
        file "/etc/bind/zones/internal/db.192.168.100.internal";
        allow-transfer { "trusted-servers"; };
    };

    zone "110.168.192.in-addr.arpa" IN {
        type master;
        file "/etc/bind/zones/internal/db.192.168.110.internal";
        allow-transfer { "trusted-servers"; };
    };
};

// ============================================================
// View 2: EXTERNAL - Limited public records only
// ============================================================
view "external" {
    match-clients { "external-clients"; };

    // No recursion for external clients
    allow-recursion { none; };

    // External forward zone - Limited records only
    zone "param.com" IN {
        type master;
        file "/etc/bind/zones/external/db.param.com.external";
        allow-transfer { none; }; // No external transfer
    };

    // No external reverse lookups
    // External clients cannot reverse-lookup internal IPs
};
```

---

## Step 7: Update Primary BIND Configuration (`named.conf`)

Edit `/etc/bind/named.conf` to comment out root hints / default zones outside of `view` blocks:

```bash
sudo nano /etc/bind/named.conf
```

```conf
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian for information on the
// structure of BIND configuration files in Debian, *BEFORE* you customize
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
// include "/etc/bind/named.conf.root-hints";
```

---

## Step 8: Create Zone Directories & Set Permissions

```bash
sudo mkdir -p /etc/bind/zones/internal /etc/bind/zones/external
sudo chown -R root:bind /etc/bind/zones
sudo chmod -R 750 /etc/bind/zones
```

---

## Step 9: Create Forward Zone Files

### 9.1 Internal Forward Zone (`/etc/bind/zones/internal/db.param.com.internal`)

```bash
sudo nano /etc/bind/zones/internal/db.param.com.internal
```

```dns
$TTL 86400
@       IN  SOA head.param.com. admin.param.com. (
                2026122201 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Minimum

; Name Servers
@       IN  NS  head.param.com.

; Virtual IP (Cluster Head)
@       IN  A   192.168.100.128
head    IN  A   192.168.100.128

; Master Nodes
master1 IN  A   192.168.100.50
master2 IN  A   192.168.100.60

; Login / DMZ
login   IN  A   192.168.110.70

; Storage
storage IN  A   192.168.100.20

; Compute Nodes
compute-01  IN  A   192.168.100.101
compute-02  IN  A   192.168.100.102
compute-03  IN  A   192.168.100.103

; Aliases (Optional)
cluster-head    IN  CNAME   @
submit          IN  CNAME   login
nfs             IN  CNAME   storage
```

### 9.2 External Forward Zone (`/etc/bind/zones/external/db.param.com.external`)

```bash
sudo nano /etc/bind/zones/external/db.param.com.external
```

```dns
$TTL 86400
@       IN  SOA head.param.com. admin.param.com. (
                2026122201 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Minimum

; Name Servers (Public)
@       IN  NS  head.param.com.
head    IN  A   192.168.110.128

; ---- Public Services Only ----
; Login / Gateway - only exposed endpoint
login   IN  A       192.168.110.70
submit  IN  CNAME   login
www     IN  CNAME   login
```

---

## Step 10: Create Internal Reverse Zone Files

### 10.1 Internal Cluster Reverse Zone (`/etc/bind/zones/internal/db.192.168.100.internal`)

```bash
sudo nano /etc/bind/zones/internal/db.192.168.100.internal
```

```dns
$TTL 86400
@       IN  SOA head.param.com. admin.param.com. (
                2026122201 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Minimum

; Name Server
@       IN  NS  head.param.com.

; Head & Master Nodes
128     IN  PTR head.param.com.
50      IN  PTR master1.param.com.
60      IN  PTR master2.param.com.

; Storage
20      IN  PTR storage.param.com.

; Compute Nodes
101     IN  PTR compute-01.param.com.
102     IN  PTR compute-02.param.com.
103     IN  PTR compute-03.param.com.
```

### 10.2 DMZ / Login Reverse Zone (`/etc/bind/zones/internal/db.192.168.110.internal`)

```bash
sudo nano /etc/bind/zones/internal/db.192.168.110.internal
```

```dns
$TTL 86400
@       IN  SOA head.param.com. admin.param.com. (
                2026122201 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Minimum

; Name Server
@       IN  NS  head.param.com.

; Head / DMZ Interface
128     IN  PTR head.param.com.

; Login Node
70      IN  PTR login.param.com.
```

---

## Step 11: Validate, Restart & Verify BIND9 Service

Validate BIND9 syntax and all zone files:

```bash
sudo named-checkconf
sudo named-checkzone param.com /etc/bind/zones/internal/db.param.com.internal
sudo named-checkzone param.com /etc/bind/zones/external/db.param.com.external
sudo named-checkzone 100.168.192.in-addr.arpa /etc/bind/zones/internal/db.192.168.100.internal
sudo named-checkzone 110.168.192.in-addr.arpa /etc/bind/zones/internal/db.192.168.110.internal
```

Restart, enable, and check the BIND9 service and listening port:

```bash
sudo systemctl restart named
sudo systemctl enable named
sudo systemctl status named
sudo lsof -i :53
```

---

## Step 12: DNS Resolution Tests

### 12.1 Internal Forward & Reverse DNS Tests

```bash
# Forward lookups (A records)
dig @192.168.100.128 param.com
dig @192.168.100.128 head.param.com
dig @192.168.100.128 login.param.com
dig @192.168.100.128 storage.param.com
dig @192.168.100.128 master1.param.com
dig @192.168.100.128 master2.param.com
dig @192.168.100.128 compute-01.param.com
dig @192.168.100.128 compute-02.param.com
dig @192.168.100.128 compute-03.param.com

# Reverse lookups (PTR records)
dig @192.168.100.128 -x 192.168.110.128
dig @192.168.100.128 -x 192.168.100.50
dig @192.168.100.128 -x 192.168.100.60
dig @192.168.100.128 -x 192.168.110.70
dig @192.168.100.128 -x 192.168.100.20
dig @192.168.100.128 -x 192.168.100.101
dig @192.168.100.128 -x 192.168.100.102
dig @192.168.100.128 -x 192.168.100.103
```

Expected clean output:

```text
param.com            -> 192.168.100.128
head.param.com       -> 192.168.100.128
login.param.com      -> 192.168.110.70
storage.param.com    -> 192.168.100.20
master1.param.com    -> 192.168.100.50
master2.param.com    -> 192.168.100.60
compute-01.param.com -> 192.168.100.101
compute-02.param.com -> 192.168.100.102
compute-03.param.com -> 192.168.100.103

192.168.110.128      -> head.param.com.
192.168.100.50       -> master1.param.com.
192.168.100.60       -> master2.param.com.
192.168.110.70       -> login.param.com.
192.168.100.20       -> storage.param.com.
192.168.100.101      -> compute-01.param.com.
192.168.100.102      -> compute-02.param.com.
192.168.100.103      -> compute-03.param.com.
```

### 12.2 External Forward & Reverse DNS Tests

```bash
dig @192.168.110.128 master1.param.com
dig @192.168.110.128 master2.param.com
dig @192.168.110.128 compute-01.param.com
dig @192.168.110.128 login.param.com
dig @192.168.110.128 -x 192.168.100.101
```

---

## Troubleshooting (Common Errors Fixed)

| File | Error Fixed |
| :--- | :--- |
| `/etc/bind/named.conf.local` | Duplicate `options` block — removed/commented out the extra `include "/etc/bind/named.conf.options";` line. |
| `/etc/bind/named.conf` | `default-zones` / `root-hints` conflict with `view` blocks — commented out `include "/etc/bind/named.conf.root-hints";` / `include "/etc/bind/named.conf.default-zones";` (or moved inside a `view`). |
