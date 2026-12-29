# HPC Cluster Monitoring Setup (Nagios XI Server & NCPA Client)

This guide covers deploying **Nagios XI** (`2026R2.1.1`) as a prebuilt VMware OVA appliance and configuring the **Nagios Cross-Platform Agent (NCPA)** on Ubuntu HPC cluster nodes (`storage.param.com` / `192.168.100.20`) for active host and service monitoring.

- **Nagios XI Server (VMware OVA)**: Runs on CentOS Stream 9, provides the Neptune Web UI, Configuration Wizards, and active alerting/status dashboards.
- **NCPA Client (`storage.param.com:5693`)**: Exposes authenticated REST API checks for CPU, memory, processes, and NFS/LVM mount point disk utilization (`/`, `/exports/home`, `/exports/opt`, `/exports/project`).

---

## Node Role & Port Mapping

| Component | Host / IP | OS / Platform | Port / Protocol | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Nagios XI Server | Nagios XI VM *(DHCP / Static)* | CentOS Stream 9 (VMware OVA) | `80/tcp`, `443/tcp` | Web UI (`http://<NAGIOS_XI_IP>/nagiosxi/`) |
| NCPA Client Agent | `storage.param.com` (`192.168.100.20`) | Ubuntu 26.04 LTS | `5693/tcp` | Authenticated via `community_string = hpcsa` |

---

## Part 1: Deploy Nagios XI Server (VMware OVA)

### Step 1: Download the Nagios XI OVA Image

1. Go to `https://www.nagios.com/products` (Nagios XI product page) and click **Start 30-Day Trial** (or **Start Free Trial**).
2. Complete the registration form to receive your **Download Center** link via email.
3. Open the link from your email, select the **Virtual machine** tab, locate the **VMware Workstation** (`64-bit .ova`) row, and click **Download**.
4. Extract the downloaded archive to locate the `.ova` file.

### Step 2: Import & Power On in VMware Workstation Pro

1. Open **VMware Workstation Pro**.
2. Click **File → Open** (`Ctrl + O`).
3. Browse to the extracted folder, select the Nagios XI `.ova` file (e.g., `nagiosxi-*.ova`), and click **Open**.
4. Set the VM name (e.g., `Nagios XI`) and local storage path, then click **Import**.
5. Once the import completes, attach a network adapter connected to the internal cluster network (`VMnet1` / `192.168.100.0/24`) if monitoring internal HPC nodes directly, then click **Power on this virtual machine**.
6. After boot completes, note the management IP URL and default CLI credentials shown on the console banner:
   - **Web UI URL**: `http://<NAGIOS_XI_IP>`
   - **Default CLI Login**: `root` / `nagiosxi`

### Step 3: Complete the 6-Step Web Installation Wizard

Open `http://<NAGIOS_XI_IP>` in a browser, click **Access Nagios XI**, and complete the setup wizard:

1. **Step 1 — License / Trial Selection**:
   - Select **Start for Free** and click **Continue**.
   - Choose **Home Lab Limited** (free non-commercial license for up to 7 nodes and 100 services) or **Commercial Evaluation** (30-day full trial).
   - Enter your **First Name**, **Last Name**, and **Email Address**, obtain/apply your key, and click **Continue**.
2. **Step 2 — Choose a Theme**:
   - Select **Neptune** *(newest interface)* or **Modern Dark**, then click **Continue**.
3. **Step 3 — General System Settings**:
   - Verify the **Program URL** (e.g., `http://<NAGIOS_XI_IP>/nagiosxi/`), set **Timezone** and **Language**, optionally enable **Use HTTPS only**, and click **Continue**.
4. **Step 4 — Admin Account Settings**:
   - Configure the `nagiosadmin` superuser **Password**, **Full Name**, and **Email Address**, then click **Continue**.
5. **Step 5 — Notification Setup**:
   - Select **Setup Notifications** to review defaults now or **Setup Later**, then click **Continue**.
6. **Step 6 — Summary & License Agreement**:
   - Review your selections and click **Finish Install**.
   - Once **Installation Complete** appears, click **Login to Nagios XI**.
   - Sign in with `nagiosadmin`, check **I have read, understood, and agree to be bound by the terms of the license above**, and click **Submit**.

---

## Part 2: Install & Configure NCPA Agent *(Run on Client Node: `storage.param.com`)*

### Step 1: Add the Official Nagios APT Repository

Run the following commands on the Ubuntu client node (`192.168.100.20`):

