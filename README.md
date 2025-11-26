
markdown# OpenTelemetry Distributed Tracing on AWS EKS

Production-ready distributed tracing infrastructure using OpenTelemetry Collector, Gateway, Data Prepper, and AWS OpenSearch Service.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Enabled-blue)](https://opentelemetry.io/)
[![AWS](https://img.shields.io/badge/AWS-EKS-orange)](https://aws.amazon.com/eks/)

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Setup](#detailed-setup)
- [Configuration](#configuration)
- [Application Integration](#application-integration)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Production Considerations](#production-considerations)
- [Contributing](#contributing)

---

## Overview

This project provides a complete, production-ready OpenTelemetry tracing infrastructure for Kubernetes environments. It collects distributed traces from applications, processes them through a scalable pipeline, and stores them in AWS OpenSearch for analysis and visualization.

### Use Cases

- **Microservices Observability**: Track requests across distributed services
- **Performance Monitoring**: Identify slow operations and bottlenecks
- **Error Tracking**: Capture and analyze errors in distributed systems
- **Dependency Mapping**: Visualize service relationships and dependencies
- **Multi-Platform Tracing**: Collect traces from EKS pods, EC2 instances, and Lambda functions

---

## Architecture

### Data Flow
```
┌─────────────────┐
│  Applications   │
│  (K8s Pods)     │
└────────┬────────┘
         │ OTLP
         ▼
┌─────────────────┐
│ OTEL Collector  │
│  (DaemonSet)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OTEL Gateway   │◄─── EC2 Instances (via NLB)
│  (Deployment)   │◄─── Lambda Functions (via NLB)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Prepper   │
│  (Deployment)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   OpenSearch    │
│    Service      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   OpenSearch    │
│   Dashboards    │
└─────────────────┘
```

### Components

| Component | Type | Replicas | Purpose |
|-----------|------|----------|---------|
| **OTEL Collector** | DaemonSet | 1 per node | Receives traces from local applications via localhost |
| **OTEL Gateway** | Deployment | 2+ | Central aggregation, sampling, and routing |
| **Data Prepper** | Deployment | 2+ | Transforms OTLP → OpenSearch trace-analytics format |
| **OpenSearch** | Managed Service | - | Stores traces and generates service maps |

### Why This Architecture?

✅ **Scalability**: Each component scales independently  
✅ **High Availability**: Multiple replicas prevent single points of failure  
✅ **Performance**: DaemonSet pattern eliminates service discovery overhead  
✅ **Flexibility**: Gateway can route to multiple backends  
✅ **Cost Optimization**: Tail sampling reduces storage costs  

---

## Features

- ✅ **Multi-protocol support**: OTLP (gRPC/HTTP), Jaeger
- ✅ **Intelligent sampling**: Tail sampling with error/latency-based policies
- ✅ **Multi-source ingestion**: K8s pods, EC2 instances, Lambda functions
- ✅ **AWS native**: IRSA for authentication, VPC integration
- ✅ **Production-ready**: Health checks, resource limits, auto-scaling
- ✅ **ARM64 support**: Runs on Graviton instances
- ✅ **Prometheus metrics**: Built-in observability

---

## Prerequisites

### Required AWS Resources

1. **EKS Cluster** (v1.24+)
   - OIDC provider enabled
   - VPC with private subnets
   
2. **AWS OpenSearch Domain** (v2.5+)
   - VPC deployment (recommended)
   - IAM authentication enabled
   - Security group allowing inbound 443 from EKS nodes

3. **IAM Permissions**
   - Ability to create IAM roles and policies
   - Access to EKS cluster
   - OpenSearch domain access

### Required Tools
```bash
kubectl >= 1.24
aws-cli >= 2.0
helm >= 3.0 (optional, for AWS Load Balancer Controller)
```

### Optional (for NLB setup)

- AWS Load Balancer Controller installed in cluster
- Network Load Balancer and Target Groups

---

## Quick Start

### 1. Clone Repository
```bash
git clone https://github.com/your-org/otel-tracing.git
cd otel-tracing
```

### 2. Set Environment Variables
```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export AWS_REGION="us-east-1"
export EKS_CLUSTER_NAME="my-eks-cluster"
export OPENSEARCH_ENDPOINT="vpc-my-domain-xxxxx.us-east-1.es.amazonaws.com"
export OPENSEARCH_DOMAIN_NAME="my-opensearch-domain"
```

### 3. Get EKS OIDC Provider ID
```bash
export OIDC_PROVIDER=$(aws eks describe-cluster \
  --name $EKS_CLUSTER_NAME \
  --region $AWS_REGION \
  --query "cluster.identity.oidc.issuer" \
  --output text | cut -d '/' -f 5)

echo "OIDC Provider ID: $OIDC_PROVIDER"
```

### 4. Create IAM Role
```bash
# Update placeholders in IAM policy files
cd iam/
sed -i "s//$AWS_ACCOUNT_ID/g" otel-opensearch-policy.json
sed -i "s//$AWS_REGION/g" otel-opensearch-policy.json
sed -i "s//$OPENSEARCH_DOMAIN_NAME/g" otel-opensearch-policy.json

sed -i "s//$AWS_ACCOUNT_ID/g" otel-trust-policy.json
sed -i "s//$AWS_REGION/g" otel-trust-policy.json
sed -i "s//$OIDC_PROVIDER/g" otel-trust-policy.json

# Create IAM role
aws iam create-role \
  --role-name otel-gateway-opensearch-role \
  --assume-role-policy-document file://otel-trust-policy.json

aws iam put-role-policy \
  --role-name otel-gateway-opensearch-role \
  --policy-name otel-opensearch-policy \
  --policy-document file://otel-opensearch-policy.json

# Get Role ARN
export IAM_ROLE_ARN=$(aws iam get-role \
  --role-name otel-gateway-opensearch-role \
  --query 'Role.Arn' \
  --output text)

echo "IAM Role ARN: $IAM_ROLE_ARN"
cd ..
```

### 5. Update Kubernetes Manifests
```bash
# Update OTEL Gateway
cd k8s/
sed -i "s||$AWS_ACCOUNT_ID|g" otel-gateway.yaml
sed -i "s||$AWS_REGION|g" otel-gateway.yaml

# Update Data Prepper
sed -i "s|\${OPENSEARCH_ENDPOINT}|https://$OPENSEARCH_ENDPOINT:443|g" data-prepper.yaml
sed -i "s|\${AWS_REGION}|$AWS_REGION|g" data-prepper.yaml

# Update OTEL Collector (if needed)
sed -i "s|eks-aps1-dev-1|$EKS_CLUSTER_NAME|g" otel-collector.yaml
sed -i "s|ap-south-1|$AWS_REGION|g" otel-collector.yaml
```

### 6. Deploy Infrastructure
```bash
# Deploy in order
kubectl apply -f otel-collector.yaml
kubectl apply -f otel-gateway.yaml
kubectl apply -f data-prepper.yaml

# Verify all pods are running
kubectl get pods -n tracing -w
```

### 7. Deploy Test Applications (Optional)
```bash
kubectl apply -f examples/python-trace-app.yaml
kubectl apply -f examples/go-trace-app.yaml
kubectl apply -f examples/traffic-generator.yaml

# Trigger test traffic
kubectl create job --from=cronjob/traffic-generator test-run -n tracing
```

### 8. Verify Traces in OpenSearch

Open OpenSearch Dashboards → Observability → Trace Analytics

---

## Detailed Setup

### Step 1: IAM Configuration

#### 1.1 Understand IRSA (IAM Roles for Service Accounts)

IRSA allows Kubernetes service accounts to assume IAM roles without needing AWS credentials in pods.

**How it works:**
```
ServiceAccount → OIDC Provider → IAM Role → AWS Permissions
```

#### 1.2 Create IAM Policies

Navigate to `iam/` directory and review the policies:

**otel-opensearch-policy.json**: Grants OpenSearch write permissions
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "es:ESHttpPost",
      "es:ESHttpPut",
      "es:ESHttpGet",
      "es:ESHttpHead"
    ],
    "Resource": "arn:aws:es:::domain//*"
  }]
}
```

**otel-trust-policy.json**: Allows EKS service account to assume role
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam:::oidc-provider/oidc.eks..amazonaws.com/id/"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks..amazonaws.com/id/:sub": "system:serviceaccount:tracing:otel-gateway"
      }
    }
  }]
}
```

#### 1.3 Create and Attach Role
```bash
# Create role
aws iam create-role \
  --role-name otel-gateway-opensearch-role \
  --assume-role-policy-document file://iam/otel-trust-policy.json \
  --description "IAM role for OTEL Gateway to access OpenSearch"

# Attach inline policy
aws iam put-role-policy \
  --role-name otel-gateway-opensearch-role \
  --policy-name otel-opensearch-policy \
  --policy-document file://iam/otel-opensearch-policy.json

# Verify
aws iam get-role --role-name otel-gateway-opensearch-role
```

### Step 2: Deploy OTEL Collector (DaemonSet)

#### 2.1 Understanding the Collector

The OTEL Collector runs on **every node** as a DaemonSet. Applications send traces to `localhost:4317` (gRPC) or `localhost:4318` (HTTP), eliminating the need for service discovery.

**Key Features:**
- Receives OTLP and Jaeger protocols
- Adds resource attributes (cluster, environment, region)
- Batches spans before forwarding
- Memory-limited to prevent OOM

#### 2.2 Deploy
```bash
kubectl apply -f k8s/otel-collector.yaml
```

#### 2.3 Verify
```bash
# Check DaemonSet
kubectl get daemonset otel-collector -n tracing

# Expected: One pod per node
kubectl get pods -n tracing -l app=otel-collector -o wide

# Check logs
kubectl logs -n tracing -l app=otel-collector --tail=50
```

**Expected log output:**
```
Everything is ready. Begin running and processing data.
```

#### 2.4 Troubleshooting

| Issue | Solution |
|-------|----------|
| Pods not scheduling | Check node selectors/tolerations match your nodes |
| CrashLoopBackOff | Check logs: `kubectl logs -n tracing <pod>` |
| Image pull errors | Verify network access to `otel/opentelemetry-collector-contrib` |

### Step 3: Deploy OTEL Gateway

#### 3.1 Understanding the Gateway

The Gateway is a **central aggregation point** that:
- Receives traces from all collectors
- Performs tail sampling (keeps errors, slow traces, samples rest)
- Routes traces to Data Prepper
- Provides a single point for advanced processing

**Benefits:**
- Reduces load on backend (sampling)
- Can route to multiple destinations
- Centralized configuration
- Scales independently

#### 3.2 Update Configuration

Edit `k8s/otel-gateway.yaml`:
```yaml
annotations:
  eks.amazonaws.com/role-arn: arn:aws:iam:::role/otel-gateway-opensearch-role

env:
  - name: AWS_REGION
    value: ""
```

#### 3.3 Deploy
```bash
kubectl apply -f k8s/otel-gateway.yaml
```

#### 3.4 Verify
```bash
# Check deployment
kubectl get deployment otel-gateway -n tracing
kubectl get pods -n tracing -l app=otel-gateway

# Check service
kubectl get svc otel-gateway -n tracing

# Check logs
kubectl logs -n tracing -l app=otel-gateway --tail=50
```

**Expected log output:**
```
Everything is ready. Begin running and processing data.
```

#### 3.5 Test IRSA
```bash
# Verify IAM role is assumed
kubectl exec -n tracing  -- env | grep AWS
```

Should see:
```
AWS_ROLE_ARN=arn:aws:iam::ACCOUNT:role/otel-gateway-opensearch-role
AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/eks.amazonaws.com/serviceaccount/token
```

### Step 4: Deploy Data Prepper

#### 4.1 Understanding Data Prepper

Data Prepper:
- Receives OTLP traces from Gateway
- Transforms to OpenSearch trace-analytics format
- Creates service maps from trace data
- Writes to OpenSearch with IAM auth

**Pipelines:**
1. **entry-pipeline**: Receives OTLP on port 21890
2. **raw-pipeline**: Processes individual spans → `otel-v1-apm-span-*` indices
3. **service-map-pipeline**: Generates relationships → `otel-v1-apm-service-map` index

#### 4.2 Update Configuration

Edit `k8s/data-prepper.yaml`:

Replace placeholders:
```yaml
env:
  - name: OPENSEARCH_ENDPOINT
    value: "https://vpc-your-domain-xxxxx.region.es.amazonaws.com:443"
  - name: AWS_REGION
    value: "us-east-1"
```

**For ARM64 (Graviton) nodes**, you need a custom image:
```yaml
image: /data-prepper:2.6.1-arm64
```

See `k8s/data-prepper-README.md` for building ARM64 image.

**For x86 nodes**, use official image:
```yaml
image: opensearchproject/data-prepper:2.6.1
```

#### 4.3 Deploy
```bash
kubectl apply -f k8s/data-prepper.yaml
```

#### 4.4 Verify
```bash
# Check deployment
kubectl get deployment data-prepper -n tracing
kubectl get pods -n tracing -l app=data-prepper

# Check logs - CRITICAL STEP
kubectl logs -n tracing -l app=data-prepper --tail=100
```

**Expected successful logs:**
```
INFO  org.opensearch.dataprepper.plugins.sink.opensearch.OpenSearchSink - Initialized OpenSearch sink
INFO  org.opensearch.dataprepper.pipeline.Pipeline - Pipeline [raw-pipeline] Sink is ready, starting source...
INFO  org.opensearch.dataprepper.pipeline.Pipeline - Pipeline [service-map-pipeline] Sink is ready, starting source...
INFO  org.opensearch.dataprepper.plugins.source.oteltrace.OTelTraceSource - Started otel_trace_source on port 21890...
```

#### 4.5 Common Issues

**Issue: Connection timeout to OpenSearch**
```bash
# Test connectivity from pod
kubectl exec -n tracing  -- \
  curl -I --max-time 5 https://:443
```

**Should return**: `HTTP/2 401` (authentication required - this is good!)

**If timeout:**
- Check security groups (EKS nodes → OpenSearch port 443)
- Verify OpenSearch endpoint DNS resolves
- Check VPC routing

**Issue: IAM permission denied**

Check logs for:
```
User: arn:aws:sts::ACCOUNT:assumed-role/otel-gateway-opensearch-role is not authorized
```

**Fix**: Update IAM policy to include required OpenSearch actions.

**Issue: "exec format error"**

**Cause**: x86 image on ARM64 node (or vice versa)

**Fix**: Use correct image architecture or add nodeSelector.

### Step 5: Optional - Expose Gateway via NLB

#### 5.1 Why Expose Gateway?

To collect traces from:
- **EC2 instances** running outside EKS
- **Lambda functions**
- **On-premises services**

#### 5.2 Choose Deployment Option

**Option A: Manual NLB + TargetGroupBinding** (Recommended for production)
```bash
# 1. Create NLB and Target Groups in AWS Console or Terraform
# 2. Note Target Group ARNs
# 3. Update k8s/otel-gateway-nlb-manual.yaml with ARNs
# 4. Deploy
kubectl apply -f k8s/otel-gateway-nlb-manual.yaml
```

**Option B: Auto-created NLB via Service**
```bash
kubectl apply -f k8s/otel-gateway-nlb-ingress.yaml

# Get NLB DNS
kubectl get svc otel-gateway-nlb -n tracing
```

#### 5.3 Verify Target Health
```bash
aws elbv2 describe-target-health \
  --target-group-arn  \
  --region $AWS_REGION
```

**Expected**: All targets `healthy`

#### 5.4 Configure External Clients

**EC2 Instance:**
```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://:4317
```

**Lambda Function:**
```python
otlp_exporter = OTLPSpanExporter(
    endpoint=":4317",
    insecure=True
)
```

See `k8s/nlb-options-README.md` for detailed configuration.

---

## Configuration

### OTEL Collector Configuration

**Location**: `otel-collector.yaml` → ConfigMap `otel-collector-config`

**Key Settings:**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317  # Listen on all interfaces
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s              # Batch spans for 5s
    send_batch_size: 1024    # Or until 1024 spans

  resource:
    attributes:
      - key: cluster
        value: "${CLUSTER_NAME}"  # Add cluster identifier

exporters:
  otlp:
    endpoint: "otel-gateway.tracing.svc.cluster.local:4317"
```

**Customization:**

1. **Change cluster/environment labels:**
```yaml
resource:
  attributes:
    - key: environment
      value: "production"  # or staging, dev
    - key: team
      value: "platform"
```

2. **Adjust resource limits:**
```yaml
resources:
  requests:
    cpu: "200m"      # Increase for high-traffic nodes
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

### OTEL Gateway Configuration

**Location**: `otel-gateway.yaml` → ConfigMap `otel-gateway-config`

**Sampling Configuration:**
```yaml
processors:
  tail_sampling:
    decision_wait: 10s  # Wait 10s to see full trace
    policies:
      - name: errors-policy
        type: status_code
        status_code:
          status_codes: [ERROR]  # Keep all errors
      
      - name: slow-traces-policy
        type: latency
        latency:
          threshold_ms: 1000  # Keep traces >1s
      
      - name: probabilistic-policy
        type: probabilistic
        probabilistic:
          sampling_percentage: 20  # Keep 20% of normal traces
```

**Adjust sampling:**
- **High traffic**: Lower `sampling_percentage` to 5-10%
- **Low traffic**: Increase to 50-100%
- **Debug mode**: Set to 100% temporarily

### Data Prepper Configuration

**Location**: `data-prepper.yaml` → ConfigMap `data-prepper-config`

**OpenSearch Connection:**
```yaml
sink:
  - opensearch:
      hosts:
        - "https://your-opensearch-endpoint:443"
      aws_sigv4: true
      aws_region: "us-east-1"
      index_type: trace-analytics-raw
```

**Customize index names:**
```yaml
# In pipelines.yaml
sink:
  - opensearch:
      index_type: custom-trace-index  # Change index pattern
```

---

## Application Integration

### Kubernetes Pods

Applications running in Kubernetes should send traces to **localhost**:

**Environment Variables:**
```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://localhost:4318"  # HTTP
  # OR
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://localhost:4317"  # gRPC
```

### Python (Flask/Django)

**Install dependencies:**
```bash
pip install opentelemetry-api \
            opentelemetry-sdk \
            opentelemetry-instrumentation-flask \
            opentelemetry-exporter-otlp
```

**Instrumentation code:**
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.sdk.resources import Resource

# Configure
resource = Resource(attributes={
    "service.name": "my-python-service",
    "service.version": "1.0.0",
    "deployment.environment": "production"
})

provider = TracerProvider(resource=resource)

# OTLP exporter
otlp_exporter = OTLPSpanExporter(
    endpoint="http://localhost:4318/v1/traces",
    timeout=10
)

provider.add_span_processor(BatchSpanProcessor(otlp_exporter))
trace.set_tracer_provider(provider)

# Auto-instrument Flask
app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)

@app.route('/')
def hello():
    # Traces automatically captured
    return "Hello World!"
```

### Go

**Install dependencies:**
```bash
go get go.opentelemetry.io/otel
go get go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp
go get go.opentelemetry.io/otel/sdk/trace
```

**Instrumentation code:**
```go
package main

import (
    "context"
    "log"
    "net/http"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.17.0"
)

func initTracer() (*sdktrace.TracerProvider, error) {
    ctx := context.Background()

    // OTLP exporter
    exporter, err := otlptracehttp.New(ctx,
        otlptracehttp.WithEndpoint("localhost:4318"),
        otlptracehttp.WithInsecure(),
    )
    if err != nil {
        return nil, err
    }

    // Resource
    res, err := resource.New(ctx,
        resource.WithAttributes(
            semconv.ServiceName("my-go-service"),
            semconv.ServiceVersion("1.0.0"),
        ),
    )
    if err != nil {
        return nil, err
    }

    // TracerProvider
    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(exporter),
        sdktrace.WithResource(res),
    )

    otel.SetTracerProvider(tp)
    return tp, nil
}

