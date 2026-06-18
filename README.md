# Thanos HA Prometheus Lab

This compose stack runs two Prometheus replicas scraping the same node exporter
target at `192.168.101.1:9100`. Thanos Query combines both replicas and
deduplicates series by the `replica` label.

## Run

```powershell
docker compose up -d
```

Open the UIs:

- Prometheus 1: http://localhost:9091
- Prometheus 2: http://localhost:9092
- Thanos Query: http://localhost:10900
- Grafana: http://localhost:3000

Grafana login:

- user: `admin`
- password: `admin`

Dashboard location:

- folder: `Thanos Lab`
- dashboard: `Node Exporter via Thanos HA`

## Test HA Continuity

Wait 2-3 minutes for both Prometheus replicas to collect data, then open Grafana
or Thanos Query and stop replica 1:

```powershell
docker compose stop prometheus-1 thanos-sidecar-1
```

This query should continue returning data from `prometheus-2`:

```promql
up{job="node_exporter", instance="192.168.101.1:9100"}
```

Grafana already sends `partial_response=true`. If testing directly from the
Thanos UI/API immediately after stopping a sidecar, enable partial response or
add `partial_response=true` to the query URL.

Start replica 1 again:

```powershell
docker compose start prometheus-1 thanos-sidecar-1
```

Stop replica 2:

```powershell
docker compose stop prometheus-2 thanos-sidecar-2
```

Start replica 2 again:

```powershell
docker compose start prometheus-2 thanos-sidecar-2
```

## Notes

- Thanos Query uses `--query.replica-label=replica`, so series that differ only
  by `replica` are treated as the same HA series.
- Thanos Query uses partial responses and a `2s` store response timeout. Grafana
  also sends `partial_response=true`, so one failed replica should not block the
  dashboard for long.
- Grafana has two datasources: `Thanos` for deduplicated queries and
  `Thanos Raw Replicas` with `dedup=false` for the `Replicas` status panel.
- This lab does not configure object storage. It is intended to test live HA
  queries from the Prometheus local TSDBs.
- If both Prometheus replicas are down at the same time, new data will have a
  gap because nothing is scraping node exporter.
