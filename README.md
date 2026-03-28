# Maternai — Terraform (AWS EKS)

Infrastructure as code for an **Amazon EKS** cluster on **AWS**, split into a control plane (cluster), data plane network (VPC), and worker nodes (managed node group).

## Architecture

| Module   | Path                   | Purpose                                  |
| -------- | ---------------------- | ---------------------------------------- |
| Cluster  | `control-plane/`       | EKS control plane, IAM for the cluster   |
| Network  | `data-plane/network/`  | VPC, subnets, security groups            |
| Nodes    | `data-plane/nodes/`    | EKS managed node group and worker IAM    |

Root `main.tf` wires these modules together: the VPC module receives the cluster security group from the control plane; nodes use the cluster name and private subnets.

## Requirements

- [Terraform](https://www.terraform.io/downloads) ≥ 1.x (use a version your team standardizes on)
- [AWS CLI](https://aws.amazon.com/cli/) configured with credentials
- An AWS profile (this project defaults to profile `default` in `eu-west-1`)

## Provider

- **AWS** — region `eu-west-1` (see `main.tf`)
- Provider versions are pinned in `.terraform.lock.hcl` (e.g. `hashicorp/aws` 6.x)

## Usage

From the repository root:

```bash
terraform init
terraform plan
terraform apply
```

Change the AWS `profile` in `main.tf` if you do not use `default`.

## Configuration highlights

- **EKS**: Cluster name and Kubernetes version are defined in `control-plane/variables.tf` (defaults include `public-endpoint-cluster` and version `1.31`).
- **API endpoint**: Public access is enabled on the cluster (`control-plane/eks.tf`).
- **Workers**: Managed node group with `ON_DEMAND` capacity; scaling and instance types come from `data-plane/nodes/variables.tf`.

## Kubernetes manifests

Example workload: `pods/blueapp.yml` — sample `Pod` using image `cloudmanly/eks:blueapp` on port `8080`. Apply with `kubectl` after your kubeconfig targets this cluster.

## Project layout

```
.
├── main.tf                 # Root module composition
├── control-plane/          # EKS cluster + cluster IAM
├── data-plane/
│   ├── network/            # VPC, subnets, security groups
│   └── nodes/              # Node group + worker IAM
└── pods/                   # Example Kubernetes resources
```

## Security and operations

- Prefer **remote state** (for example S3 with DynamoDB locking) for shared environments; do not commit state files that contain secrets.
- Review IAM policies under `control-plane/` and `data-plane/nodes/` before production use.
- EKS public API endpoint access is a deliberate tradeoff; adjust `vpc_config` in `control-plane/eks.tf` for private-only access if your security model requires it.

## License

Unspecified — add a `LICENSE` file at the repository root if you distribute this code.
