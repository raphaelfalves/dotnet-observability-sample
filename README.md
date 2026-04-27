# .NET Observability Sample (OpenTelemetry + Prometheus + Grafana + Jaeger)

This repository is a containerized version of Microsoft’s .NET Observability sample, based on the official guide: https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-prgrja-example. The main deviation is that the entire observability stack (Prometheus, Grafana, Jaeger) is fully containerized via Docker Compose, removing the need to install any observability tooling locally.

It demonstrates end-to-end observability in a .NET 8 minimal API using OpenTelemetry for metrics, traces, and logging correlation. It includes custom metrics, Activity-based tracing, HTTP instrumentation, and export pipelines wired directly into a local observability stack.

---

<img width="1731" height="753" alt="image" src="https://github.com/user-attachments/assets/c6c14e04-1254-4131-b559-ca8bd2dbaa39" />


## Architecture

Services via docker-compose:

- dotnet-observability-sample → ASP.NET Core 8 API with OpenTelemetry instrumentation  
- Prometheus → Metrics scraping and storage  
- Grafana → Visualization layer (pre-provisioned datasource)  
- Jaeger → Distributed tracing backend  

Flow:

API → OpenTelemetry SDK → Prometheus (metrics) / Jaeger (traces) → Grafana (dashboards)

---

## Running the project

### Requirements
- Docker
- Docker Compose

### Start everything

    docker-compose up --build

---

## Access services

- API: http://localhost:8080  
- Prometheus: http://localhost:9090  
- Grafana: http://localhost:3000  
- Jaeger UI: http://localhost:16686  

---

## API Endpoints

### GET /

Returns a simple greeting and increments a custom metric:

- greetings.count
- Emits a traced GreeterActivity
- Logs structured information

### GET /NestedGreeting?nestlevel=N

Recursive call chain that demonstrates:

- Distributed tracing across HTTP calls  
- Propagation of Activity context via headers  
- Nesting depth control (max 5 levels)  

---

## Observability Features

### Metrics (Prometheus)

- ASP.NET Core built-in metrics  
- Kestrel + HTTP metrics  
- Custom counter: greetings.count  
- Exported via OpenTelemetry Prometheus exporter  

### Tracing (Jaeger / OTLP)

- ASP.NET Core instrumentation  
- HttpClient instrumentation  
- Custom ActivitySource  
- OTLP exporter enabled via OTLP_ENDPOINT_URL  

### Logging

- Structured logging via ILogger  
- Correlated with traces via Activity context  

---

## Key Design Choice

Instead of installing Prometheus/Grafana/Jaeger locally, everything is fully containerized:

- reproducible environment  
- zero host dependency pollution  
- consistent CI/CD parity  
- easier onboarding for observability demos  

---

## Notes

- Prometheus scrape interval is intentionally aggressive (1s) for demo responsiveness  
- OTLP exporter defaults to Jaeger container (jaeger:4317)  
- Grafana is pre-provisioned with Prometheus datasource  
