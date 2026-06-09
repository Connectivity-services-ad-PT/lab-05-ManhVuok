# Lab 05 – Evidence (health & readiness)

Generated: 2026-06-09T01:42:36Z

## docker compose ps
```
NAME                STATUS                        PORTS
fit4110-ai-lab05    Up About a minute (healthy)   0.0.0.0:9000->9000/tcp, :::9000->9000/tcp
fit4110-api-lab05   Up 18 seconds (healthy)       0.0.0.0:8000->8000/tcp, :::8000->8000/tcp
fit4110-db-lab05    Up About a minute (healthy)   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp
```

## API /health
```json
{"status":"ok","service":"iot-ingestion","version":"0.5.0"}
```

## AI /health
```json
{"status":"ok","service":"ai-service","version":"0.5.0"}
```

## AI /predict
```json
{"objects":["person","bicycle"],"confidence":[0.98,0.85]}
```

## DB pg_isready
```
/var/run/postgresql:5432 - accepting connections
```

## AI reachable from API via team-internal (hostname ai-service)
```json
{"status":"ok","service":"ai-service","version":"0.5.0"}
```
