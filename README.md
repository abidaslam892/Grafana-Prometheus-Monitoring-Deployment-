# 🐳 Docker Monitoring Stack: Prometheus + Grafana

**Complete Guide to Production-Ready Containerized Monitoring Infrastructure**

[![Docker](https://img.shields.io/badge/Docker-20.10+-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2.20+-2496ED.svg?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Prometheus](https://img.shields.io/badge/Prometheus-2.48-E6522C.svg?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-12.2-F46800.svg?logo=grafana&logoColor=white)](https://grafana.com/)

---

## 🎯 Overview

A **comprehensive, production-ready monitoring stack** built with Docker containers, demonstrating modern DevOps practices for metrics collection, storage, and visualization. This project showcases Docker containerization, multi-service orchestration with Docker Compose, Prometheus monitoring, and Grafana dashboards.

**Perfect for:**
- 📖 **Blog Articles** on Docker deployment and container orchestration
- 🎓 **Learning Docker** networking, volumes, and multi-container applications
- 🏗️ **DevOps Portfolios** demonstrating infrastructure-as-code
- 🔧 **Production Deployments** with monitoring best practices
- 📊 **Monitoring Infrastructure** for any application or service

---

## ✨ What You'll Learn

### 🐳 Docker Fundamentals
- ✅ **Container Lifecycle**: Build, run, stop, restart, remove containers
- ✅ **Docker Images**: Layer-based architecture, caching, optimization techniques
- ✅ **Multi-Container Apps**: Docker Compose orchestration, service dependencies
- ✅ **Networking**: Bridge networks, container DNS, port mapping, inter-container communication
- ✅ **Volume Management**: Data persistence, bind mounts, named volumes, backups
- ✅ **Resource Limits**: CPU/memory constraints, health checks, restart policies

### 📊 Prometheus Monitoring
- ✅ **Metric Types**: Counters, Gauges, Histograms, Summaries
- ✅ **Scrape Configuration**: Static targets, service discovery, relabeling
- ✅ **PromQL Queries**: Aggregation, functions, rate calculations, alerts
- ✅ **Alert Rules**: Threshold-based alerts, severity levels, routing
- ✅ **Storage**: Time-series database, retention policies, data compaction
- ✅ **Exporters**: Node Exporter, custom metrics, application instrumentation

### 📈 Grafana Visualization
- ✅ **Dashboard Creation**: Panel types (graph, stat, gauge, table), queries, thresholds
- ✅ **Datasources**: Prometheus integration, query builder, variables
- ✅ **Provisioning**: Infrastructure-as-code for dashboards and datasources
- ✅ **Alerting**: Alert rules, notification channels (Slack, Email, Webhook)
- ✅ **Templating**: Dashboard variables, dynamic queries
- ✅ **Plugins**: Community dashboards, panel plugins, datasource plugins

---

## 🏗️ Architecture

### Container Stack

```
┌──────────────────────────────────────────────────────────────────┐
│                      Docker Host System                           │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │         Docker Network: monitoring_net (Bridge)            │  │
│  │                172.20.0.0/16                                │  │
│  │                                                             │  │
│  │  ┌─────────────────┐                                       │  │
│  │  │    Grafana      │  Query Metrics                        │  │
│  │  │  172.20.0.3:3000│◄──────────────┐                       │  │
│  │  └─────────────────┘                │                       │  │
│  │         │                            │                       │  │
│  │         │ Reads from                 │                       │  │
│  │         ▼                            │                       │  │
│  │  ┌─────────────────┐         ┌──────┴──────┐               │  │
│  │  │   Prometheus    │         │ Prometheus  │               │  │
│  │  │ 172.20.0.2:9091 │         │   Storage   │               │  │
│  │  │                 │─────────► (Volume)    │               │  │
│  │  │  - Scraper      │         │ 30d retention               │  │
│  │  │  - Alert Engine │         └─────────────┘               │  │
│  │  │  - TSDB         │                                        │  │
│  │  └────────┬────────┘                                        │  │
│  │           │                                                  │  │
│  │           │ Scrapes Every 15s                                │  │
│  │           ▼                                                  │  │
│  │  ┌─────────────────┐  ┌─────────────────┐                  │  │
│  │  │ Node Exporter   │  │  Application    │                  │  │
│  │  │ (Host Process)  │  │  Metrics        │                  │  │
│  │  │   Port: 9100    │  │  Port: 8000     │                  │  │
│  │  │ /metrics        │  │  /metrics       │                  │  │
│  │  └─────────────────┘  └─────────────────┘                  │  │
│  │         ▲                      ▲                             │  │
│  │         │                      │                             │  │
│  │         └──────────────────────┘                             │  │
│  │        host.docker.internal                                  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              Docker Volumes (Persistence)                  │  │
│  │  • prometheus_data → Time-series metrics (up to 30 days)   │  │
│  │  • grafana_data    → Dashboards, users, settings           │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Data Flow

```
1. Exporters expose metrics → http://host:9100/metrics
2. Prometheus scrapes metrics every 15s
3. Metrics stored in time-series database (TSDB)
4. Grafana queries Prometheus via PromQL
5. Dashboards display real-time visualizations
6. Alerts trigger when thresholds breached
```

---

## 🚀 Quick Start

### Prerequisites

```bash
# Required software
- Docker Engine: 20.10+
- Docker Compose: 2.20+
- RAM: 2GB minimum, 4GB recommended
- Disk: 10GB free space

# Verify installation
docker --version
docker-compose --version
```

### Step 1: Start Monitoring Stack

```bash
# Navigate to Nagios directory (where docker-compose.yml is located)
cd /home/abid_dev/Nagios/nagios

# Start Prometheus and Grafana containers
docker-compose up -d prometheus grafana

# Verify services are running
docker-compose ps
```

### Step 2: Start Metrics Exporter

```bash
# Navigate to project directory
cd /home/abid_dev/project/aiops-charging-anomaly

# Start the metrics exporter
./start_exporter.sh
```

### Step 3: Access Services

| Service | URL | Credentials | Purpose |
|---------|-----|-------------|---------|
| **Prometheus** | http://localhost:9091 | - | Metrics database & alerting |
| **Grafana** | http://localhost:3000 | admin / admin | Dashboards & visualization |
| **Node Exporter** | http://localhost:9100/metrics | - | System metrics |
| **Metrics Exporter** | http://localhost:8000/metrics | - | Application metrics |

---

## 📖 Docker Commands Reference

### Container Management

```bash
# Start services
docker-compose up -d

# Start specific service
docker-compose up -d prometheus

# View logs
docker-compose logs -f
docker-compose logs -f prometheus

# Restart service
docker-compose restart grafana

# Stop services
docker-compose down

# Check status
docker-compose ps
docker ps

# Execute command in container
docker exec -it prometheus sh
```

### Volume Management

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect prometheus_data

# Backup volume
docker run --rm \
  -v prometheus_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/prometheus-backup.tar.gz /data

# Restore volume
docker run --rm \
  -v prometheus_data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/prometheus-backup.tar.gz -C /
```

### Network Commands

```bash
# List networks
docker network ls

# Inspect network
docker network inspect monitoring_net

# Test connectivity between containers
docker exec -it grafana ping prometheus
docker exec -it grafana curl http://prometheus:9090/api/v1/status/config
```

---

## 📊 Prometheus Configuration

### Current Configuration (prometheus.yml)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus self-monitoring
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter - System metrics
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['host.docker.internal:9100']
    scrape_interval: 15s

  # Application metrics exporter
  - job_name: 'application'
    static_configs:
      - targets: ['host.docker.internal:8000']
    metrics_path: '/metrics'
    scrape_interval: 5s
```

### Example PromQL Queries

```promql
# CPU usage percentage
100 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage percentage
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk usage
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)

# HTTP request rate
rate(http_requests_total[5m])

# HTTP latency (95th percentile)
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Network traffic
rate(node_network_receive_bytes_total[5m])
rate(node_network_transmit_bytes_total[5m])
```

---

## 📈 Grafana Dashboards

### Importing Community Dashboards

1. Open Grafana: http://localhost:3000
2. Login with `admin` / `admin`
3. Go to **Dashboards** → **Import**
4. Enter Dashboard ID:
   - **1860** - Node Exporter Full
   - **893** - Docker Dashboard
   - **3662** - Prometheus 2.0 Stats
5. Select **Prometheus** as datasource
6. Click **Import**

### Creating Custom Dashboard

1. Click **+** → **Create Dashboard**
2. Click **Add new panel**
3. Select **Prometheus** datasource
4. Enter PromQL query (e.g., `node_load1`)
5. Choose visualization type
6. Configure panel options
7. Click **Apply**
8. Click **Save dashboard**

---

## 🐛 Troubleshooting

### Issue: Containers Won't Start

```bash
# Check logs
docker-compose logs prometheus
docker-compose logs grafana

# Check port conflicts
sudo lsof -i :9091
sudo lsof -i :3000

# Fix permissions
chmod 777 prometheus/data grafana/data
```

### Issue: Grafana Can't Connect to Prometheus

```bash
# Test from Grafana container
docker exec -it grafana curl http://prometheus:9090/api/v1/status/config

# Verify both containers on same network
docker network inspect monitoring_net

# Datasource URL should be: http://prometheus:9090 (NOT localhost!)
```

### Issue: No Metrics Showing

```bash
# Check Prometheus targets
curl http://localhost:9091/api/v1/targets | python3 -m json.tool

# Test target accessibility
docker exec -it prometheus wget -O- http://host.docker.internal:9100/metrics

# Verify Node Exporter is running
curl http://localhost:9100/metrics
```

### Issue: Data Not Persisting

```bash
# Check volume mounts
docker inspect prometheus | grep -A 10 Mounts

# Fix Prometheus permissions (runs as UID 65534)
sudo chown -R 65534:65534 prometheus/data

# Fix Grafana permissions (runs as UID 472)
sudo chown -R 472:472 grafana/data
```

---

## 📦 Installing Node Exporter

Node Exporter exposes system metrics for Prometheus:

```bash
# Create user
sudo useradd --no-create-home --shell /bin/false node_exporter

# Download Node Exporter
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz

# Extract and install
tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

# Create systemd service
sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<'EOF'
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

# Start and enable
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter

# Verify
curl http://localhost:9100/metrics
```

---

## 📚 Documentation

### Complete Guides

- **[DOCKER_MONITORING_STACK.md](./DOCKER_MONITORING_STACK.md)** - 200+ page comprehensive guide
  - Docker fundamentals
  - Prometheus configuration deep-dive
  - Grafana dashboard creation
  - Production deployment patterns
  - Complete command reference

- **[GRAFANA_TEST_GUIDE.md](./GRAFANA_TEST_GUIDE.md)** - Testing and validation
  - Dashboard testing procedures
  - Metric validation
  - Alert testing

- **[CLEANUP_SUMMARY.md](./CLEANUP_SUMMARY.md)** - Project transformation details
  - Files removed and kept
  - Before/after comparison

---

## 🎓 Learning Path

### Week 1-2: Docker Basics
1. ✅ Understand containers vs images
2. ✅ Learn `docker run` command
3. ✅ Understand port mapping (`-p` flag)
4. ✅ Learn volume mounting (`-v` flag)
5. ✅ Deploy this stack with `docker-compose up`
6. ✅ Explore Prometheus UI and Grafana

### Week 3-4: Monitoring Fundamentals
1. ✅ Customize Prometheus scrape configs
2. ✅ Write PromQL queries
3. ✅ Create custom Grafana dashboards
4. ✅ Set up alert rules
5. ✅ Implement backup strategies
6. ✅ Add more exporters

### Month 2-3: Advanced Topics
1. ✅ Prometheus Federation
2. ✅ High-availability setup
3. ✅ Long-term storage (Thanos/Cortex)
4. ✅ Kubernetes deployment
5. ✅ Custom exporter development
6. ✅ Distributed tracing

---

## 📁 Project Structure

```
monitoring-stack/
├── README.md                     # This file
├── DOCKER_MONITORING_STACK.md    # Complete deployment guide
├── GRAFANA_TEST_GUIDE.md         # Testing guide
├── CLEANUP_SUMMARY.md            # Transformation details
├── LICENSE                       # MIT License
├── requirements.txt              # Python dependencies (minimal)
├── start_exporter.sh             # Start metrics exporter
├── verify_cleanup.sh             # Verification script
└── src/
    ├── __init__.py               # Python package marker
    └── metrics_exporter.py       # Simple Prometheus exporter
```

---

## 🔐 Security Best Practices

### Change Default Passwords

```yaml
# In docker-compose.yml
environment:
  - GF_SECURITY_ADMIN_PASSWORD=your_strong_password
```

### Use Docker Secrets

```yaml
secrets:
  grafana_password:
    file: ./secrets/grafana_password.txt

services:
  grafana:
    secrets:
      - grafana_password
```

### Limit Container Resources

```yaml
services:
  prometheus:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
```

### Use Read-Only Volumes

```yaml
volumes:
  - ./config/prometheus.yml:/etc/prometheus/prometheus.yml:ro
```

---

## 🎯 Use Cases

### Perfect For Blog Articles

- "Building a Production Monitoring Stack with Docker"
- "Prometheus + Grafana: Complete Deployment Guide"
- "Docker Compose Best Practices for Monitoring"
- "Container Networking Deep Dive"
- "Prometheus Exporter Development Tutorial"

### Learning Objectives

- Docker containerization fundamentals
- Multi-container orchestration
- Prometheus metrics collection patterns
- Grafana dashboard creation
- DevOps monitoring infrastructure

### Portfolio Projects

- Demonstrate infrastructure-as-code skills
- Show container orchestration knowledge
- Display monitoring and observability expertise
- Prove production deployment capabilities

---

## 🤝 Contributing

Contributions welcome! Areas of interest:

- Additional exporter integrations
- Custom dashboard examples
- Alert rule templates
- Deployment automation scripts
- Documentation improvements

---

## 📝 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file.

---

## 🙏 Acknowledgments

- **Prometheus Team** - Amazing monitoring system
- **Grafana Labs** - Beautiful visualization platform
- **Docker** - Containerization made easy
- **Community** - For countless dashboards and exporters

---

## 📞 Support

- **Documentation**: See complete guides in docs/
- **Issues**: Report problems or ask questions
- **Discussions**: Share ideas and improvements

---

## Quick Reference

### Essential Commands

```bash
# Start stack
docker-compose up -d

# View logs
docker-compose logs -f

# Restart service
docker-compose restart prometheus

# Stop stack
docker-compose down

# Check status
docker-compose ps
```

### URLs

- **Prometheus**: http://localhost:9091
- **Grafana**: http://localhost:3000 (admin/admin)
- **Node Exporter**: http://localhost:9100/metrics
- **Metrics Exporter**: http://localhost:8000/metrics

---

**🐳 Built to demonstrate Docker, Prometheus, and Grafana deployment best practices**

*Perfect for DevOps portfolios, technical blogs, and learning containerized monitoring!*

---

## 🔧 Advanced Docker Operations

### Container Debugging

```bash
# View container logs with timestamps
docker-compose logs -f --timestamps prometheus

# Stream logs from specific time
docker-compose logs --since 30m grafana

# View last 100 lines
docker-compose logs --tail=100 prometheus

# Inspect container
docker inspect prometheus | python3 -m json.tool

# Check container resource usage
docker stats

# View container processes
docker top prometheus

# Execute interactive shell
docker exec -it prometheus /bin/sh
docker exec -it grafana /bin/bash

# Copy files from container
docker cp prometheus:/etc/prometheus/prometheus.yml ./prometheus-backup.yml

# Copy files to container
docker cp ./new-config.yml prometheus:/etc/prometheus/prometheus.yml
```

### Health Checks

```yaml
# Add to docker-compose.yml
services:
  prometheus:
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:9090/-/healthy"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
  
  grafana:
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:3000/api/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Environment Variables

```bash
# View container environment variables
docker exec prometheus env

# Set environment variable in docker-compose.yml
environment:
  - PROMETHEUS_RETENTION_TIME=30d
  - PROMETHEUS_RETENTION_SIZE=50GB
  
  - GF_SERVER_ROOT_URL=http://grafana.example.com
  - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
  - GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-simple-json-datasource
  - GF_SMTP_ENABLED=true
  - GF_SMTP_HOST=smtp.gmail.com:587
```

### Resource Constraints

```yaml
services:
  prometheus:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '1.0'
          memory: 1G
    restart: unless-stopped
    
  grafana:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

---

## 📊 Prometheus Advanced Topics

### Metric Types Explained

#### Counter - Always Increasing

```python
from prometheus_client import Counter

request_count = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint'])
request_count.labels(method='GET', endpoint='/api/users').inc()
request_count.labels(method='POST', endpoint='/api/orders').inc(5)

# Query rate of requests
# PromQL: rate(http_requests_total[5m])
```

#### Gauge - Can Go Up and Down

```python
from prometheus_client import Gauge

active_users = Gauge('active_users', 'Number of active users')
active_users.set(42)
active_users.inc()    # Increment by 1
active_users.dec(5)   # Decrement by 5

# Query current value
# PromQL: active_users
```

#### Histogram - Distribution of Values

```python
from prometheus_client import Histogram

response_time = Histogram('http_response_time_seconds', 'HTTP response time',
                         buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0])
