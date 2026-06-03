# Prometheus & Grafana Setup — backup-d
**Group-d | ID734001 Operations Engineering 2**
 
This is a walkthrough of how Prometheus, Node Exporter, and Grafana were set up on `backup-d` for metric-based monitoring
 
> **Server details**
> | Hostname | Public IP | Local IP |
> |---|---|---|
> | mgmt-d | 20.193.48.87 | 10.2.0.6 |
> | app-d | 20.5.72.141 | 10.2.0.7 |
> | db-d | 52.187.225.51 | 10.2.0.5 |
> | **backup-d** | **20.58.177.131** | **10.2.0.4** |
 
> All of this is installed on **backup-d only**
 
---
 
## Step 1 — Download and Install Prometheus
 
SSH into `backup-d` (`20.58.177.131`) and run:
 
```bash
cd ~
wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/prometheus-2.53.4.linux-amd64.tar.gz
tar -xvf prometheus-2.53.4.linux-amd64.tar.gz
cd prometheus-2.53.4.linux-amd64
 
sudo mkdir -p /usr/local/bin/prometheus
sudo cp -r . /usr/local/bin/prometheus/
 
sudo useradd --no-create-home --shell /usr/sbin/nologin prometheus
 
sudo mkdir -p /var/lib/prometheus/data
sudo chown -R prometheus:prometheus /var/lib/prometheus
sudo chown -R prometheus:prometheus /usr/local/bin/prometheus
```
 
Create the systemd unit file:
 
```bash
sudo nano /etc/systemd/system/prometheus.service
```
 
Paste in:
 
```ini
[Unit]
Description=Prometheus
After=network.target
 
[Service]
User=prometheus
Group=prometheus
Type=simple
Restart=on-failure
RestartSec=5s
ExecStart=/usr/local/bin/prometheus/prometheus \
  --config.file=/usr/local/bin/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/data \
  --web.console.templates=/usr/local/bin/prometheus/consoles \
  --web.console.libraries=/usr/local/bin/prometheus/console_libraries
 
[Install]
WantedBy=multi-user.target
```
 
Enable and start:
 
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo ufw allow 9090/tcp
```
 
Check it's running:
 
```bash
sudo systemctl status prometheus
```
 
You should see `Active: active (running)`. Open `http://20.58.177.131:9090` in your browser to confirm the Prometheus UI loads.
 
<img width="872" height="205" alt="image" src="https://github.com/user-attachments/assets/9b2e2ff2-aee6-4f92-afdd-56740d4c0225" />

---
 
## Step 2 — Install the Node Exporter
 
The Node Exporter is what actually exposes host metrics. Prometheus can't see CPU/memory/disk on its own — it needs this daemon running alongside it.
 
```bash
cd ~
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
tar -xvf node_exporter-1.9.1.linux-amd64.tar.gz
cd node_exporter-1.9.1.linux-amd64
 
sudo cp node_exporter /usr/local/bin/
sudo useradd --no-create-home --shell /usr/sbin/nologin node_exporter
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
sudo ufw allow 9100/tcp
```
 
Create the unit file:
 
```bash
sudo nano /etc/systemd/system/node-exporter.service
```
 
Paste in:
 
```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target
 
[Service]
User=node_exporter
Group=node_exporter
Type=simple
Restart=on-failure
RestartSec=5s
ExecStart=/usr/local/bin/node_exporter \
  --collector.systemd \
  --collector.processes
 
[Install]
WantedBy=multi-user.target
```
 
Enable and start:
 
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node-exporter
```
 
Check it's running:
 
```bash
sudo systemctl status node-exporter
```
 
You can also browse to `http://20.58.177.131:9100/metrics` to see the raw metrics the exporter is exposing.
 
---
 
## Step 3 — Add Node Exporter as a Scrape Target
 
By default, Prometheus only scrapes itself. Edit the config to add the Node Exporter as a second target:
 
```bash
sudo nano /usr/local/bin/prometheus/prometheus.yml
```
 
The `scrape_configs` section should look like this:
 
```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
 
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```
 
>! YAML is sensitive to indentation — use spaces, never tabs. Both `job_name` entries must be at the same indent level.
 
Restart Prometheus to pick up the change:
 
```bash
sudo systemctl restart prometheus
```
 
Go to `http://20.58.177.131:9090/targets` — both jobs should show `1/1 up`.
 
You can test a few queries in the Graph tab at `http://20.58.177.131:9090/graph`:
 
```promql
node_load1                                    # 1-minute load average
node_filesystem_free_bytes                    # free disk space per filesystem
node_time_seconds - node_boot_time_seconds    # uptime in seconds
```
 
---
 
