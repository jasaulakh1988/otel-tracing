# NLB Configuration Options for OTEL Gateway

## Overview
The OTEL Gateway can be exposed externally via NLB for EC2 instances and Lambda functions to send traces.

## Prerequisites
- AWS Load Balancer Controller installed in cluster
- Appropriate IAM permissions for LBC
- Subnets tagged for auto-discovery (if using auto-creation)

## Option 1: Manual NLB with TargetGroupBinding (Recommended for Production)

**Use when:**
- You want full control over NLB configuration
- Need to share NLB across multiple services
- Want to manage NLB lifecycle separately from Kubernetes

**Setup:**
1. Create NLB and Target Groups manually in AWS
2. Note the Target Group ARNs
3. Update `otel-gateway-nlb-manual.yaml` with your ARNs
4. Apply: `kubectl apply -f otel-gateway-nlb-manual.yaml`

**Pros:**
- Full control over NLB settings
- Can attach to WAF, Shield, etc.
- Predictable DNS name

**Cons:**
- Manual NLB creation required
- More initial setup

## Option 2: Auto-Created NLB via LoadBalancer Service (Easiest)

**Use when:**
- Quick setup needed
- Don't need advanced NLB features
- Standard internal/external NLB is sufficient

**Setup:**
1. Update annotations in `otel-gateway-nlb-ingress.yaml` if needed
2. Apply: `kubectl apply -f otel-gateway-nlb-ingress.yaml`
3. Get NLB DNS: `kubectl get svc otel-gateway-nlb -n tracing`

**Pros:**
- Automatic creation/deletion
- Simple configuration
- Managed by Kubernetes

**Cons:**
- Less control over NLB
- DNS name changes if service recreated

## Option 3: Ingress with NLB (Advanced)

**Use when:**
- Need path-based routing
- Want multiple services behind one NLB
- Need ALB features with NLB backend

**Setup:**
1. Ensure IngressClass configured
2. Apply: `kubectl apply -f otel-gateway-ingress.yaml`
3. Get Ingress address: `kubectl get ingress otel-gateway-ingress -n tracing`

**Pros:**
- Most flexible
- Path-based routing
- Multiple backends

**Cons:**
- Most complex setup
- gRPC support can be tricky

## Recommended Approach

**For Production:** Option 1 (Manual NLB)
- Create NLB with Terraform/CloudFormation
- Use TargetGroupBinding to connect

**For Development/Testing:** Option 2 (LoadBalancer Service)
- Quick to set up
- Easy to tear down

## Configuration

### For EC2 Instances
```bash
# Export OTEL endpoint
export OTEL_EXPORTER_OTLP_ENDPOINT=http://<NLB_DNS_NAME>:4317
```

### For Lambda Functions
```python
import os
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Configure
tracer_provider = TracerProvider()
otlp_exporter = OTLPSpanExporter(
    endpoint="<NLB_DNS_NAME>:4317",
    insecure=True  # Use False with TLS in production
)
tracer_provider.add_span_processor(BatchSpanProcessor(otlp_exporter))
trace.set_tracer_provider(tracer_provider)
```

## Security Considerations

1. **Internal NLB:** Use for private networks only
2. **TLS:** Enable TLS in production (requires certificate configuration)
3. **Security Groups:** Restrict access to known CIDR ranges
4. **Authentication:** Consider using OTLP with mTLS or API keys

## Troubleshooting

### Check NLB Status
```bash
# For LoadBalancer service
kubectl get svc otel-gateway-nlb -n tracing

# For TargetGroupBinding
kubectl get targetgroupbinding -n tracing
kubectl describe targetgroupbinding otel-gateway-tgb-grpc -n tracing
```

### Verify Target Health
```bash
aws elbv2 describe-target-health \
  --target-group-arn <YOUR_TG_ARN> \
  --region <AWS_REGION>
```

### Test Connectivity
```bash
# From EC2 instance
telnet <NLB_DNS_NAME> 4317
```