response_time.observe(0.234)  # Record 234ms response

# Query 95th percentile
# PromQL: histogram_quantile(0.95, rate(http_response_time_seconds_bucket[5m]))
```

### Advanced PromQL Queries

```promql
# Top 5 CPU consuming processes
topk(5, rate(node_cpu_seconds_total[5m]))

# Memory usage trend (derivative)
deriv(node_memory_MemAvailable_bytes[5m])

# Disk fill rate (predict when disk will be full)
predict_linear(node_filesystem_free_bytes[1h], 24*3600)

# Aggregate by label
sum(rate(http_requests_total[5m])) by (endpoint)

# Join metrics
node_filesystem_size_bytes - node_filesystem_free_bytes

# Alert if CPU > 80% for 5 minutes
avg(rate(node_cpu_seconds_total{mode!="idle"}[5m])) > 0.8

# Anomaly detection - value deviates from avg
abs(metric - avg_over_time(metric[1h])) > 2 * stddev_over_time(metric[1h])
```

### Recording Rules

Create `/etc/prometheus/rules.yml`:

```yaml
groups:
  - name: example
    interval: 30s
    rules:
      # Precompute expensive queries
      - record: job:http_requests:rate5m
        expr: rate(http_requests_total[5m])
      
      - record: instance:node_cpu:avg_rate5m
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Alert Rules

