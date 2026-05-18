## Task 1: Download the Prometheus binary release
### Pick a working directory
```
cd ~

# Check the latest version at https://prometheus.io/download/
wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/
prometheus-2.53.4.linux-amd64.tar.gz
# Unpack and inspect
tar -xvf prometheus-2.53.4.linux-amd64.tar.gz
cd prometheus-2.53.4.linux-amd64
ls
```
You should see: prometheus, promtool, prometheus.yml, consoles/,
console_libraries/, ...

## Task 2: Read the default prometheus.yml

Open prometheus.yml and skim it before changing anything:

```
# my global config
global:
  scrape_interval: 15s # how often to scrape every target
  evaluation_interval: 15s # how often to evaluate rule files
# Alertmanager configuration -- not used in this lab
alerting:
  alertmanagers:
    - static_configs:
    - targets:
      # - alertmanager:9093
# Load rules once and periodically evaluate them
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  # A scrape_config containing exactly one endpoint -- Prometheus itself.
scrape_configs:
 - job_name: 'prometheus'
   # metrics_path defaults to '/metrics'
   # scheme defaults to 'http'
   static_configs:
   - targets: ['localhost:9090']
```

## Task 3: Run Prometheus in the foreground (smoke test)
```
# Run in the foreground; Ctrl-C when done
sudo ./prometheus --config.file=prometheus.yml

# In a second terminal, allow port 9090 through the firewall:
sudo ufw allow 9090/tcp
```