func main() {
    tp, err := initTracer()
    if err != nil {
        log.Fatal(err)
    }
    defer tp.Shutdown(context.Background())

    // Your application code
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        tracer := otel.Tracer("my-service")
        ctx, span := tracer.Start(r.Context(), "handle-request")
        defer span.End()

        // Your logic here
        w.Write([]byte("Hello World!"))
    })

    http.ListenAndServe(":8080", nil)
}
```

### Node.js (Express)

**Install dependencies:**
```bash
npm install @opentelemetry/api \
            @opentelemetry/sdk-node \
            @opentelemetry/auto-instrumentations-node \
            @opentelemetry/exporter-trace-otlp-http
```

**Instrumentation (tracing.js):**
```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { Resource } = require('@opentelemetry/resources');
const { SemanticResourceAttributes } = require('@opentelemetry/semantic-conventions');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  resource: new Resource({
    [SemanticResourceAttributes.SERVICE_NAME]: 'my-node-service',
  }),
  traceExporter: new OTLPTraceExporter({
    url: 'http://localhost:4318/v1/traces',
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

process.on('SIGTERM', () => {
  sdk.shutdown()
    .then(() => console.log('Tracing terminated'))
    .catch((error) => console.log('Error terminating tracing', error))
    .finally(() => process.exit(0));
});
```

**App (app.js):**
```javascript
require('./tracing');  // Must be first!
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000);
```

### Java (Spring Boot)

**Add dependencies (pom.xml):**
```xml

  io.opentelemetry
  opentelemetry-api
  1.32.0


  io.opentelemetry
  opentelemetry-sdk
  1.32.0


  io.opentelemetry
  opentelemetry-exporter-otlp
  1.32.0

```

**Or use Java agent (easier):**
```bash
# Download agent
curl -L https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar -o opentelemetry-javaagent.jar

# Run application
java -javaagent:opentelemetry-javaagent.jar \
     -Dotel.service.name=my-java-service \
     -Dotel.exporter.otlp.endpoint=http://localhost:4318 \
     -jar myapp.jar
```

---

## Verification

### Step 1: Check Pod Status
```bash
kubectl get pods -n tracing
```

**Expected output:**
```
NAME                            READY   STATUS    RESTARTS   AGE
otel-collector-xxxxx            1/1     Running   0          10m
otel-collector-yyyyy            1/1     Running   0          10m
otel-gateway-xxxxx              1/1     Running   0          8m
otel-gateway-yyyyy              1/1     Running   0          8m
data-prepper-xxxxx              1/1     Running   0          5m
data-prepper-yyyyy              1/1     Running   0          5m
```

### Step 2: Check Services and Endpoints
```bash
kubectl get svc -n tracing
kubectl get endpoints -n tracing
```

### Step 3: Verify Data Prepper Logs
```bash
kubectl logs -n tracing -l app=data-prepper --tail=50
```

**Look for:**
```
✅ Initialized OpenSearch sink
✅ Pipeline [raw-pipeline] Sink is ready
✅ Started otel_trace_source on port 21890
```

### Step 4: Check OpenSearch Indices

**In OpenSearch Dashboards Dev Tools:**
```json
GET _cat/indices?v
```

**Expected indices:**
```
otel-v1-apm-span-000001
otel-v1-apm-service-map
```

### Step 5: Query Traces
```json
GET otel-v1-apm-span-*/_search
{
  "size": 10,
  "sort": [{"endTime": "desc"}],
  "query": {
    "range": {
      "endTime": {
        "gte": "now-1h"
      }
    }
  }
}
```

### Step 6: View in Trace Analytics

1. Go to **OpenSearch Dashboards**
2. Navigate to **Observability → Trace Analytics**
3. Select time range: **Last 1 hour**
4. Click **Refresh**

**You should see:**
- **Dashboard**: Overview with latency, errors, throughput
- **Services**: List of services with metrics
- **Traces**: Individual trace spans with drill-down

### Step 7: View Service Map

1. Go to **Trace Analytics → Services**
2. See visual graph of service dependencies
3. Click nodes to see metrics (latency, error rate, throughput)

---

## Troubleshooting

### Issue: Traces Not Appearing in OpenSearch

#### Diagnostic Steps

**1. Check application is sending traces:**
```bash
# Check collector logs for received spans
kubectl logs -n tracing -l app=otel-collector --tail=100 | grep "Traces received"
```

**2. Check gateway is receiving from collector:**
```bash
kubectl logs -n tracing -l app=otel-gateway --tail=100 | grep -E "received|exported"
```

**3. Check Data Prepper is receiving from gateway:**
```bash
kubectl logs -n tracing -l app=data-prepper --tail=100 | grep -E "received|processing"
```

**4. Check Data Prepper can connect to OpenSearch:**
```bash
kubectl exec -n tracing  -- \
  curl -I --max-time 5 https://:443
```

**Expected**: `HTTP/2 401` (authentication required - this means connectivity is OK)

**If timeout:**
- Check security groups
- Verify DNS resolution
- Check VPC peering/routing

#### Common Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| Collector logs show no received spans | Application not sending traces | Check app configuration and OTEL SDK setup |
| Gateway shows "connection refused" to Data Prepper | Data Prepper not ready | Check Data Prepper logs and pod status |
| Data Prepper shows "connection timeout" to OpenSearch | Network/security group issue | Verify security group allows EKS → OpenSearch:443 |
| Data Prepper shows IAM auth error | IRSA misconfigured | Verify IAM role ARN in ServiceAccount annotation |
| Traces in OpenSearch but not in dashboard | Index pattern or time range issue | Check index pattern and use wider time range |

### Issue: High Memory Usage

**Symptoms:**
- Pods getting OOMKilled
- `kubectl top pods` shows high memory

**Solutions:**

**1. Adjust memory limits:**
```yaml
resources:
  limits:
    memory: "4Gi"  # Increase
```

**2. Reduce batch sizes:**
```yaml
processors:
  batch:
    send_batch_size: 512  # Reduce from 1024
```

**3. Increase sampling:**
```yaml
tail_sampling:
  probabilistic:
    sampling_percentage: 10  # Reduce from 20
```

### Issue: Traces Being Dropped

**Check queue sizes:**
```bash
# Check gateway metrics
kubectl port-forward -n tracing svc/otel-gateway 8888:8888
curl http://localhost:8888/metrics | grep queue
```

**Solutions:**

**1. Scale gateway:**
```bash
kubectl scale deployment otel-gateway -n tracing --replicas=4
```

**2. Increase queue size:**
```yaml
exporters:
  otlp/dataprepper:
    sending_queue:
      queue_size: 5000  # Increase from 1000
```

### Issue: Slow Query Performance

**Symptoms:**
- OpenSearch queries timeout
- Dashboards slow to load

**Solutions:**

**1. Reduce retention:**
```json
// Create ISM policy to delete old indices
PUT _plugins/_ism/policies/trace-retention-policy
{
  "policy": {
    "description": "Delete trace indices after 7 days",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "transitions": [{
          "state_name": "delete",
          "conditions": {"min_index_age": "7d"}
        }]
      },
      {
        "name": "delete",
        "actions": [{"delete": {}}]
      }
    ]
  }
}
```

**2. Add more OpenSearch data nodes**

**3. Use index rollover:**
```json
PUT _index_template/otel-span-template
{
  "index_patterns": ["otel-v1-apm-span-*"],
  "template": {
    "settings": {
      "number_of_shards": 2,
      "number_of_replicas": 1
    }
  }
}
```

### Debug Commands Reference
```bash
# View all resources
kubectl get all -n tracing

