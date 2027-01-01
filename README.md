# terraform-aws-tenx-retriever

Deploys the Log10x Retriever to your EKS cluster: keep logs in your own S3 and query them on demand.

It creates the SQS queues, the S3 buckets, an IAM role for the pods and the Helm release. A CloudWatch log group for query events is optional.

## Prerequisites

1. **Kubernetes Cluster** with:
   - Kubernetes version 1.21+
   - Sufficient capacity for retriever pods
   - For EKS: OIDC provider configured (standard for EKS clusters)

2. **Terraform Providers Configured** in your parent module:
   - AWS provider >= 6.3.0
   - Kubernetes provider >= 3.0 (configured to connect to your cluster)
   - Helm provider >= 3.0 (configured to connect to your cluster)

3. **Terraform** version 1.0 or higher

4. **For IRSA (EKS)**: OIDC provider ARN and URL from your cluster

## Quick Start

### Basic Usage (EKS)

```hcl
# Configure providers
provider "aws" {
  region = "us-east-1"
}

data "aws_eks_cluster" "main" {
  name = "my-eks-cluster"
}

data "aws_eks_cluster_auth" "main" {
  name = "my-eks-cluster"
}

data "aws_iam_openid_connect_provider" "eks" {
  url = data.aws_eks_cluster.main.identity[0].oidc[0].issuer
}

provider "kubernetes" {
  host                   = data.aws_eks_cluster.main.endpoint
  cluster_ca_certificate = base64decode(data.aws_eks_cluster.main.certificate_authority[0].data)
  token                  = data.aws_eks_cluster_auth.main.token
}

provider "helm" {
  kubernetes = {
    host                   = data.aws_eks_cluster.main.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.main.certificate_authority[0].data)
    token                  = data.aws_eks_cluster_auth.main.token
  }
}

# Deploy retriever module
module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  # Required: API key
  tenx_api_key = var.tenx_api_key

  # Required: OIDC provider info for IRSA
  oidc_provider_arn = data.aws_iam_openid_connect_provider.eks.arn
  oidc_provider     = replace(data.aws_eks_cluster.main.identity[0].oidc[0].issuer, "https://", "")

  # Optional: Resource naming prefix (recommended: use cluster name)
  resource_prefix = "my-eks-cluster"

  # Providers are inherited automatically from parent module
}
```

This creates the SQS queues and S3 buckets and deploys the Retriever to the `default` namespace.

### Production Usage with Custom Configuration

```hcl
data "aws_iam_openid_connect_provider" "eks" {
  url = data.aws_eks_cluster.main.identity[0].oidc[0].issuer
}

module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  # Required
  tenx_api_key      = var.tenx_api_key
  oidc_provider_arn = data.aws_iam_openid_connect_provider.eks.arn
  oidc_provider     = replace(data.aws_eks_cluster.main.identity[0].oidc[0].issuer, "https://", "")

  # Resource naming
  resource_prefix = "production-cluster"

  # Kubernetes configuration
  namespace        = "log10x-retriever"
  create_namespace = true

  # Infrastructure naming (optional - uses resource_prefix if not specified)
  tenx_retriever_index_source_bucket_name  = "my-logs-bucket"
  tenx_retriever_index_results_bucket_name = "my-index-bucket"
  tenx_retriever_index_queue_name          = "prod-index-queue"
  tenx_retriever_query_queue_name          = "prod-query-queue"
  tenx_retriever_subquery_queue_name       = "prod-subquery-queue"
  tenx_retriever_stream_queue_name         = "prod-stream-queue"

  # CloudWatch Logs for query event logging (optional)
  tenx_retriever_query_log_group_name      = "/tenx/prod/retriever/query"
  tenx_retriever_query_log_group_retention = 14

  # Helm configuration
  helm_chart_version = "1.0.12"
  helm_values_file   = "retriever-values.yaml"

  # Tagging
  tags = {
    Environment = "production"
    Project     = "log10x"
    ManagedBy   = "terraform"
  }
}
```

## Architecture

```
Parent Terraform Module
    │
    ├─> Kubernetes Provider → This Module
    ├─> Helm Provider → This Module
    ├─> OIDC Provider Info → This Module
    │
    └─> This Module Creates:
            │
            ├─> IAM Role (IRSA)
            │       │
            │       └─> IAM Policy (S3 + SQS permissions)
            │
            ├─> Kubernetes Namespace
            │       │
            │       └─> Service Account (with IRSA annotation)
            │               │
            │               └─> Retriever Pods
            │                       │
            │                       ├─> S3 Buckets (source + index)
            │                       └─> SQS Queues (index + query + subquery + stream)
```

## IRSA (IAM Roles for Service Accounts)

This module sets up IRSA, which provides secure, credential-free AWS access to Kubernetes pods:

