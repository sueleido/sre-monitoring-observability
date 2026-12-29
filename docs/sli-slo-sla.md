# SRE Reliability Framework: SLI, SLO & SLA

## Definitions

- **SLI (Service Level Indicator):** A quantitative measure of service behavior (e.g., request success rate, p95 latency).
- **SLO (Service Level Objective):** The target reliability threshold for an SLI over a rolling window (e.g., 99.9% availability over 30 days).
- **SLA (Service Level Agreement):** An external contract with consequences if the SLO is breached.
- **Error Budget:** `100% - SLO` (for a 99.9% SLO over 30 days, the error budget is ~43.2 minutes of downtime).

## Example PromQL SLIs

### 1. Availability SLI (HTTP 5xx Exclusion)
```promql
sum(rate(http_requests_total{status!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

### 2. Latency SLI (Requests < 300ms)
```promql
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))
```

### 3. Host CPU Saturation
```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