# Describe pod for events
kubectl describe pod  -n tracing

# Get pod logs
kubectl logs -n tracing  --tail=100 -f

# Get previous pod logs (if crashed)
kubectl logs -n tracing  --previous

# Exec into pod
kubectl exec -it -n tracing  -- /bin/sh

# Check resource usage
kubectl top pods -n tracing
kubectl top nodes

# Port-forward for local testing
kubectl port-forward -n tracing svc/otel-gateway 4317:4317
kubectl port-forward -n tracing svc/data-prepper 21890:21890

# Test connectivity
kubectl run test-curl --image=curlimages/curl -it --rm -- sh
```

---

## Production Considerations

### High Availability

**1. Multiple Replicas:**
```yaml
spec:
  replicas: 3  # Minimum for production
```

**2. Pod Disruption Budgets:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: otel-gateway-pdb
  namespace: tracing
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: otel-gateway
```

**3. Anti-Affinity:**
```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values:
            - otel-gateway
        topologyKey: kubernetes.io/hostname
```

### Security

**1. Enable TLS for OTLP receivers:**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        tls:
          cert_file: /certs/tls.crt
          key_file: /certs/tls.key
```

**2. Network Policies:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: otel-gateway-netpol
  namespace: tracing
spec:
  podSelector:
    matchLabels:
      app: otel-gateway
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: otel-collector
    ports:
    - protocol: TCP
      port: 4317
```