1. **OIDC Provider**: Uses the OIDC provider information you provide from your EKS cluster
2. **IAM Role Creation**: Creates an IAM role with a trust policy that allows the Kubernetes service account to assume it
3. **Service Account Annotation**: Annotates the Kubernetes service account with the IAM role ARN
4. **Automatic Credential Injection**: EKS automatically injects temporary AWS credentials into pods using this service account

### IAM Permissions

The module creates an IAM role with these permissions:

**S3 Input Bucket (Read-Only)**:
- `s3:GetObject` - Read source log files
- `s3:GetObjectTagging` - Read object tags
- `s3:GetObjectAcl` - Read object ACLs

**S3 Index Bucket (Full Access)**:
- `s3:ListBucket` - List index files
- `s3:GetObject` - Read existing index files
- `s3:GetObjectTagging` - Read object tags
- `s3:GetObjectAcl` - Read object ACLs
- `s3:PutObject` - Write new index files
- `s3:PutObjectTagging` - Write object tags
- `s3:PutObjectAcl` - Write object ACLs
- `s3:DeleteObject` - Remove obsolete index files

**SQS Queues (All Four Queues)**:
- `sqs:ReceiveMessage` - Poll for messages
- `sqs:DeleteMessage` - Remove processed messages
- `sqs:SendMessage` - Send messages (for pipeline invocation)
- `sqs:GetQueueAttributes` - Get queue metadata

**CloudWatch Logs (Conditional - only when `tenx_retriever_query_log_group_name` is set)**:
- `logs:CreateLogStream` - Create log streams for each query/worker
- `logs:PutLogEvents` - Write query progress and diagnostic events
- `logs:DescribeLogStreams` - List existing log streams

## Input Variables

### Required Variables

| Name | Description | Type |
|------|-------------|------|
| `tenx_api_key` | Log10x API key for authentication (sensitive) | `string` |
| `oidc_provider_arn` | ARN of the OIDC provider for IRSA (e.g., `arn:aws:iam::123456789012:oidc-provider/oidc.eks...`) | `string` |
| `oidc_provider` | OIDC provider URL without `https://` prefix (e.g., `oidc.eks.us-east-1.amazonaws.com/id/...`) | `string` |

### Infrastructure Configuration

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `resource_prefix` | Prefix for generated resource names. Recommended to use cluster name. | `string` | `"tenx-retriever"` |
| `tenx_retriever_index_source_bucket_name` | S3 bucket for source files. Auto-generated if empty. | `string` | `""` |
| `tenx_retriever_index_results_bucket_name` | S3 bucket for index results. Uses source bucket if empty. | `string` | `""` |
| `tenx_retriever_index_queue_name` | Index SQS queue name. Auto-generated if empty. | `string` | `""` |
| `tenx_retriever_query_queue_name` | Query SQS queue name. Auto-generated if empty. | `string` | `""` |
| `tenx_retriever_subquery_queue_name` | Sub-query SQS queue name. Auto-generated if empty. | `string` | `""` |
| `tenx_retriever_stream_queue_name` | Stream SQS queue name. Auto-generated if empty. | `string` | `""` |
| `create_s3_buckets` | Whether to create S3 buckets or use existing ones | `bool` | `true` |
| `tenx_retriever_queue_message_retention` | SQS message retention period in seconds | `number` | `345600` (4 days) |
| `tenx_retriever_index_trigger_suffix` | S3 suffix that triggers indexing (e.g., '.log') | `string` | `""` (all objects) |
| `tenx_retriever_query_log_group_name` | CloudWatch Logs log group for query event logging. If empty, disabled. | `string` | `""` |
| `tenx_retriever_query_log_group_retention` | Days to retain query event logs in CloudWatch Logs | `number` | `7` |
| `create_query_log_group` | Whether the module creates the CloudWatch log group. Set `false` to use an existing log group managed outside this module (still requires `tenx_retriever_query_log_group_name`). | `bool` | `true` |

### Observability Configuration

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `enable_observability_metrics` | Whether to create CloudWatch metric filters that extract operational metrics from the query log group. Requires `tenx_retriever_query_log_group_name`. | `bool` | `true` |
| `metric_namespace` | CloudWatch namespace for retriever observability metrics. | `string` | `"Log10x/Retriever"` |
| `metric_filter_name_prefix` | Prefix for metric filter resource names. Empty default derives from `tenx_retriever_query_log_group_name`. | `string` | `""` |
| `metric_filter_dependencies` | Optional list of resources the metric filters should wait for before being created. Required when `create_query_log_group = false` (BYO log group): pass the externally-managed log group resource so Terraform can sequence operations correctly. | `list(any)` | `[]` |

