# Prometheus Alertmanager Setup with Telegram Alerts

This guide covers installing **Prometheus Alertmanager** (`v0.25.0`), configuring **Telegram Bot** alert notifications, connecting **Prometheus** with basic `NodeDown` alert rules, and testing alert delivery via `amtool`.

---

## Step 1: Create a Telegram Bot & Get Your Chat ID

1. Open Telegram and search for **`@BotFather`**.
2. Send `/newbot` and follow the prompts to name your bot.
3. Copy the generated **Bot API Token** (format: `<bot_id>:<secret>`).
4. Start a chat with your new bot and send any message (e.g., `hi`).
5. Fetch your `chat_id` from the Telegram Bot API by running this in the terminal (replace `<YOUR_BOT_TOKEN>` with your token):

```bash
HOST="api.telegram.org"
TOKEN="<YOUR_BOT_TOKEN>"
curl -s "https://${HOST}/bot${TOKEN}/getUpdates"
```

Find `"chat":{"id":<YOUR_CHAT_ID>,...}` in the JSON output and copy the numeric `chat_id`.

---

## Step 2: Download and Install Alertmanager

Download `v0.25.0`, extract the archive, and move `alertmanager` and `amtool` to `/usr/local/bin/`:

```bash
wget [https://github.com/prometheus/alertmanager/releases/download/v0.25.0/alertmanager-0.25.0.linux-amd64.tar.gz](https://github.com/prometheus/alertmanager/releases/download/v0.25.0/alertmanager-0.25.0.linux-amd64.tar.gz)
tar -xvzf alertmanager-0.25.0.linux-amd64.tar.gz
sudo mv alertmanager-0.25.0.linux-amd64/alertmanager /usr/local/bin/
sudo mv alertmanager-0.25.0.linux-amd64/amtool /usr/local/bin/
```

---

## Step 3: Configure Alertmanager (`alertmanager.yml`)

Create the configuration directory and open `/etc/alertmanager/alertmanager.yml`:

```bash
sudo mkdir -p /etc/alertmanager
sudo nano /etc/alertmanager/alertmanager.yml
```

Add the following configuration (replace `<YOUR_BOT_TOKEN>` and `<YOUR_CHAT_ID>` with your actual values):

```yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: telegram_alert

receivers:
  - name: telegram_alert
    telegram_configs:
      - bot_token: '<YOUR_BOT_TOKEN>'
        chat_id: <YOUR_CHAT_ID>
        parse_mode: 'HTML'
```

Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

Validate the Alertmanager configuration syntax:

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

---

## Step 4: Create & Start the Alertmanager Systemd Service

Create the Alertmanager data directory and set ownership (replace `acts` with your Linux username, e.g., `hpcsa`):

```bash
sudo mkdir -p /var/lib/alertmanager/data
sudo chown acts:acts /var/lib/alertmanager/data
```

Create the systemd unit file:

```bash
sudo nano /etc/systemd/system/alertmanager.service
```

Add the following content (keep `User=` matching the owner set above):

```ini
[Unit]
Description=Alertmanager
Wants=network-online.target
After=network-online.target

[Service]
User=acts
ExecStart=/usr/local/bin/alertmanager --config.file=/etc/alertmanager/alertmanager.yml --storage.path=/var/lib/alertmanager/data
Restart=always

[Install]
WantedBy=multi-user.target
```

Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

Reload systemd, start, enable, and verify the service:

```bash
sudo systemctl daemon-reload
sudo systemctl start alertmanager
sudo systemctl enable alertmanager
sudo systemctl status alertmanager --no-pager
```

---

## Step 5: Configure Firewall (UFW)

Allow Alertmanager (`9093/tcp`) and, if you also plan to use SMTP email alerts, port `587/tcp`:

```bash
sudo ufw allow 9093/tcp
sudo ufw allow 587/tcp
sudo ufw reload
sudo ufw status
```

> **Note (`param.com` Cluster Hardening):** On `head.param.com`, restrict Alertmanager to the internal cluster subnet instead of opening it broadly: `sudo ufw allow from 192.168.100.0/24 to any port 9093 proto tcp`. Telegram delivery uses outbound HTTPS (`443/tcp`), so port `587/tcp` is only needed if adding SMTP email receivers.

---

## Step 6: Connect Prometheus to Alertmanager & Add Alert Rules

Open `/etc/prometheus/prometheus.yml`:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add or update the configuration:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - 'localhost:9093'  # Port where Alertmanager is running

rule_files:
  - "/etc/prometheus/alert.rules.yml"  # Path to your alerting rules file
```

> **Note (`head.param.com` Path Mapping):** If Prometheus was installed from tarball under `/opt/prometheus/` (as in the cluster monitoring guide), edit `/opt/prometheus/prometheus.yml`, point `rule_files` to `/opt/prometheus/alert.rules.yml`, and keep your existing `192.168.100.20:9100` target instead of replacing it with `localhost:9100`.

Create `/etc/prometheus/alert.rules.yml` with a basic `NodeDown` alert rule:

```bash
sudo nano /etc/prometheus/alert.rules.yml
```

Add the following content:

```yaml
groups:
  - name: node_down
    rules:
      - alert: NodeDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 5 minutes."
```

Restart Prometheus to apply the changes:

```bash
sudo systemctl restart prometheus
sudo systemctl status prometheus --no-pager
```

---

## Step 7: Test Alert Delivery

Trigger a test alert directly in Alertmanager using `amtool`:

```bash
amtool --alertmanager.url=http://localhost:9093 alert add alertname="TelegramTest" severity="critical"
```

Confirm that the `TelegramTest` alert arrives in your Telegram chat within ~10–20 seconds.

---

## Service Web Interfaces

| Service | Default URL |
| :--- | :--- |
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3000` |
| Alertmanager | `http://localhost:9093` |