**3. Use AWS Secrets Manager for sensitive configs:**
```yaml
env:
  - name: OPENSEARCH_PASSWORD
    valueFrom:
      secretKeyRef:
        name: opensearch-credentials
        key: password
```

### Monitoring

**1. Prometheus ServiceMonitor:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: otel-gateway
  namespace: tracing
spec:
  selector:
    matchLabels:
      app: otel-gateway
  endpoints:
  - port: metrics
    interval: 30s
```

**2. Key Metrics to Alert On:**
- `otelcol_receiver_refused_spans` > 0
- `otelcol_exporter_send_failed_spans` > 100
- `otelcol_processor_batch_timeout_trigger_send` increasing
- Pod CPU > 80%
- Pod Memory > 80%

**3. Grafana Dashboard:**

Import community dashboard: https://grafana.com/grafana/dashboards/15983

### Cost Optimization

**1. Aggressive Sampling:**
```yaml
tail_sampling:
  probabilistic:
    sampling_percentage: 5  # Keep only 5%
```

**2. Short Retention:**
```json
// Keep traces for 3 days only
"min_index_age": "3d"
```

**3. Use UltraWarm:**

Move older indices to UltraWarm storage after 7 days.

**4. Reduce replicas in non-prod:**
```yaml
spec:
  replicas: 1  # For dev/staging
