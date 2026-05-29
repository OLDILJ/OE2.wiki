## Task 1: Download the Prometheus binary release
### Pick a working directory
```
cd ~

# Download Prometheus v2.53.4
wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/prometheus-2.53.4.linux-amd64.tar.gz

# Unpack the tarball
tar -xvf prometheus-2.53.4.linux-amd64.tar.gz

# Enter the directory
cd prometheus-2.53.4.linux-amd64

# Check contents
ls
```
You should see: prometheus, promtool, prometheus.yml, consoles/,
console_libraries/, ...

## Task 2: Read the default prometheus.yml

Open prometheus.yml and skim it before changing anything:
```
nano prometheus.yml
```
add this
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
# After Prometheus starts, open this in your browser:
# http://<your-server-ip>:9090

# Example:
# http://app-d:9090
# or
# http://app-d.op-bit.nz:9090