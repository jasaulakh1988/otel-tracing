# Example Applications

This directory contains sample applications demonstrating OpenTelemetry instrumentation.

## Applications

### 1. Python Flask Application

**File**: `python-trace-app.yaml`

**Features:**
- Flask web framework
- OpenTelemetry auto-instrumentation
- Manual span creation
- HTTP endpoints with varying latency

**Endpoints:**
- `GET /` - Simple hello endpoint (100-500ms latency)
- `GET /api/data` - Data endpoint (200-800ms latency)
- `GET /health` - Health check

**Deploy:**
```bash
kubectl apply -f python-trace-app.yaml
```

**Test:**
```bash
kubectl port-forward -n tracing svc/python-trace-app 5000:5000
curl http://localhost:5000/
curl http://localhost:5000/api/data
```

### 2. Go HTTP Application

**File**: `go-trace-app.yaml`

**Features:**
- Native Go HTTP server
- OpenTelemetry manual instrumentation
- Context propagation
- Span attributes

**Endpoints:**
- `GET /` - Simple hello endpoint (100-500ms latency)
- `GET /api/data` - Data endpoint (200-800ms latency)
- `GET /health` - Health check

**Deploy:**
```bash
kubectl apply -f go-trace-app.yaml
```

**Test:**
```bash
kubectl port-forward -n tracing svc/go-trace-app 8080:8080
curl http://localhost:8080/
curl http://localhost:8080/api/data
```

### 3. Traffic Generator

**File**: `traffic-generator.yaml`

**Features:**
- CronJob running every minute
- Generates requests to both apps
- 10 requests per application per run
- Useful for continuous trace generation

**Deploy:**
```bash
kubectl apply -f traffic-generator.yaml
```

**Manual trigger:**
```bash
kubectl create job --from=cronjob/traffic-generator manual-test -n tracing
```

**View logs:**
```bash
kubectl logs -n tracing -l app=traffic-generator --tail=50
```

## Quick Start

Deploy all examples:
```bash
# Deploy applications
kubectl apply -f python-trace-app.yaml
kubectl apply -f go-trace-app.yaml
kubectl apply -f traffic-generator.yaml

# Verify deployment
kubectl get pods -n tracing -l example=true

# Manually trigger traffic
kubectl create job --from=cronjob/traffic-generator test-1 -n tracing

# Watch traffic generator logs
kubectl logs -n tracing -l app=traffic-generator -f
```

## Viewing Traces

1. Wait 1-2 minutes for traces to propagate
2. Open OpenSearch Dashboards
3. Go to **Observability → Trace Analytics**
4. You should see:
   - Services: `python-app` and `go-app`
   - Traces with operations: `hello-span`, `fetch-data`, `handle-request`, `process-data`

## Customization

### Change Service Names

**Python:**
```yaml
resource = Resource(attributes={
    "service.name": "my-custom-python-service"
})
```

**Go:**
```go
semconv.ServiceName("my-custom-go-service"),
```

### Adjust Latency

**Python:**
```python
time.sleep(random.uniform(0.5, 2.0))  # 500ms-2s
```

**Go:**
```go
time.Sleep(time.Duration(rand.Intn(1500)+500) * time.Millisecond)  // 500ms-2s
```

### Change Collector Endpoint

Both apps send to `otel-collector.tracing.svc.cluster.local:4318`.

To change:

**Python:**
```python
OTLPSpanExporter(endpoint="http://custom-endpoint:4318/v1/traces")
```

**Go:**
```go
otlptracehttp.WithEndpoint("custom-endpoint:4318"),
```

## Cleanup

Remove all examples:
```bash
kubectl delete -f traffic-generator.yaml
kubectl delete -f go-trace-app.yaml
kubectl delete -f python-trace-app.yaml
```

## Integration with Your Apps

These examples show patterns you can use in your applications:

1. **Auto-instrumentation** (Python): Minimal code, automatic span creation
2. **Manual instrumentation** (Go): Full control over spans and attributes
3. **Resource attributes**: Service name, version, environment
4. **Context propagation**: Spans correctly parent across service boundaries

Adapt these patterns to your application's language and framework.
