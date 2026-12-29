<div align="center">
  <h1>📊 SRE Monitoring & Observability Stack</h1>
  <p><b>Prometheus, Grafana, Node Exporter & Alertmanager with SLI/SLO/SLA Framework</b></p>
  <p>
    <img src="https://img.shields.io/badge/Prometheus-Metrics-0d1117?style=for-the-badge&logo=prometheus&logoColor=38bdf8" alt="Prometheus" />
    <img src="https://img.shields.io/badge/Grafana-Dashboards-0d1117?style=for-the-badge&logo=grafana&logoColor=a855f7" alt="Grafana" />
    <img src="https://img.shields.io/badge/SRE-SLI_%7C_SLO_%7C_SLA-0d1117?style=for-the-badge&logo=opentelemetry&logoColor=38bdf8" alt="SRE" />
    <img src="https://img.shields.io/badge/Docker_Compose-Stack-0d1117?style=for-the-badge&logo=docker&logoColor=a855f7" alt="Docker Compose" />
  </p>
</div>

---

## 🎯 Objective

This repository provides a reproducible **SRE observability stack** using Docker Compose, combining metrics collection (**Prometheus** + **Node Exporter**), automated alerting (**Alertmanager**), visualization (**Grafana** with auto-provisioned datasource), and **SLI/SLO/SLA** engineering documentation.

---

## 🏗️ Observability Architecture

```mermaid
flowchart LR
    Host["Linux Host / Containers"] -->|"Metrics :9100"| NE["Node Exporter"]
    NE -->|"Scrape (15s)"| Prom["Prometheus :9090"]
    Prom -->|"Evaluates alert_rules.yml"| AM["Alertmanager :9093"]
    AM -->|"Grouped Alerts"| Webhook["Webhook / On-Call"]
    Prom -->|"PromQL Queries"| Graf["Grafana :3000"]
```

---

## 📁 Directory Structure

```text
sre-monitoring-observability/
├── README.md
├── .gitignore
├── docker-compose.yml
├── alertmanager/
│   └── alertmanager.yml                 # Alert routing & placeholder webhook
├── docs/
│   └── sli-slo-sla.md                   # SLI, SLO, SLA & Error Budget PromQL guide
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasource.yml           # Auto-configured Prometheus datasource
└── prometheus/
    ├── prometheus.yml                   # Scrape targets & rule evaluation
    └── alert_rules.yml                  # InstanceDown, CPU, Memory & Disk alerts
```

---

## 🚀 Quick Start

1. Start the observability stack:
   ```bash
   docker compose up -d
   ```
2. Access the services locally:
   - **Prometheus:** `http://localhost:9090`
   - **Grafana:** `http://localhost:3000` (default local user `admin`, override via `.env`)
   - **Alertmanager:** `http://localhost:9093`
   - **Node Exporter:** `http://localhost:9100/metrics`
3. Stop the stack:
   ```bash
   docker compose down
   ```

---

## 🔐 Security Best Practices

- **Environment-Driven Credentials:** Grafana admin credentials use environment variables (`GF_ADMIN_USER`, `GF_ADMIN_PASSWORD`) rather than hardcoded production passwords.
- **Read-Only Config Mounts:** All configuration files are mounted `:ro` inside containers.
- **No Sensitive Webhooks:** `alertmanager.yml` uses a local placeholder URL; real webhook URLs should be injected securely at runtime.

---

## 🔮 Future Improvements

- Add Loki + Promtail for centralized log aggregation alongside Prometheus metrics.
- Add pre-built Grafana JSON dashboards under `grafana/provisioning/dashboards/`.
- Add Blackbox Exporter for synthetic HTTP/TLS/DNS probing.
