# 📘 Lesson 13: Best Practices

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Project structure](#project-structure)
- [Naming conventions](#naming-conventions)
- [Secrets management](#secrets-management)
- [Code organization](#code-organization)
- [Versioning and pinning](#versioning-and-pinning)
- [Security](#security)
- [Team collaboration](#team-collaboration)
- [Testing](#testing)
- [Performance](#performance)
- [Production checklist](#production-checklist)

---

## Project structure

### Small project

```
project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
├── terraform.tfvars
├── terraform.tfvars.example
├── .gitignore
└── README.md
```

### Medium project (multi-environment)

```
project/
├── modules/
│   ├── networking/
│   ├── compute/
│   └── database/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── .gitignore
└── README.md
```

### Large project (enterprise)

```
infrastructure/
├── modules/                  # Reusable modules
├── live/                     # Deployed configurations
│   ├── shared/               # Shared resources
│   ├── dev/
│   ├── staging/
│   └── prod/
│       ├── eu-west-1/
│       └── us-east-1/
├── scripts/
├── docs/
├── .github/workflows/
├── Makefile
└── README.md
```

---

## Naming conventions

### Resources

```hcl
# ✅ Good: snake_case, descriptive, singular
resource "aws_instance" "web_server" { }
resource "google_storage_bucket" "application_data" { }

# ❌ Bad: camelCase, generic, abbreviations
resource "aws_instance" "webServer" { }
resource "google_storage_bucket" "bucket1" { }
```

### Variables

```hcl
# ✅ Good: descriptive, with type and description
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

# ❌ Bad: no description, generic names
variable "x" { }
```

### Cloud resource names

```hcl
# Pattern: {project}-{environment}-{component}
locals {
  name_prefix = "${var.project}-${var.environment}"
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs"
  # Result: "my-app-prod-logs"
}
```

### Files

```
main.tf          # Main resources
variables.tf     # Variable declarations
outputs.tf       # Outputs
providers.tf     # Providers and backend
versions.tf      # Required versions
locals.tf        # Local values
data.tf          # Data sources
```

---

## Secrets management

### ❌ NEVER do this

```hcl
variable "db_password" {
  default = "MySecretPassword123!"  # ❌ NEVER!
}

provider "aws" {
  access_key = "AKIAIOSFODNN7EXAMPLE"   # ❌ NEVER!
  secret_key = "wJalrXUtnFEMI/K7MDENG"  # ❌ NEVER!
}
```

### ✅ Secure options

#### 1. Environment variables

```bash
export TF_VAR_db_password="secure-value"
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
```

#### 2. Secret managers

```hcl
# GCP Secret Manager
data "google_secret_manager_secret_version" "db_password" {
  secret = "database-password"
}

# AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "prod/database/password"
}
```

#### 3. Non-versioned .tfvars files

```bash
# .gitignore
terraform.tfvars
*.auto.tfvars
```

#### 4. HashiCorp Vault

```hcl
data "vault_generic_secret" "database" {
  path = "secret/database/prod"
}
```

---

## Code organization

### Separate providers from resources

```hcl
# providers.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" { ... }
}

provider "aws" {
  region = var.aws_region
  default_tags {
    tags = local.common_tags
  }
}
```

### Use locals for complex logic

```hcl
# locals.tf
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
  name_prefix = "${var.project_name}-${var.environment}"
}
```

---

## Versioning and pinning

### Terraform version

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
}
```

### Provider versions

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.30"  # Allows patches, blocks major/minor
    }
  }
}
```

### Module versions

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"  # Exact version
}
```

### Lock file

```bash
# Always commit .terraform.lock.hcl
git add .terraform.lock.hcl
```

---

## Security

### Least privilege principle

```hcl
# ✅ Specific permissions
resource "aws_iam_role_policy" "app" {
  policy = jsonencode({
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject", "s3:PutObject"]
      Resource = ["${aws_s3_bucket.data.arn}/*"]
    }]
  })
}

# ❌ Over-permissive
# Action = ["*"], Resource = ["*"]
```

### Encryption by default

```hcl
# S3
resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}
```

### Block public access

```hcl
resource "aws_s3_bucket_public_access_block" "data" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### Security scanning tools

```bash
tfsec .        # Security scanning
checkov -d .   # Compliance scanning
terrascan scan # Policy as Code
trivy config . # Vulnerability scanning
```

---

## Team collaboration

### Pre-commit hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.83.5
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_docs
      - id: terraform_tfsec
```

### Code review checklist

- [ ] `terraform plan` has no unexpected changes?
- [ ] Sensitive variables marked as `sensitive = true`?
- [ ] Providers and modules with pinned versions?
- [ ] Descriptive resource names?
- [ ] Documented outputs?
- [ ] Tests updated?

### Makefile for teams

```makefile
.PHONY: init plan apply destroy fmt validate lint

ENV ?= dev

init:
	cd environments/$(ENV) && terraform init

plan:
	cd environments/$(ENV) && terraform plan -out=tfplan

apply:
	cd environments/$(ENV) && terraform apply tfplan

fmt:
	terraform fmt -recursive

lint:
	tflint --recursive
	tfsec .
```

---

## Testing

### terraform validate

```bash
terraform validate
```

### terraform plan as test

```bash
terraform plan -detailed-exitcode
# Exit 0: No changes | Exit 1: Error | Exit 2: Changes present
```

### terraform test (Terraform 1.6+)

```hcl
# tests/bucket.tftest.hcl
run "create_bucket" {
  command = apply

  assert {
    condition     = aws_s3_bucket.main.bucket != ""
    error_message = "Bucket name should not be empty"
  }
}
```

---

## Performance

### Parallelism

```bash
terraform apply -parallelism=20    # Increase (default: 10)
terraform apply -parallelism=5     # Decrease if rate limited
```

### Targets for partial apply

```bash
terraform apply -target=aws_instance.web
terraform apply -target=module.networking
```

### Split large states

```
# Instead of a monolith with 500 resources:
networking/    → 20 resources
compute/       → 30 resources
database/      → 10 resources
monitoring/    → 15 resources
```

---

## Production checklist

- [ ] **State**: Remote backend with encryption and locking
- [ ] **Versions**: Terraform, providers, and modules pinned
- [ ] **Security**: No secrets in code, least privilege
- [ ] **Validation**: `terraform validate` + linters passing
- [ ] **Plan**: Reviewed by at least one person
- [ ] **Backup**: State with versioning enabled
- [ ] **Recovery**: Rollback plan documented
- [ ] **Monitoring**: Alerts configured
- [ ] **Documentation**: README updated
- [ ] **CI/CD**: Pipeline configured and tested
- [ ] **Tags**: All resources tagged
- [ ] **prevent_destroy**: Critical resources protected

### lifecycle for critical resources

```hcl
resource "aws_db_instance" "production" {
  lifecycle {
    prevent_destroy = true
  }
}
```

---

## 📚 Additional resources

- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Google Cloud Terraform Best Practices](https://cloud.google.com/docs/terraform/best-practices-for-terraform)
- [AWS Terraform Best Practices](https://aws-ia.github.io/standards-terraform/)
- [tfsec](https://aquasecurity.github.io/tfsec/)
- [Terratest](https://terratest.gruntwork.io/)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Resource Import](../12-import/README_EN.md) | [CI/CD with Terraform →](../14-cicd/README_EN.md) |
