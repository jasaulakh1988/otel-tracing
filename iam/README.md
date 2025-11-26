# IAM Setup for OTEL Gateway

## Prerequisites
- EKS cluster with OIDC provider enabled
- OpenSearch domain created

## Steps

### 1. Get your EKS OIDC Provider ID
```bash
aws eks describe-cluster --name <CLUSTER_NAME> --region <AWS_REGION> --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5
```

### 2. Create IAM Role
Replace placeholders in the policy files:
- `<AWS_ACCOUNT_ID>`: Your AWS account ID
- `<AWS_REGION>`: Your AWS region (e.g., us-east-1)
- `<OPENSEARCH_DOMAIN_NAME>`: Your OpenSearch domain name
- `<EKS_OIDC_PROVIDER_ID>`: From step 1
- `<NAMESPACE>`: Kubernetes namespace (default: tracing-dev)

### 3. Create the IAM role
```bash
aws iam create-role \
  --role-name otel-gateway-opensearch-role \
  --assume-role-policy-document file://otel-trust-policy.json

aws iam put-role-policy \
  --role-name otel-gateway-opensearch-role \
  --policy-name otel-opensearch-policy \
  --policy-document file://otel-opensearch-policy.json
```

### 4. Note the Role ARN
```bash
aws iam get-role --role-name otel-gateway-opensearch-role --query 'Role.Arn' --output text
```

Use this ARN in the ServiceAccount annotation in `k8s/otel-gateway.yaml`.
