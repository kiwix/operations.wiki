
- create folder to store all our monitoring binaries `/usr/local/lib/kiwix-monitoring` (mandatory to isolate them from other binaries especially the ones automatically installed on WMF cloud which do have their own prometheus and node-exporter)

#### Prometheus

- [Download Prometheus](https://prometheus.io/download/#prometheus) and move promtool and prometheus binaries to `/usr/local/lib/kiwix-monitoring`
- Add username and Group `useradd -M -U kiwix-prometheus -s /usr/sbin/nologin`
- Change ownership of binaries `chown kiwix-prometheus:kiwix-prometheus /usr/local/lib/kiwix-monitoring/{promtool,prometheus}`
- Make sure its executable `chmod +x /usr/local/lib/kiwix-monitoring/{promtool,prometheus}`
- Create data folder `mkdir -p /var/lib/kiwix-prometheus/data`
- Change data folder perms `chown -R kiwix-prometheus:kiwix-prometheus /var/lib/kiwix-prometheus/data`
- Add `/etc/kiwix-prometheus.yml`

```yaml
global:
  scrape_interval: 60s

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
        labels:
          instance: demo.hotspot.kiwix.org

remote_write:
  - url: 'https://prometheus-prod-24-prod-eu-west-2.grafana.net/api/prom/push'
    basic_auth:
      username: '1172000'
      password: 'glc_xxxxxxxxxxxxxxxxxxxxxxx'
```

The password here must be obtained from [Grafana Cloud *Add new Connection*](https://kiwixorg.grafana.net/connections/add-new-connection) wizard. You should select *Hosted Prometheus Metrics*. In the *Set the configuration* section, choose *Create a new token* and one will be created (in [Cloud Access Policies](https://kiwixorg.grafana.net/a/grafana-auth-app)) and showed to you with the proper encoding (starts with `glc_`. Just copy that part.

- Add `/etc/systemd/system/kiwix-prometheus.service`

```ini
[Unit]
Description=Kiwix Prometheus Server
Documentation=https://prometheus.io/docs/introduction/overview/
After=network-online.target

[Service]
User=kiwix-prometheus
Group=kiwix-prometheus
Restart=on-failure
ExecStart=/usr/local/lib/kiwix-monitoring/prometheus \
  --config.file=/etc/kiwix-prometheus.yml \
  --storage.tsdb.path=/var/lib/kiwix-prometheus/data \
  --storage.tsdb.retention.time=30d

[Install]
WantedBy=multi-user.target
```

- Reload systemd `systemctl daemon-reload`
- Enable and Start it `systemctl enable --now kiwix-prometheus.service`