Create `/etc/prometheus/alerts.yml`:

```yaml
groups:
  - name: infrastructure_alerts
    rules:
      - alert: HighCPUUsage
        expr: instance:node_cpu:avg_rate5m > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}%"
      
      - alert: DiskSpaceLow
        expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 < 10
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Disk space low on {{ $labels.instance }}"
      
      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.job }} is down"
```

---

## 🎨 Grafana Advanced Features

### Datasource Provisioning

Create `grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
    jsonData:
      timeInterval: "15s"
      queryTimeout: "60s"
      httpMethod: "POST"
```

### Grafana API Usage

```bash
# Get all dashboards
curl -u admin:admin http://localhost:3000/api/search

# Create API key
curl -X POST -H "Content-Type: application/json" \
  -u admin:admin \
  -d '{"name":"mykey", "role": "Admin"}' \
  http://localhost:3000/api/auth/keys

# Export dashboard
curl -u admin:admin \
  http://localhost:3000/api/dashboards/uid/DASHBOARD_UID \
  > dashboard-backup.json
```

### Alert Notification Channels

#### Slack

```yaml
apiVersion: 1

notifiers:
  - name: slack
    type: slack
    uid: slack1
    settings:
      url: https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK
      recipient: '#alerts'
      username: Grafana
```

