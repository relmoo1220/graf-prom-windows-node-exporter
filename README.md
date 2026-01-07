# LGTM With System Metrics Using Windows/Node Exporter

This project demonstrates how to run the LGTM stack (Loki, Grafana, Tempo, and Prometheus) using Docker containers. It provides a practical example of setting up a full observability stack for metrics, logs, and traces.

In addition, the project showcases how to configure Windows Exporter / Node Exporter and enable Prometheus scraping, allowing system metrics to be visualized directly in Grafana dashboards. This setup is useful for learning, experimentation, and as a reference for building monitoring solutions in real-world environments.

## Installing of Windows/Node exporter for system level metrics

You need to first install the appropriate `windows/node exporter`, so that system level metrics can be collected.

- Windows - `https://github.com/prometheus-community/windows_exporter/releases`, choose the .msi installer option (normally it would be the amd64).
- Linux - `https://github.com/prometheus/node_exporter/releases`, choose the node_exporter-1.10.2.linux-amd64.tar.gz for ubuntu.

### Windows

Run the .msi installer and when prompted with the collectors to use you can type in `[defaults]`. The rest of the configuration should not be changed.

Lastly, you can check if the service is running:

```
Get-Service windows_exporter
```

or

```
http://localhost:9182/metrics
```

### Linux (Ubuntu)

Check the node's architecture and download the relevant tarball from the releases link above:

```
uname -m
```

The common values:

- x86_64 - `linux-amd64`
- aarch64 - `linux-arm64`

Extract the tarball:

```
tar xvf node_exporter-1.10.2.linux-amd64.tar.gz
```

Change directory into the file:

```
cd node_exporter-1.10.2.linux-amd64
```

Move the binary to a system path:

```
sudo mv node_exporter /usr/local/bin/
```

Verify the installatiom:

```
node_exporter --version
```

Create the systemd service file:

```
sudo nano /etc/systemd/system/node_exporter.service
```

Add the following in to the systemd service file:

```
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=nobody
Group=nogroup
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Enable and start the systemd service:

```
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

Verify the systemd service is running:

```
sudo systemctl status node_exporter
```

or

```
http://localhost:9100/metrics
```

### prometheus.yml

You would need to change the target for getting the system metrics. `9182` if you are using `windows_exporter` and `9100` if you are using `node_exporter`.

> [!NOTE]
> If it does not work, you can try to use the machine's ip address.

## otel-collector-config.yaml

Use the service name if they are all in the same network.

```yaml
exporters:
  debug:
    verbosity: detailed
  otlphttp/loki:
    endpoint: "http://loki:3100/otlp"
    tls:
      insecure: true
  prometheusremotewrite:
    endpoint: "http://prometheus:9090/api/v1/write"
  prometheus:
    endpoint: "0.0.0.0:8889"
    enable_open_metrics: true
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true
```

> Do take note if the above does not work, maybe you need to use our ip address instead.

## Running the script to start the containers for the Grafana Stack and Otel

Make sure you are in the `grafana-stack` directory.

```
docker compose up -d
```

> [!NOTE]
> If you are running the grafana-stack in ubuntu, you would need to go to `docker-compose.yml` and uncomment the block for `extra_hosts` at the `prometheus` service.

### For Linux(Ubuntu) running the docker containers

If you face some errors with running the containers in ubuntu, it is probably to do with file permissions.

**Set the permissions for the yaml files**

```
sudo chmod 644 prometheus.yml
sudo chmod 644 loki-config.yaml
sudo chmod 644 tempo-config.yaml
sudo chmod 644 otel-collector-config.yaml
```

**Set the permissions for the data directories**

```
sudo chmod -R 777 grafana-data loki-data tempo-data
```

## Adding data sources in Grafana UI

- Loki - `http://loki:3100`
- Tempo - `http://tempo:3200`
- Prometheus - `http://prometheus:9090`

## Adding some basic dashboards in Grafana UI

### Adding dashboard for windows_exporter

1. Go to `Dashboards` in the sidebar.
2. Click `New` on the top right.
3. Click `New dashboard`.
4. Click `Import dashboard`.
5. Under the `Find and import dashboards...` enter the id `16523`.
6. Click `Load`.

This will load up a preset specifically for `windows_exporter`. You can check here for the latest updates `https://grafana.com/grafana/dashboards/16523-windows-server-status-dashboard-prometheus/`.

### Adding dashboard for node_exporter

1. Go to `Dashboards` in the sidebar.
2. Click `New` on the top right.
3. Click `New dashboard`.
4. Click `Import dashboard`.
5. Under the `Find and import dashboards...` enter the id `1860`.
6. Click `Load`.

This will load up a preset specifically for `node_exporter`. You can check here for the latest updates `https://grafana.com/grafana/dashboards/1860-node-exporter-full/`.

## otel-collector metrics dashboard

In the Grafana UI, at the sidebar

1. Click on `Drilldown`.
2. Click on `Metrics`.
3. Click on `Let's start!`.
4. In the `Filter by label values`, type `job=otel-collector`.

This would show you all the `otel-collector` metrics visualized through charts.

> [!NOTE]
> You can actually write a grafana config file to provision all the data sources and also the dashboards. This is so that you do not need to set up manually in the grafana ui.

# Additional Information

You can filter by fields since each log entry is tagged with its own metadata (such as `class` and `method`).

You intentionally do not promote these attributes to `resource.attributes` because they can vary per log entry / per log level, and promoting them would incorrectly apply them to all logs from the same resource.

```yaml
- set(log.attributes["class"], log.attributes["class"]) # Do not promote to resource.attributes
- set(log.attributes["method"], log.attributes["method"]) # Do not promote to resource.attributes
```

Therefore, when querying logs you can filter by the `fields` section, instead of the labels section.