## Step 4 — Create Alerting and Recording Rules
 
Rules live in separate YAML files and are loaded by Prometheus on startup. Two rule files are set up here.
 
### rule1.yml
 
```bash
sudo nano /usr/local/bin/prometheus/rule1.yml
```
 
```yaml
groups:
  - name: record-rules
    interval: 30s
    rules:
      - record: node_memory_MemFree_in_percent
        expr: 100 - (100 * node_memory_MemFree_bytes / node_memory_MemTotal_bytes)
        labels:
          team: backend
 
  - name: alert-rules
    interval: 30s
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "Instance {{ $labels.instance }} down"
          description: "{{ $labels.instance }} of {{ $labels.job }} has been down for more than 1 minute."
```
 
### rule2.yml
 
```bash
sudo nano /usr/local/bin/prometheus/rule2.yml
```
 
```yaml
groups:
  - name: example-rules
    interval: 30s
    rules:
      - record: job:http_inprogress_requests:sum
        expr: sum(http_inprogress_requests) by (job)
        labels:
          team: backend
 
      - alert: HighCPULoad
        expr: rate(node_cpu_seconds_total{mode!="idle"}[5m]) > 0.85
        for: 10m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "High CPU load on {{ $labels.instance }}"
          description: "CPU usage is above 85% for more than 10 minutes."
```
 
### Validate before reloading
 
Always run `promtool` before restarting Prometheus — a syntax error in a rule file will stop the daemon from starting:
 
```bash
cd /usr/local/bin/prometheus
sudo ./promtool check rules rule1.yml
sudo ./promtool check rules rule2.yml
# Both should print: SUCCESS: 2 rules found
```
 
### Wire the rule files into prometheus.yml
 
Edit the config again:
 
```bash
sudo nano /usr/local/bin/prometheus/prometheus.yml
```
 
Find the `rule_files` section and update it:
 
```yaml
rule_files:
  - "rule1.yml"
  - "rule2.yml"
```
 
Restart Prometheus:
 
```bash
sudo systemctl restart prometheus
```
 
Go to `http://20.58.177.131:9090/alerts` — you should see `InstanceDown` and `HighCPULoad` listed as **Inactive** (which is correct — nothing is broken yet).
 
### How alert states work
 
Alerts move through three states:
 
- **Inactive** — the condition is not met
- **Pending** — the condition is met, but hasn't held for the full `for:` duration yet
- **Firing** — the condition has held long enough; this is when an alert would be sent to Alertmanager
To see the `InstanceDown` alert fire, stop the Node Exporter temporarily:
 
```bash
sudo systemctl stop node-exporter
# Watch http://20.58.177.131:9090/alerts
# After ~30s it goes Pending, after ~1m it goes Firing
```
 
Bring it back up when done:
 
```bash
sudo systemctl start node-exporter
# Alert returns to Inactive within ~30s
```
 
---
 
## Step 5 — Install and Configure Grafana
 
Grafana provides proper dashboards on top of Prometheus.
 
```bash
sudo apt-get install -y apt-transport-https software-properties-common wget gpg
 
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
 
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" \
  | sudo tee /etc/apt/sources.list.d/grafana.list
 
sudo apt-get update
sudo apt-get install -y grafana
 
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
sudo ufw allow 3000/tcp
```
 
Check it's running:
 
```bash
sudo systemctl status grafana-server
```
 
Open `http://20.58.177.131:3000` and log in with `admin` / `admin`. Change the password when prompted.
 
### Add Prometheus as a data source
 
1. Go to **Connections → Data sources → Add data source**
2. Select **Prometheus**
3. Set the URL to `http://localhost:9090`
4. Click **Save & test** — should say *"Successfully queried the Prometheus API"*
### Import the Node Exporter Full dashboard
 
1. Go to **Dashboards → New → Import**
2. Enter `1860` and click **Load**
3. Select your Prometheus data source
4. Click **Import**
The dashboard shows CPU, memory, swap, disk, and network — all updating live from the metrics Prometheus is scraping off the Node Exporter.
 
---
 
## Verify Everything is Up
 
Run these three checks on `backup-d`:
 
```bash
systemctl is-active prometheus      # should print: active
systemctl is-active node-exporter   # should print: active
systemctl is-active grafana-server  # should print: active
```
 
Then confirm in the browser:
 
| URL | What you should see |
|---|---|
| `http://20.58.177.131:9090/targets` | Both `prometheus` and `node-exporter` showing `1/1 up` |
| `http://20.58.177.131:9090/alerts` | `InstanceDown` and `HighCPULoad` listed as Inactive |
| `http://20.58.177.131:3000` | Grafana dashboard ID 1860 rendering live data |
 