```

### Disaster Recovery

**1. Backup OpenSearch:**
```bash
# Create snapshot repository
PUT _snapshot/my-backup
{
  "type": "s3",
  "settings": {
    "bucket": "my-opensearch-backups",
    "region": "us-east-1"
  }
}

# Take snapshot
PUT _snapshot/my-backup/snapshot-1
```

**2. GitOps for Kubernetes configs:**

Store all YAML files in Git and use FluxCD/ArgoCD.

**3. Document runbooks:**

Create runbooks for common incidents in `docs/runbooks/`.

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup
```bash
# Fork and clone
git clone https://github.com/your-org/otel-tracing.git
cd otel-tracing

# Create feature branch
git checkout -b feature/my-feature

# Make changes and test
kubectl apply -f k8s/

# Submit PR
git push origin feature/my-feature
```

### Code Style

- Use meaningful commit messages
- Update README.md for new features
- Add examples for new configurations
- Test changes in dev environment first

---

## Support

### Getting Help

- **Issues**: [GitHub Issues](https://github.com/your-org/otel-tracing/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/otel-tracing/discussions)
- **OpenTelemetry Slack**: [CNCF Slack #opentelemetry](https://slack.cncf.io/)

### Reporting Bugs

Please include:
- Kubernetes version
- EKS version
- Component versions (collector, gateway, data prepper)
- Logs from affected pods
- Steps to reproduce

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- [OpenTelemetry Project](https://opentelemetry.io/)
- [OpenSearch Project](https://opensearch.org/)
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- Community contributors

---

## Changelog

### v1.0.0 (2024-11-26)
- Initial release
- OTEL Collector DaemonSet
- OTEL Gateway with tail sampling
- Data Prepper integration
- OpenSearch Service support
- ARM64/Graviton support
- NLB integration for external sources
- Example applications

---

**Questions?** Open an issue or start a discussion!

**Star this repo** if you find it useful! ⭐