### Kubernetes Configuration

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `namespace` | Kubernetes namespace to deploy into | `string` | `"default"` |
| `create_namespace` | Whether to create the Kubernetes namespace | `bool` | `false` |
| `service_account_name` | Kubernetes service account name. Defaults to helm_release_name. | `string` | `""` |

### Helm Configuration

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `helm_release_name` | Helm release name | `string` | `"tenx-retriever"` |
| `helm_chart_version` | Version of the retriever-10x Helm chart | `string` | `"1.0.9"` |
| `helm_values_file` | Path to custom Helm values YAML file | `string` | `""` |

### Application Configuration

Set replicas, autoscaling and request limits per cluster in the file passed as `helm_values_file`. See the [chart settings](https://github.com/log-10x/helm-charts/tree/main/charts/retriever).

### IAM Configuration

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `iam_role_name` | IAM role name. Auto-generated if empty. | `string` | `""` |
| `additional_iam_policies` | Additional IAM policy statements | `list(object)` | `[]` |

### Tagging

| Name | Description | Type | Default |
|------|-------------|------|---------|
| `tags` | Tags to apply to AWS resources | `map(string)` | `{}` |

## Outputs

### Infrastructure Outputs

- `index_queue_url` - URL of the index SQS queue
- `query_queue_url` - URL of the query SQS queue
- `subquery_queue_url` - URL of the sub-query SQS queue
- `stream_queue_url` - URL of the stream SQS queue
- `index_source_bucket_name` - Name of the source S3 bucket
- `index_results_bucket_name` - Name of the index results S3 bucket
- `index_write_container` - S3 path for writing index results
- `query_log_group_name` - Name of the CloudWatch Logs log group for query events (empty if disabled)
- `query_log_group_arn` - ARN of the query event log group (empty if disabled)

### Observability Outputs

- `observability_metric_namespace` - CloudWatch namespace where retriever observability metrics are published (empty when metrics are disabled)
- `observability_metric_names` - Map of metric names (empty values when metrics are disabled). Its keys:
  - `scan_complete`, `stream_worker_complete`, `stream_worker_skipped`, `results_writer_complete`
  - `launch_failed`, `bloom_blobs_scanned`, `bloom_blobs_matched`, `stack_overflow`

### IAM Outputs

- `iam_role_arn` - ARN of the IAM role for IRSA
- `iam_role_name` - Name of the IAM role for IRSA

### Kubernetes Outputs

- `namespace` - Kubernetes namespace where retriever is deployed
- `service_account_name` - Name of the Kubernetes service account

### Helm Outputs

- `helm_release_name` - Name of the Helm release
- `helm_release_status` - Status of the Helm release
- `helm_release_version` - Version of the deployed Helm chart

## Advanced Usage

### Using Existing Infrastructure

If you already have SQS queues and S3 buckets:

```hcl
module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  tenx_api_key      = var.tenx_api_key
  oidc_provider_arn = var.oidc_provider_arn
  oidc_provider     = var.oidc_provider

  # Use existing infrastructure
  create_s3_buckets                        = false
  tenx_retriever_index_source_bucket_name   = "existing-logs-bucket"
  tenx_retriever_index_results_bucket_name  = "existing-index-bucket"
  tenx_retriever_index_queue_name           = "existing-index-queue"
  tenx_retriever_query_queue_name           = "existing-query-queue"
  tenx_retriever_subquery_queue_name        = "existing-subquery-queue"
  tenx_retriever_stream_queue_name          = "existing-stream-queue"
}
```

### Adding Custom IAM Policies

If your application needs additional AWS permissions:

```hcl
module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  tenx_api_key      = var.tenx_api_key
  oidc_provider_arn = var.oidc_provider_arn
  oidc_provider     = var.oidc_provider

  additional_iam_policies = [
    {
      sid       = "SNSNotifications"
      effect    = "Allow"
      actions   = ["sns:Publish"]
      resources = ["arn:aws:sns:us-east-1:123456789012:my-topic"]
    }
  ]
}
```

### Custom Helm Values

Use a custom values file for Helm configuration:

```hcl
module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  tenx_api_key      = var.tenx_api_key
  oidc_provider_arn = var.oidc_provider_arn
  oidc_provider     = var.oidc_provider

  helm_values_file = "${path.module}/custom-retriever-values.yaml"
}
```

### Observability Metrics

With a query log group set (`tenx_retriever_query_log_group_name`), the module publishes eight CloudWatch metrics in the `Log10x/Retriever` namespace. Turn them off with `enable_observability_metrics = false`.

| Metric | Source log line | Use |
|---|---|---|
| `ScanCompleteCount` | `scan complete:` | Per-query throughput |
| `StreamWorkerCompleteCount` | `stream worker complete:` | Successful stream-worker completions |
| `StreamWorkerSkippedCount` | `stream worker skipped:` | Workers that exceeded `processingTimeLimit`: alarm on a sustained surge |
| `ResultsWriterCompleteCount` | `results writer complete:` | Result-write throughput |
| `LaunchFailedCount` | `could not launch pipeline` | Pipeline configuration or override mismatch: alarm on any value above 0 |
| `BloomBlobsScanned` | `scan complete:` (JSON `$.fields.scanned`) | Denominator of the bloom hit rate |
| `BloomBlobsMatched` | `scan complete:` (JSON `$.fields.matched`) | Bloom hit rate, as `(matched / scanned) * 100` |
| `StackOverflowCount` | `StackOverflowError` | Alarm on any value above 0 |

Reference the metrics in your own alarms via the module outputs:

```hcl
resource "aws_cloudwatch_metric_alarm" "retriever_stack_overflow" {
  alarm_name          = "retriever-stack-overflow"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  threshold           = 0
  period              = 60
  statistic           = "Sum"
  metric_name         = module.tenx_retriever.observability_metric_names.stack_overflow
  namespace           = module.tenx_retriever.observability_metric_namespace
  treat_missing_data  = "notBreaching"
  alarm_actions       = [var.oncall_sns_topic_arn]
}
```

### Bring Your Own Log Group

For a log group managed elsewhere, set `create_query_log_group = false`. Pass the log group resource in `metric_filter_dependencies`, so Terraform creates it before the metric filters:

```hcl
resource "aws_cloudwatch_log_group" "retriever_query" {
  name              = "/tenx/prod/retriever/query"
  retention_in_days = 14
  tags              = local.our_tags
}

module "tenx_retriever" {
  source  = "log-10x/tenx-retriever/aws"
  version = "~> 0.9"

  # ... other config ...

  tenx_retriever_query_log_group_name = aws_cloudwatch_log_group.retriever_query.name
  create_query_log_group              = false
  metric_filter_dependencies          = [aws_cloudwatch_log_group.retriever_query]
}
```

## Troubleshooting

### Pods Cannot Access S3/SQS

**Symptoms**: Pods fail with AWS authentication errors

**Possible Causes**:
1. OIDC provider not configured on EKS cluster
2. Service account annotation missing or incorrect
3. IAM role trust policy doesn't match service account

**Solutions**:
```bash
# Verify OIDC provider exists
aws eks describe-cluster --name <cluster-name> --query "cluster.identity.oidc.issuer"

# Verify service account annotation
kubectl get sa <service-account-name> -n <namespace> -o yaml

# Check pod has correct service account
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.spec.serviceAccountName}'

# Check AWS credentials are injected
kubectl exec <pod-name> -n <namespace> -- env | grep AWS
```

### Helm Release Fails to Deploy

**Symptoms**: `terraform apply` fails during Helm release creation

**Possible Causes**:
1. Insufficient permissions to create Kubernetes resources
2. Invalid Helm values
3. Chart version doesn't exist

**Solutions**:
```bash
# Verify AWS credentials can access cluster
aws eks update-kubeconfig --name <cluster-name>
kubectl auth can-i create deployments -n <namespace>

# Test Helm chart locally
helm repo add log10x https://log-10x.github.io/helm-charts
helm repo update
helm search repo log10x/retriever-10x --versions

# Validate custom values file
helm template test log10x/retriever-10x -f <your-values-file>
```

### Resource Name Conflicts

**Symptoms**: Terraform fails with "already exists" errors

**Possible Causes**:
1. Resources from previous deployment not cleaned up
2. Multiple modules deploying to same cluster without unique names

**Solutions**:
```hcl
# Use unique resource names per deployment
module "tenx_retriever" {
  source = "..."

  helm_release_name                      = "tenx-retriever-prod"
  iam_role_name                          = "prod-tenx-retriever-irsa"
  service_account_name                   = "tenx-retriever-prod"
  tenx_retriever_index_queue_name         = "prod-index-queue"
  tenx_retriever_query_queue_name         = "prod-query-queue"
  tenx_retriever_subquery_queue_name      = "prod-subquery-queue"
  tenx_retriever_stream_queue_name        = "prod-stream-queue"
}
```

### OIDC Provider ARN Not Found

**Symptoms**: IAM role creation fails with "invalid principal" error

**Possible Causes**:
1. EKS cluster doesn't have OIDC provider configured
2. OIDC provider was deleted

**Solutions**:
```bash
# Check if OIDC provider exists
aws iam list-open-id-connect-providers

# Create OIDC provider for cluster
eksctl utils associate-iam-oidc-provider --cluster <cluster-name> --approve
```

## Examples

- [Basic](examples/basic/): minimal configuration with defaults
- [Production](examples/production/): separate clusters with autoscaling

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

## Support

For issues and questions:
- GitHub Issues: https://github.com/log-10x/terraform-aws-tenx-retriever/issues
- Documentation: https://doc.log10x.com