---

## 🐍 Custom Python Exporter Development

### Complete Exporter Example

```python
#!/usr/bin/env python3
"""
Custom Prometheus Exporter
Exposes application and system metrics
"""

from prometheus_client import start_http_server, Counter, Gauge, Histogram, Info
import psutil
import time
import random

# Metric definitions
REQUEST_COUNT = Counter(
    'app_requests_total',
    'Total application requests',
    ['method', 'endpoint', 'status']
)

ACTIVE_CONNECTIONS = Gauge(
    'app_active_connections',
    'Number of active connections'
)

REQUEST_DURATION = Histogram(
    'app_request_duration_seconds',
    'Request duration in seconds',
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0]
)

# System metrics
CPU_USAGE = Gauge('system_cpu_percent', 'CPU usage percentage')
MEMORY_USAGE = Gauge('system_memory_percent', 'Memory usage percentage')
DISK_USAGE = Gauge('system_disk_percent', 'Disk usage percentage', ['mountpoint'])

def collect_system_metrics():
    """Collect system metrics using psutil"""
    CPU_USAGE.set(psutil.cpu_percent(interval=1))
    
    mem = psutil.virtual_memory()
    MEMORY_USAGE.set(mem.percent)
    
    for partition in psutil.disk_partitions():
        try:
            usage = psutil.disk_usage(partition.mountpoint)
            DISK_USAGE.labels(mountpoint=partition.mountpoint).set(usage.percent)
        except PermissionError:
            pass

def simulate_application_metrics():
    """Simulate application activity"""
    methods = ['GET', 'POST', 'PUT', 'DELETE']
    endpoints = ['/api/users', '/api/orders', '/api/products', '/health']
    statuses = [200, 201, 400, 404, 500]
    
    method = random.choice(methods)
    endpoint = random.choice(endpoints)
    status = random.choices(statuses, weights=[80, 10, 5, 3, 2])[0]
    
    REQUEST_COUNT.labels(method=method, endpoint=endpoint, status=status).inc()
    
    duration = random.uniform(0.05, 2.0)
    REQUEST_DURATION.observe(duration)
    
    ACTIVE_CONNECTIONS.set(random.randint(10, 100))

def main():
    """Main exporter loop"""
    PORT = 8000
    start_http_server(PORT)
    print(f"✅ Metrics server started on port {PORT}")
    
    while True:
        try:
            collect_system_metrics()
            simulate_application_metrics()
            time.sleep(5)
        except KeyboardInterrupt:
            print("\n👋 Shutting down exporter")
            break

if __name__ == '__main__':
    main()
```

