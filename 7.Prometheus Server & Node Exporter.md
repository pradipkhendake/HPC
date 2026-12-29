# HPC Cluster Monitoring Setup (Prometheus Server & Node Exporter)

This guide covers installing and configuring **Node Exporter** (`v1.13.1`) on the storage node (`storage.param.com`) and **Prometheus Server** (`v3.17.0`) on the head node (`head.param.com`) to collect and monitor live telemetry across the `param.com` HPC cluster.

- **Node Exporter (`storage.param.com:9100`)**: Exposes host-level CPU, memory, disk I/O, and network metrics over the internal cluster network (`VMnet1`).
- **Prometheus Server (`head.param.com:9090`)**: Scrapes metrics from `192.168.100.20:9100` every 15 seconds, stores time-series data in `/var/lib/prometheus`, and restricts Web UI access to the internal subnet (`192.168.100.0/24`).

---

## Node Role & Port Mapping

| Node | `VMnet1` IP | Role | Port | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `storage.param.com` | `192.168.100.20` | Node Exporter | `9100/tcp` | Uses temporary NAT adapter to download from GitHub; serves metrics over `VMnet1` |
| `head.param.com` | `192.168.100.128` (`192.168.110.128` on NAT) | Prometheus Server | `9090/tcp` | Scrapes `192.168.100.20:9100` and serves the Web UI |

---

## Step 1: Install & Start Node Exporter *(Run on `storage.param.com`)*

### 1.1 Download & Extract Node Exporter

```bash
cd /opt
sudo wget [https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz](https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz)
sudo tar -xvf node_exporter-1.13.1.linux-amd64.tar.gz
sudo mv node_exporter-1.13.1.linux-amd64 node_exporter
```

### 1.2 Create Dedicated User & Systemd Service

Create a non-login system user and set ownership:

```bash
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo chown -R node_exporter:node_exporter /opt/node_exporter
```

Create the systemd service file:

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

Paste the following configuration:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/opt/node_exporter/node_exporter --web.listen-address=0.0.0.0:9100

[Install]
WantedBy=multi-user.target
```

Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

### 1.3 Start, Enable & Allow Through Firewall (if UFW is active)

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter --no-pager
```

Allow port `9100/tcp` from the internal cluster subnet:

```bash
sudo ufw allow from 192.168.100.0/24 to any port 9100 proto tcp
sudo ufw reload
```

### 1.4 Verify Metrics Locally on `storage.param.com`

```bash
curl -s [http://192.168.100.20:9100/metrics](http://192.168.100.20:9100/metrics) | head -n 20
```

---

## Step 2: Install & Configure Prometheus *(Run on `head.param.com`)*

### 2.1 Verify `head.param.com` Can Reach `storage.param.com` Node Exporter

```bash
curl -s [http://192.168.100.20:9100/metrics](http://192.168.100.20:9100/metrics) | head -n 5
```

### 2.2 Download & Extract Prometheus Server

```bash
cd /opt
sudo wget [https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz)
sudo tar -xvf prometheus-3.17.0.linux-amd64.tar.gz
sudo mv prometheus-3.17.0.linux-amd64 prometheus
```

### 2.3 Configure `/opt/prometheus/prometheus.yml`

Back up the default configuration and edit `prometheus.yml`:

```bash
cd /opt/prometheus
sudo cp prometheus.yml prometheus.yml.bak
sudo nano /opt/prometheus/prometheus.yml
```

```yaml
# Global configuration
global:
  scrape_interval: 15s     # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. Default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# Scrape configurations
scrape_configs:
  # Prometheus self-monitoring
  - job_name: "prometheus"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ["localhost:9090"]
        labels:
          app: "prometheus"
    scrape_native_histograms: true

  # HPC Cluster Node Exporter targets
  - job_name: "node_exporter"
    static_configs:
      - targets: ["192.168.100.20:9100"]
```

Validate the configuration syntax before starting Prometheus:

```bash
/opt/prometheus/promtool check config /opt/prometheus/prometheus.yml
```

### 2.4 Allow Internal Cluster Access Through UFW

```bash
sudo ufw allow from 192.168.100.0/24 to any port 9090 proto tcp
sudo ufw reload
sudo ufw status
```

### 2.5 Create Dedicated User & Systemd Service

Create the `prometheus` user, TSDB data directory, and set ownership:

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir -p /var/lib/prometheus
sudo chown -R prometheus:prometheus /opt/prometheus /var/lib/prometheus
```

Create `/etc/systemd/system/prometheus.service`:

```bash
sudo tee /etc/systemd/system/prometheus.service >/dev/null <<'EOF'
[Unit]
Description=Prometheus Monitoring Server
After=network.target

[Service]
User=prometheus
Group=prometheus
WorkingDirectory=/opt/prometheus
ExecStart=/opt/prometheus/prometheus \
  --config.file=/opt/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus

[Install]
WantedBy=multi-user.target
EOF
```

Reload systemd, start/enable the service, and verify status:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus --no-pager
```

---

## Step 3: View `storage.param.com` Metrics in the Prometheus Web UI

Open a web browser on `head.param.com` and navigate to:

```text
[http://192.168.100.128:9090](http://192.168.100.128:9090)
```

### 3.1 Confirm `storage.param.com` Is Being Scraped

1. In the top menu, click **Status → Target health** (or **Status → Targets**).
2. Under `node_exporter`, confirm `http://192.168.100.20:9100/metrics` displays **State = `UP`** (green).
