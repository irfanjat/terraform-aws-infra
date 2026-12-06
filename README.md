# terraform-aws-infra

Terraform configuration for a small multi-tier AWS stack built from reusable modules. The root module wires together a VPC, public/private subnets, an internet-facing ALB, an EC2 Auto Scaling Group, and a PostgreSQL RDS instance.

## Overview

- **Status:** Terraform code in this repository; no live deployment claims are made here.
- **Entry point:** root `main.tf` composes the `vpc`, `security_groups`, `alb`, `ec2`, and `rds` modules.
- **Traffic path:** Internet -> ALB (HTTP :80) -> EC2 instances in public subnets -> RDS PostgreSQL in private subnets.
- **State:** configured for an S3 backend (`backend "s3" {}`) with DynamoDB locking; supply backend settings at `terraform init` time.

## Architecture

```mermaid
flowchart TB
  Internet((Internet)) --> ALB[Application Load Balancer\nHTTP :80 / public subnets]
  subgraph VPC[VPC 10.0.0.0/16]
    subgraph Public[Public subnets - 2 AZs]
      ALB --> TG[Target Group / health check /]
      TG --> ASG[Auto Scaling Group\n1-3 EC2 instances (Amazon Linux 2023 + httpd)]
    end
    subgraph Private[Private subnets - 2 AZs]
      ASG --> RDS[(RDS PostgreSQL 15\nprivate, not publicly accessible)]
    end
    IGW[Internet Gateway] --- Public
  end
```

## Tech stack

- Terraform `>= 1.0` with AWS provider `~> 5.0`
- AWS VPC, subnets, route tables, Internet Gateway
- Application Load Balancer + target group + listener
- EC2 launch template + Auto Scaling Group + CPU scaling policy/CloudWatch alarm
- RDS PostgreSQL (`db.t3.micro` default, encrypted storage)

## Repository structure

```text
.
├── main.tf                 # Root module wiring
├── variables.tf            # Input variables
├── outputs.tf              # Stack outputs
├── versions.tf             # Terraform/provider versions + S3 backend stub
├── backend.hcl.example     # Example backend config (no real account/bucket)
├── terraform.tfvars.example # Example variable values (no secrets)
└── modules/
    ├── vpc/                # VPC, public/private subnets, IGW, route tables
    ├── security_groups/    # ALB/EC2/RDS security groups
    ├── alb/                # ALB, target group, HTTP listener
    ├── ec2/                # AMI lookup, launch template, ASG, scaling policy
    └── rds/                # DB subnet group, PostgreSQL instance
```

## Prerequisites

- Terraform >= 1.0
- AWS CLI configured with credentials that can create the resources in this stack
- An S3 bucket and DynamoDB table for remote state/locking (or adjust the backend)

Required AWS credentials (do not commit them): `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_REGION`/profile configuration as appropriate.

## Deploy / run

1. Create backend resources (example; use your own names/region):

```bash
aws s3api create-bucket --bucket <your-state-bucket> --region us-east-1
aws s3api put-bucket-versioning --bucket <your-state-bucket> --versioning-configuration Status=Enabled
aws dynamodb create-table \
  --table-name <your-lock-table> \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

2. Configure variables and backend:

```bash
cp terraform.tfvars.example terraform.tfvars
cp backend.hcl.example backend.hcl
# Edit terraform.tfvars (set db_password) and backend.hcl with your backend values
```

3. Initialize, review, and apply:

```bash
terraform init -backend-config=backend.hcl
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply
```

4. Get the app endpoint:

```bash
terraform output alb_dns_name
curl http://$(terraform output -raw alb_dns_name)
```

## Inputs and outputs

Key inputs (see `variables.tf` / `terraform.tfvars.example`): `aws_region`, `project_name`, VPC/subnet CIDRs, AZs, `instance_type` (default `t2.micro`), ASG sizes, and RDS settings including required sensitive `db_password`.

Outputs (`outputs.tf`): `vpc_id`, `public_subnet_ids`, `private_subnet_ids`, `alb_dns_name`, `asg_name`, `db_endpoint`, `db_name`.

## Verification / testing

- Static checks (no AWS changes): `terraform fmt -check -recursive` and `terraform validate` (after `terraform init`).
- Runtime check (after apply): `curl` the `alb_dns_name` output; the EC2 user data serves a simple Apache `Hello from ...` page.
- No automated test suite is included in this repository.

## Operational notes / limitations

- **Costs:** ALB, EC2, RDS, CloudWatch, S3, and DynamoDB can incur charges. Run `terraform destroy` when finished.
- **Security:** RDS is private and not publicly accessible; EC2 only accepts HTTP from the ALB SG; RDS only accepts PostgreSQL from the EC2 SG. The ALB listener is HTTP (no TLS) and EC2 instances are in public subnets with public IPs as coded.
- **State/secrets:** do not commit `terraform.tfvars`, `backend.hcl`, `.terraform/`, or state files (`.gitignore` covers these). The backend is intentionally partial to avoid hardcoding account-specific values.
- **Area to verify before production use:** the root default `instance_type` is `t2.micro` while the example uses `t3.micro`; the RDS engine version is pinned in code (`15.7`) and may need updating for your region.

## Cleanup

```bash
terraform destroy
```