### Exporter as Docker Container

Create `Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ ./src/

# Expose metrics port
EXPOSE 8000

# Run exporter
CMD ["python3", "src/metrics_exporter.py"]
```

---

## 🔥 Production Deployment Checklist

### Before Production

- [ ] **Change default passwords** (Grafana admin)
- [ ] **Enable HTTPS** (TLS certificates)
- [ ] **Configure firewall** (restrict ports)
- [ ] **Set resource limits** (CPU/memory)
- [ ] **Configure log rotation** (prevent disk fill)
- [ ] **Setup backup automation** (daily/weekly)
- [ ] **Enable authentication** (OAuth, LDAP)
- [ ] **Configure alerting** (Slack, email, PagerDuty)
- [ ] **Test disaster recovery** (restore from backup)
- [ ] **Document runbooks** (incident response)

### Security Hardening

```yaml
# docker-compose.yml security best practices

services:
  prometheus:
    # Run as non-root user
    user: "65534:65534"
    
    # Read-only root filesystem
    read_only: true
    
    # Drop all capabilities
    cap_drop:
      - ALL
    
    # No new privileges
    security_opt:
      - no-new-privileges:true
    
    # Mount configs as read-only
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
```

### High Availability Setup

```yaml
# Prometheus HA with Federation

services:
  prometheus-1:
    image: prom/prometheus:latest
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    volumes:
      - prometheus1_data:/prometheus
  
  prometheus-2:
    image: prom/prometheus:latest
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    volumes:
      - prometheus2_data:/prometheus
```

