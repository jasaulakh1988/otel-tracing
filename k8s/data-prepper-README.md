# Data Prepper Configuration

## Overview
Data Prepper transforms OTLP traces from OTEL Gateway into OpenSearch trace-analytics format.

## Architecture Note
**Important:** The official `opensearchproject/data-prepper:2.6.1` image is **x86 only** and will not work on ARM64/Graviton nodes without building a custom image.

### For ARM64 (Graviton) Nodes
You have two options:

#### Option 1: Build Custom ARM64 Image (Recommended)
```bash
# On an ARM64 EC2 instance
wget https://artifacts.opensearch.org/data-prepper/2.6.1/opensearch-data-prepper-2.6.1-linux-arm64.tar.gz
tar -xzf opensearch-data-prepper-2.6.1-linux-arm64.tar.gz

# Create Dockerfile
cat > Dockerfile <<'EOF'
FROM amazoncorretto:11-al2023
WORKDIR /usr/share/data-prepper
COPY opensearch-data-prepper-2.6.1 .
EXPOSE 21890 4900
ENTRYPOINT ["/bin/sh", "bin/data-prepper"]
EOF

# Build and push
docker build -t <YOUR_ECR_REPO>/data-prepper:2.6.1-arm64 .
docker push <YOUR_ECR_REPO>/data-prepper:2.6.1-arm64

# Update data-prepper.yaml with your image
```

#### Option 2: Use x86 Nodes
Add node selector to force x86 scheduling:
```yaml
nodeSelector:
  kubernetes.io/arch: amd64
```

### For x86 Nodes
The official image works directly:
```yaml
image: opensearchproject/data-prepper:2.6.1
```

## Configuration

### 1. Update ConfigMap
Edit `data-prepper-config` ConfigMap in `data-prepper.yaml`:
```yaml
env:
  - name: OPENSEARCH_ENDPOINT
    value: "https://vpc-your-domain-xxxxx.region.es.amazonaws.com:443"
  - name: AWS_REGION
    value: "us-east-1"
```

### 2. Verify ServiceAccount
The `otel-gateway` ServiceAccount must have the IAM role with OpenSearch permissions attached.

## Deployment
```bash
kubectl apply -f data-prepper.yaml
```

## Verification

### Check Pods
```bash
kubectl get pods -n tracing -l app=data-prepper
kubectl logs -n tracing -l app=data-prepper --tail=100
```

### Look for Success Messages
```
Pipeline [entry-pipeline] - Submitting request to initiate the pipeline processing
Started otel_trace_source on port 21890...
Initialized OpenSearch sink
```

### Check OpenSearch Indices
In OpenSearch Dashboards Dev Tools:
```json
GET _cat/indices?v
```

Should see:
- `otel-v1-apm-span-*`
- `otel-v1-apm-service-map`

## Troubleshooting

### Connection Timeouts to OpenSearch
1. **Verify security groups:** EKS nodes → OpenSearch port 443
2. **Check IAM permissions:** ServiceAccount has OpenSearch write access
3. **Test from pod:**
```bash
   kubectl exec -n tracing <data-prepper-pod> -- curl -I https://<opensearch-endpoint>:443
```

### "exec format error"
Image architecture doesn't match node architecture. Use custom ARM64 image or x86 nodes.

### Sink Not Ready
Check OpenSearch connectivity and IAM permissions. Look for specific errors:
```bash
kubectl logs -n tracing <data-prepper-pod> | grep -i "error\|failed"
```

## Performance Tuning

### Resource Limits
Adjust based on trace volume:
```yaml
resources:
  requests:
    cpu: 500m      # Start here
    memory: 1Gi    # Minimum recommended
  limits:
    cpu: 2         # Max for burst
    memory: 2Gi    # Prevent OOM
```

### Replica Count
- **Low volume (<1K spans/sec):** 2 replicas
- **Medium volume (1K-10K spans/sec):** 3-4 replicas
- **High volume (>10K spans/sec):** 5+ replicas or consider AWS OpenSearch Ingestion

## Alternative: AWS OpenSearch Ingestion
For very high throughput (>50K spans/sec), consider using AWS OpenSearch Ingestion instead of Data Prepper.
