# Grafana Configuration Guide — HPC Cluster Monitoring (`head.param.com`)

This guide covers installing, hardening, and configuring **Grafana OSS** on `head.param.com` to visualize live HPC cluster telemetry collected by **Prometheus** and **Node Exporter**.

**Monitoring Flow:**

```text
Cluster Nodes (storage.param.com:9100) → Node Exporter → Prometheus (head.param.com:9090) → Grafana Web UI (head.param.com:3000)
```

---

## 1. Environment & Service Overview

| Parameter | Value |
| :--- | :--- |
| Target Node | `head.param.com` (Ubuntu 26.04 LTS) |
| Internal Cluster IP (`VMnet1` / `ens37`) | `192.168.100.128` *(Grafana bound here)* |
| External / DMZ IP (`VMnet8` / `ens33`) | `192.168.110.128` *(Grafana blocked here)* |
| Grafana Port & URL | `3000/tcp` — `http://192.168.100.128:3000` |
| Data Source (Prometheus) | `http://192.168.100.128:9090` |
| Monitored Target (Node Exporter) | `storage.param.com` (`192.168.100.20:9100`) |
| Dashboard Imported | Node Exporter Full (Grafana.com ID: `1860`) |

### Prerequisites

- `head.param.com` has internet access on `ens33` (NAT) for APT package downloads.
- Prometheus is active on `http://192.168.100.128:9090` and actively scraping `http://192.168.100.20:9100/metrics` with state `UP`.
- UFW firewall is active on `head.param.com`.

---

## 2. Install Grafana OSS on `head.param.com`

Run all commands in this section on **`head.param.com`**.

### Step 1: Install Prerequisite Packages & Import GPG Key

```bash
sudo apt update
sudo apt install -y apt-transport-https wget gnupg
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - [https://apt.grafana.com/gpg.key](https://apt.grafana.com/gpg.key) | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
```

**Verification:**

```bash
ls -lh /etc/apt/keyrings/grafana.gpg
```

*(Confirms the keyring file exists and is non-empty.)*

### Step 2: Add Stable Repository & Install Grafana

Add only the stable repository (skip the beta repository so pre-release builds do not override stable packages):

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] [https://apt.grafana.com](https://apt.grafana.com) stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
```

**Verification:**

```bash
dpkg -l grafana
```

*(Expected output: package status `ii` with the installed Grafana version.)*

---

## 3. Security Hardening (Restrict Grafana to Internal Cluster Network)

By default, Grafana listens on `0.0.0.0:3000`, which exposes the login portal on the external/DMZ interface (`192.168.110.128`). Apply defense-in-depth at both the application and firewall layers.

### Step 3: Bind Grafana to the Internal IP (`192.168.100.128`)

Open the Grafana configuration file:

```bash
sudo nano /etc/grafana/grafana.ini
```

Locate `;http_addr =` (use `Ctrl + W` to search `http_addr`), remove the leading semicolon `;`, and set it to the internal cluster IP:

```ini
http_addr = 192.168.100.128
```

Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

**Verification:**

```bash
grep '^http_addr' /etc/grafana/grafana.ini
```

Expected output:

```text
http_addr = 192.168.100.128
```

### Step 4: Allow Port 3000 in UFW for Internal Subnet Only

```bash
sudo ufw allow from 192.168.100.0/24 to any port 3000 proto tcp
sudo ufw status numbered
```

*(Confirms `3000/tcp` allows traffic strictly from `192.168.100.0/24` and is not open to `Anywhere`.)*

---

## 4. Enable, Start & Verify the Grafana Service

### Step 5: Start & Enable `grafana-server`

```bash
sudo systemctl daemon-reload
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
sudo systemctl status grafana-server --no-pager
```

*(Expected output: `active (running)`.)*

### Step 6: Verify Socket Binding & External Isolation

```bash
sudo lsof -i:3000
curl -I [http://192.168.100.128:3000](http://192.168.100.128:3000)
curl -I [http://192.168.110.128:3000](http://192.168.110.128:3000)
```

**Expected Verification Output:**

- `sudo lsof -i:3000` → shows `grafana` listening strictly on `TCP head.param.com:3000 (LISTEN)` (not `*:3000`).
- `curl -I http://192.168.100.128:3000` → returns `HTTP/1.1 302 Found` with `Location: /login` (internal access works).
- `curl -I http://192.168.110.128:3000` → returns `curl: (7) Failed to connect to 192.168.110.128 port 3000 after 0 ms: Could not connect to server` (external DMZ access blocked).

---

## 5. Configure Grafana Web UI & Connect Prometheus

### Step 7: Initial Web UI Login

1. Open Firefox on `head.param.