```bash
# Install HTTPS transport and create keyrings directory
sudo apt-get update
sudo apt-get install -y apt-transport-https curl gnupg
sudo mkdir -m 0755 -p /etc/apt/keyrings/

# Download and import the Nagios V3 GPG key
curl -fsSL [https://repo.nagios.com/GPG-KEY-NAGIOS-V3](https://repo.nagios.com/GPG-KEY-NAGIOS-V3) | sudo gpg --dearmor -o /etc/apt/keyrings/GPG-KEY-NAGIOS-V3.gpg

# Add the Nagios DEB822 repository
cat <<EOF /etc/apt/sources.list.d/nagios.sources sudo tee |> /dev/null
Types: deb
URIs: [https://repo.nagios.com/deb/$(lsb_release](https://repo.nagios.com/deb/$(lsb_release) -cs)
Suites: /
Signed-By: /etc/apt/keyrings/GPG-KEY-NAGIOS-V3.gpg
EOF

# Update APT cache
sudo apt-get update
```

### Step 2: Install NCPA

```bash
sudo apt-get install -y ncpa
```

### Step 3: Configure the NCPA API Token

Edit `/usr/local/ncpa/etc/ncpa.cfg`:

```bash
sudo nano /usr/local/ncpa/etc/ncpa.cfg
```

Locate the `[api]` section and set `community_string`:

```ini
[api]
# The token used to log into the NCPA web GUI and authenticate API / check_ncpa.py requests
community_string = hpcsa
```

Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

### Step 4: Restart Service & Allow Port `5693` in Firewall

```bash
sudo systemctl enable --now ncpa.service
sudo systemctl restart ncpa.service
sudo systemctl status ncpa.service --no-pager
```

If UFW is active on the client node, allow NCPA traffic on port `5693/tcp` from the internal cluster subnet:

```bash
sudo ufw allow from 192.168.100.0/24 to any port 5693 proto tcp
sudo ufw reload
```

---

## Part 3: Add the Linux Client Host in Nagios XI Web UI

### Step 1: Launch the Linux Server (NCPA) Wizard

1. Log in to the **Nagios XI** Web UI.
2. In the left navigation menu, go to **Configure → Configuration Tools → Configuration Wizards**.
3. Search for `linux` and select **Linux Server** (*Monitor a remote Linux server, with NCPA*).

### Step 2: Connect to the NCPA Agent (Wizard Step 1)

Enter the client connection details and click **Next >**:

| Field | Value |
| :--- | :--- |
| **Address** | `192.168.100.20` |
| **Port** | `5693` |
| **Do not verify SSL certificate** | Checked (`✓`) |
| **Token** | `hpcsa` |
| **System** | `Ubuntu` |

### Step 3: Configure Monitored Metrics & Apply (Wizard Step 2)

1. Confirm **Host Information**:
   - **Address**: `192.168.100.20`
   - **Host Name**: `192.168.100.20` *(or `storage.param.com`)*
   - **Port**: `5693`
   - **System**: `Ubuntu`
2. Select and tune **System Metrics**, **Memory Metrics**, and **Disk Usage** checks (e.g., `Ping`, `Total Processes` [Warn: `150`, Crit: `250`], `CPU Usage` [Warn: `20%`, Crit: `40%`, average across cores], `User Count` [Warn: `2`, Crit: `4`], and disk partitions `/`, `/exports/home`, `/exports/opt`, `/exports/project`).
3. Proceed through the remaining wizard steps and click **Finish** / **Apply Configuration**.
4. Confirm the banner displays: **`Configuration applied successfully.`**

---

## Part 4: Verify Host & Service Status

Click **View status details for 192.168.100.20** (or navigate to **Service Status** for `192.168.100.20`) and confirm the host is **Up** and checks report **Ok**:

| Host | Service | Expected Status | Sample Status Information |
| :--- | :--- | :--- | :--- |
| `192.168.100.20` | `CPU Usage` | `Ok` | `OK: Percent was 0.00 %` |
| `192.168.100.20` | `Disk Usage on /` | `Ok` | `OK: Used disk space was 22.30 % (Total: 48.91 GiB)` |
| `192.168.100.20` | `Disk Usage on /exports/home` | `Ok` | `OK: Used disk space was 0.00 % (Total: 4.84 GiB)` |
| `192.168.100.20` | `Disk Usage on /exports/opt` | `Ok` | `OK: Used disk space was 0.00 % (Total: 1.90 GiB)` |
| `192.168.100.20` | `Disk Usage on /exports/project` | `Ok` | `OK: Used disk space was 0.00 % (Total: 7.75 GiB)` |
