# 📘 Lesson 10: Workspaces

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What are Workspaces?](#what-are-workspaces)
- [Default workspace](#default-workspace)
- [Workspace commands](#workspace-commands)
- [Using workspaces in configurations](#using-workspaces-in-configurations)
- [Workspaces with remote backends](#workspaces-with-remote-backends)
- [Workspaces vs separate directories](#workspaces-vs-separate-directories)
- [Usage patterns](#usage-patterns)
- [Best practices](#best-practices)
- [Practical examples](#practical-examples)
- [Exercises](#exercises)

---

## What are Workspaces?

**Workspaces** allow managing multiple states from the same Terraform configuration. They're useful for:

- ✅ Managing multiple environments (dev, staging, prod)
- ✅ Creating parallel infrastructure instances
- ✅ Testing changes without affecting production
- ✅ Maintaining a single codebase

### Conceptual diagram

```
┌─────────────────────────────────────────────────────────────┐
│                  SAME CONFIGURATION (.tf)                    │
│                                                              │
│  resource "aws_instance" "server" {                          │
│    instance_type = var.instance_type                         │
│    tags = { Environment = terraform.workspace }              │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │   dev    │   │ staging  │   │   prod   │
        │ workspace│   │ workspace│   │ workspace│
        └────┬─────┘   └────┬─────┘   └────┬─────┘
             │              │              │
             ▼              ▼              ▼
      ┌──────────┐   ┌──────────┐   ┌──────────┐
      │ dev.state│   │staging.  │   │prod.state│
      │          │   │  state   │   │          │
      └──────────┘   └──────────┘   └──────────┘
             │              │              │
             ▼              ▼              ▼
      ┌──────────┐   ┌──────────┐   ┌──────────┐
      │ Infra    │   │ Infra    │   │ Infra    │
      │ Dev      │   │ Staging  │   │ Prod     │
      └──────────┘   └──────────┘   └──────────┘
```

---

## Default workspace

Terraform always has a workspace called `default`:

```bash
$ terraform workspace list
* default
```

The asterisk (*) indicates the active workspace.

---

## Workspace commands

### List workspaces

```bash
terraform workspace list
```

**Output:**
```
  default
* dev
  staging
  prod
```

### Create workspace

```bash
# Create and switch to new workspace
terraform workspace new dev

# Output:
# Created and switched to workspace "dev"!
```

### Select workspace

```bash
terraform workspace select prod

# Output:
# Switched to workspace "prod".
```

### Show current workspace

```bash
terraform workspace show

# Output:
# dev
```

### Delete workspace

```bash
# First switch to another workspace
terraform workspace select default

# Delete workspace (must be empty or use -force)
terraform workspace delete dev

# With existing resources
terraform workspace delete -force dev
```

### Command summary

| Command | Description |
|---------|-------------|
| `terraform workspace list` | List all workspaces |
| `terraform workspace new NAME` | Create new workspace |
| `terraform workspace select NAME` | Switch to workspace |
| `terraform workspace show` | Show current workspace |
| `terraform workspace delete NAME` | Delete workspace |

---

## Using workspaces in configurations

### terraform.workspace variable

The `terraform.workspace` variable contains the current workspace name:

```hcl
# Use in tags
resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type

  tags = {
    Name        = "server-${terraform.workspace}"
    Environment = terraform.workspace
  }
}
```

### Conditionals based on workspace

```hcl
locals {
  # Per-environment configuration
  env_config = {
    dev = {
      instance_type = "t3.micro"
      instance_count = 1
      enable_monitoring = false
    }
    staging = {
      instance_type = "t3.small"
      instance_count = 2
      enable_monitoring = true
    }
    prod = {
      instance_type = "m5.large"
      instance_count = 3
      enable_monitoring = true
    }
  }

  # Get current workspace configuration
  config = local.env_config[terraform.workspace]
}

resource "aws_instance" "server" {
  count         = local.config.instance_count
  ami           = data.aws_ami.amazon_linux.id
  instance_type = local.config.instance_type
  monitoring    = local.config.enable_monitoring

  tags = {
    Name        = "server-${terraform.workspace}-${count.index}"
    Environment = terraform.workspace
  }
}
```

### Unique resource names

```hcl
# Bucket with unique name per workspace
resource "aws_s3_bucket" "data" {
  bucket = "my-company-${terraform.workspace}-data"

  tags = {
    Environment = terraform.workspace
  }
}

# GCS
resource "google_storage_bucket" "data" {
  name     = "my-project-${terraform.workspace}-data"
  location = "EU"

  labels = {
    environment = terraform.workspace
  }
}
```

### Validate allowed workspaces

```hcl
locals {
  allowed_workspaces = ["dev", "staging", "prod"]
  
  # Fail if workspace not in list
  validate_workspace = (
    contains(local.allowed_workspaces, terraform.workspace)
    ? true
    : tobool("ERROR: Workspace '${terraform.workspace}' not allowed. Use: ${join(", ", local.allowed_workspaces)}")
  )
}
```

---

## Workspaces with remote backends

### S3 Backend

With S3, each workspace has its own state file:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "project/terraform.tfstate"
    region = "eu-west-1"
    
    # Prefix for workspaces
    workspace_key_prefix = "workspaces"
  }
}
```

**Resulting structure:**
```
my-terraform-state/
├── project/terraform.tfstate              # workspace "default"
└── workspaces/
    ├── dev/project/terraform.tfstate      # workspace "dev"
    ├── staging/project/terraform.tfstate  # workspace "staging"
    └── prod/project/terraform.tfstate     # workspace "prod"
```

### GCS Backend

```hcl
terraform {
  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "project"
  }
}
```

**Resulting structure:**
```
my-terraform-state/
└── project/
    ├── default.tfstate    # workspace "default"
    ├── dev.tfstate        # workspace "dev"
    ├── staging.tfstate    # workspace "staging"
    └── prod.tfstate       # workspace "prod"
```

---

## Workspaces vs separate directories

### Option 1: Workspaces

```
project/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars   # Common values
```

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
terraform apply
```

**Advantages:**
- ✅ Single codebase
- ✅ Easy to maintain
- ✅ Less duplication

**Disadvantages:**
- ❌ All configurations must be parameterizable
- ❌ Risk of applying to wrong workspace
- ❌ Difficult if dev and prod are very different

### Option 2: Separate directories

```
infrastructure/
├── modules/
│   └── web-server/
│       ├── main.tf
│       └── variables.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
```

**Advantages:**
- ✅ Complete isolation
- ✅ Environment-specific configurations
- ✅ Hard to make environment mistakes

**Disadvantages:**
- ❌ More code duplication
- ❌ More maintenance
- ❌ Changes must be replicated

### Recommendation

| Scenario | Recommendation |
|----------|----------------|
| Nearly identical environments | Workspaces |
| Very different environments | Separate directories |
| Small team | Workspaces |
| Multiple teams | Separate directories |
| Rapid development | Workspaces |
| High security/compliance | Separate directories |

---

## Usage patterns

### Pattern 1: Development environments

```hcl
# variables.tf
variable "instance_types" {
  default = {
    default = "t3.micro"
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "m5.large"
  }
}

# main.tf
resource "aws_instance" "app" {
  instance_type = lookup(var.instance_types, terraform.workspace, "t3.micro")
  
  tags = {
    Name = "app-${terraform.workspace}"
  }
}
```

### Pattern 2: Feature branches

```bash
# Create workspace for feature
terraform workspace new feature-login

# Develop and test
terraform apply

# When done, cleanup
terraform destroy
terraform workspace select default
terraform workspace delete feature-login
```

### Pattern 3: Multi-region

```hcl
variable "regions" {
  default = {
    eu      = "eu-west-1"
    us      = "us-east-1"
    asia    = "ap-southeast-1"
  }
}

locals {
  region = lookup(var.regions, terraform.workspace, "eu-west-1")
}

provider "aws" {
  region = local.region
}
```

```bash
terraform workspace new eu
terraform workspace new us
terraform workspace new asia
```

### Pattern 4: Multi-tenant (SaaS)

```hcl
variable "clients" {
  default = {
    client-a = {
      domain = "clienta.example.com"
      tier   = "enterprise"
    }
    client-b = {
      domain = "clientb.example.com"
      tier   = "basic"
    }
  }
}

locals {
  client_config = var.clients[terraform.workspace]
}

resource "aws_route53_record" "app" {
  name = local.client_config.domain
  # ...
}
```

---

## Best practices

### 1. Name workspaces clearly

```bash
# ✅ Good
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# ❌ Bad
terraform workspace new 1
terraform workspace new test123
```

### 2. Use workspace in resource names

```hcl
# ✅ Good
resource "aws_s3_bucket" "data" {
  bucket = "company-${terraform.workspace}-data"
}

# ❌ Bad (conflict between workspaces)
resource "aws_s3_bucket" "data" {
  bucket = "company-data"
}
```

### 3. Validate workspace before applying

```hcl
# Prevent execution in wrong workspace
locals {
  is_prod = terraform.workspace == "prod"
}

resource "aws_instance" "server" {
  # Request additional confirmation for production
  count = local.is_prod ? var.prod_instance_count : var.default_instance_count
}
```

### 4. Document available workspaces

```markdown
# README.md

## Workspaces

| Workspace | Description | Region |
|-----------|-------------|--------|
| dev | Development | eu-west-1 |
| staging | Pre-production | eu-west-1 |
| prod | Production | eu-west-1 |
```

### 5. Configure CI/CD with workspaces

```yaml
# .github/workflows/terraform.yml
jobs:
  deploy-dev:
    steps:
      - run: terraform workspace select dev
      - run: terraform apply -auto-approve

  deploy-prod:
    needs: deploy-dev
    steps:
      - run: terraform workspace select prod
      - run: terraform apply  # No -auto-approve for production
```

### 6. Avoid using "default" workspace

```hcl
# Fail if using default
locals {
  check_workspace = (
    terraform.workspace != "default"
    ? true
    : tobool("ERROR: Don't use 'default' workspace. Create a specific one.")
  )
}
```

---

## Practical examples

### Example 1: Multi-environment infrastructure

```hcl
# variables.tf
variable "config" {
  default = {
    dev = {
      vpc_cidr        = "10.0.0.0/16"
      instance_type   = "t3.micro"
      instance_count  = 1
      db_instance     = "db.t3.micro"
      enable_backup   = false
    }
    staging = {
      vpc_cidr        = "10.1.0.0/16"
      instance_type   = "t3.small"
      instance_count  = 2
      db_instance     = "db.t3.small"
      enable_backup   = true
    }
    prod = {
      vpc_cidr        = "10.2.0.0/16"
      instance_type   = "m5.large"
      instance_count  = 3
      db_instance     = "db.m5.large"
      enable_backup   = true
    }
  }
}

locals {
  env = var.config[terraform.workspace]
}

# main.tf
resource "aws_vpc" "main" {
  cidr_block = local.env.vpc_cidr

  tags = {
    Name        = "vpc-${terraform.workspace}"
    Environment = terraform.workspace
  }
}

resource "aws_instance" "app" {
  count         = local.env.instance_count
  instance_type = local.env.instance_type
  subnet_id     = aws_subnet.private[count.index % length(aws_subnet.private)].id

  tags = {
    Name        = "app-${terraform.workspace}-${count.index}"
    Environment = terraform.workspace
  }
}

resource "aws_db_instance" "main" {
  identifier     = "db-${terraform.workspace}"
  instance_class = local.env.db_instance
  
  backup_retention_period = local.env.enable_backup ? 7 : 0

  tags = {
    Environment = terraform.workspace
  }
}
```

### Example 2: Deployment script

```bash
#!/bin/bash
# deploy.sh

ENVIRONMENT=$1

if [ -z "$ENVIRONMENT" ]; then
  echo "Usage: ./deploy.sh <environment>"
  echo "Environments: dev, staging, prod"
  exit 1
fi

# Validate environment
if [[ ! "$ENVIRONMENT" =~ ^(dev|staging|prod)$ ]]; then
  echo "Error: Environment must be dev, staging or prod"
  exit 1
fi

# Select workspace
terraform workspace select $ENVIRONMENT || terraform workspace new $ENVIRONMENT

# Plan
echo "=== PLAN for $ENVIRONMENT ==="
terraform plan -out=tfplan

# Ask confirmation for prod
if [ "$ENVIRONMENT" == "prod" ]; then
  read -p "Apply to PRODUCTION? (yes/no): " CONFIRM
  if [ "$CONFIRM" != "yes" ]; then
    echo "Cancelled"
    exit 0
  fi
fi

# Apply
terraform apply tfplan
```

---

## Exercises

### Exercise 1: Create basic workspaces

1. Create three workspaces: dev, staging, prod
2. In each one, create an S3 bucket with unique name per workspace
3. List workspaces and verify

<details>
<summary>View solution</summary>

```hcl
# main.tf
resource "aws_s3_bucket" "data" {
  bucket = "my-company-${terraform.workspace}-exercise"

  tags = {
    Environment = terraform.workspace
    Exercise    = "workspaces-01"
  }
}

output "bucket_name" {
  value = aws_s3_bucket.data.id
}
```

```bash
# Create workspaces
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Deploy to each one
for ws in dev staging prod; do
  terraform workspace select $ws
  terraform apply -auto-approve
done

# List
terraform workspace list
```

</details>

### Exercise 2: Conditional configuration

Create a configuration where:
- In dev: 1 t3.micro instance
- In staging: 2 t3.small instances
- In prod: 3 m5.large instances

<details>
<summary>View solution</summary>

```hcl
locals {
  config = {
    dev = {
      count = 1
      type  = "t3.micro"
    }
    staging = {
      count = 2
      type  = "t3.small"
    }
    prod = {
      count = 3
      type  = "m5.large"
    }
  }

  current = local.config[terraform.workspace]
}

resource "aws_instance" "app" {
  count         = local.current.count
  instance_type = local.current.type
  ami           = data.aws_ami.amazon_linux.id

  tags = {
    Name        = "app-${terraform.workspace}-${count.index}"
    Environment = terraform.workspace
  }
}
```

</details>

---

## 📚 Additional resources

- [Workspaces - Official Documentation](https://www.terraform.io/language/state/workspaces)
- [terraform.workspace](https://www.terraform.io/language/state/workspaces#current-workspace-interpolation)
- [When to use workspaces](https://www.terraform.io/language/state/workspaces#when-to-use-multiple-workspaces)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Remote Backends](../09-backends-remotos/README_EN.md) | [Provisioners →](../11-provisioners/README_EN.md) |
