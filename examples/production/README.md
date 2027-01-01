# Production Example

Deploys the Log10x Retriever to an existing EKS cluster with:

- Separate clusters for the index, query and stream roles
- Horizontal pod autoscaling on CPU use
- Resource limits set for each workload
- Pod anti-affinity for high availability
- Your existing S3 buckets

## Architecture

### Indexer Cluster
- 2-5 replicas (autoscaled)
- 4-8 GB memory per pod
- Lower parallelism (indexing is resource-intensive)
- Can be deployed on dedicated nodes

### Query Handler Cluster
- 3-10 replicas (autoscaled)
- 2-4 GB memory per pod
- Higher parallelism for concurrent queries
- Optimized for throughput

### Stream Worker Cluster
- 5-15 replicas (autoscaled)
- 2-4 GB memory per pod
- Spread across availability zones
- Balanced parallelism for stream execution

## Prerequisites

1. Existing EKS cluster with OIDC provider
2. Existing S3 buckets for source logs and indexed results
3. Kubernetes namespace (or set `create_namespace = true` in main.tf)

## Usage

1. Create a `terraform.tfvars` file:

```hcl
eks_cluster_name     = "production-eks-cluster"
tenx_api_key         = "your-api-key-here"
namespace            = "tenx-retriever"
source_bucket_name   = "prod-logs-source"
results_bucket_name  = "prod-logs-indexed"
```

2. Initialize and apply:

```bash
terraform init
terraform apply
```

## Customize

All application settings are in [`values.yaml`](./values.yaml).

### Configuration from Git

Add these keys to `values.yaml` to fetch pipeline configuration and compiled symbols from Git repositories:

```yaml
config:
  git:
    enabled: true
    url: "https://github.com/your-org/tenx-config.git"
symbols:
  git:
    enabled: true
    url: "https://github.com/your-org/tenx-symbols.git"
```

### Node Affinity

Uncomment `nodeSelector` sections to pin specific clusters to dedicated node pools:

```yaml
clusters:
  - name: indexer
    nodeSelector:
      workload-type: index
```

This requires node pools with matching labels.

### Autoscaling

Adjust autoscaling parameters based on your workload:

```yaml
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 75
```

See the [retriever-10x chart documentation](https://github.com/log-10x/helm-charts/tree/main/charts/retriever) for all available configuration options.
