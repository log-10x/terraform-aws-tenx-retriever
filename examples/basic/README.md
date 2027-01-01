# Basic Example

Deploys the Log10x Retriever to an existing EKS cluster with minimal settings.

## Architecture

- Single all-in-one cluster handling all roles (index, query, stream)
- 1 replica (no autoscaling)
- Basic resource limits suitable for development

## Usage

1. Create a `terraform.tfvars` file:

```hcl
eks_cluster_name = "my-eks-cluster"
tenx_api_key     = "your-api-key-here"
```

2. Initialize and apply:

```bash
terraform init
terraform apply
```

## Customize

Edit [`values.yaml`](./values.yaml) to change replicas, resources, stream limits and health probes.

See the [retriever-10x chart documentation](https://github.com/log-10x/helm-charts/tree/main/charts/retriever) for all available configuration options.