Federation config:

```yaml
scrape_configs:
  - job_name: 'federate'
    scrape_interval: 15s
    honor_labels: true
    metrics_path: '/federate'
    params:
      'match[]':
        - '{job="prometheus"}'
    static_configs:
      - targets:
        - 'prometheus-1:9090'
        - 'prometheus-2:9090'
```

---

## 📚 Additional Resources

### Official Documentation

- **Docker**: https://docs.docker.com/
- **Docker Compose**: https://docs.docker.com/compose/
- **Prometheus**: https://prometheus.io/docs/
- **Grafana**: https://grafana.com/docs/
- **Node Exporter**: https://github.com/prometheus/node_exporter

### Community Dashboards

- **Grafana Dashboards**: https://grafana.com/grafana/dashboards/
  - Node Exporter Full: 1860
  - Docker Monitoring: 893
  - Prometheus Stats: 3662

### Learning Resources

- **PromQL Tutorial**: https://prometheus.io/docs/prometheus/latest/querying/basics/
- **Docker Deep Dive Book**: by Nigel Poulton
- **Grafana Fundamentals**: https://grafana.com/tutorials/

---

## 🎯 Next Steps

### Beginner

1. ✅ **Deploy this stack** - Get hands-on experience
2. ✅ **Explore Grafana** - Import community dashboards
3. ✅ **Learn PromQL** - Write basic queries
4. ✅ **Monitor your laptop** - Install Node Exporter
5. ✅ **Create custom dashboard** - Add your own panels

### Intermediate

1. ✅ **Add more exporters** - MySQL, Nginx, Redis
2. ✅ **Configure alerts** - Set up alert rules
3. ✅ **Implement backup** - Automate volume backups
4. ✅ **Write custom exporter** - Instrument your app
5. ✅ **Setup remote storage** - Long-term metrics retention

### Advanced

1. ✅ **High availability** - Prometheus federation
2. ✅ **Kubernetes deployment** - Helm charts, Operators
3. ✅ **Thanos integration** - Distributed Prometheus
4. ✅ **Service mesh monitoring** - Istio, Linkerd metrics
5. ✅ **Custom alerting** - Webhook receivers, ChatOps

---

**🚀 Complete Docker monitoring stack ready for production deployment!**

# Grafana-Prometheus-Monitoring-Deployment-
