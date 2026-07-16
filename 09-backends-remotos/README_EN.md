# 📘 Lesson 09: Remote Backends

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What are backends?](#what-are-backends)
- [Local vs remote backend](#local-vs-remote-backend)
- [Configure GCS backend](#configure-gcs-backend)
- [Configure S3 backend](#configure-s3-backend)
- [State locking](#state-locking)
- [Migrate state between backends](#migrate-state-between-backends)
- [Partial configuration](#partial-configuration)
- [Best practices](#best-practices)
- [Practical exercises](#practical-exercises)

---

## What are backends?

A **backend** in Terraform defines where the state file is stored and how operations are executed.

### Backend functions

```
┌─────────────────────────────────────────────────────────────┐
│                      BACKEND                                 │
├─────────────────────────────────────────────────────────────┤
│  1. Store the state                                          │
│  2. State locking (prevent concurrent modifications)         │
│  3. Execute operations remotely (some backends)              │
└─────────────────────────────────────────────────────────────┘
```

### Available backends

| Backend | Provider | Locking | Description |
|---------|----------|---------|-------------|
| `local` | - | ❌ | Default, local file |
| `s3` | AWS | ✅ (DynamoDB) | Amazon S3 |
| `gcs` | GCP | ✅ | Google Cloud Storage |
| `azurerm` | Azure | ✅ | Azure Blob Storage |
| `remote` | HashiCorp | ✅ | Terraform Cloud/Enterprise |
| `http` | - | ❌ | HTTP endpoint |
| `consul` | HashiCorp | ✅ | HashiCorp Consul |

---

## Local vs remote backend

### Local backend (default)

```hcl
# By default, Terraform uses local backend
# State is saved in ./terraform.tfstate

terraform {
  # backend "local" is implicit
}
```

**Local backend problems:**

- ❌ No locking (corruption risk)
- ❌ No team collaboration
- ❌ No automatic backup
- ❌ Sensitive data on local disk

### Remote backend (recommended)

```hcl
terraform {
  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "project/environment"
  }
}
```

**Remote backend advantages:**

- ✅ Automatic state locking
- ✅ Team collaboration
- ✅ Versioning and backup
- ✅ Encryption
- ✅ Controlled access (IAM)

---

## Configure GCS backend

### Step 1: Create the bucket

```hcl
# bootstrap/main.tf
# This file runs once to create the state bucket

provider "google" {
  project = var.project_id
  region  = var.region
}

# Bucket for state
resource "google_storage_bucket" "terraform_state" {
  name          = "${var.project_id}-terraform-state"
  location      = "EU"
  force_destroy = false

  # Versioning mandatory for recovery
  versioning {
    enabled = true
  }

  # Encryption with Google-managed key
  encryption {
    default_kms_key_name = null  # Uses Google's default encryption
  }

  # Prevent accidental deletion
  lifecycle {
    prevent_destroy = true
  }

  # Lifecycle rules for old versions
  lifecycle_rule {
    condition {
      num_newer_versions = 5
    }
    action {
      type = "Delete"
    }
  }

  # Labels
  labels = {
    purpose    = "terraform-state"
    managed_by = "terraform"
  }
}

# IAM for bucket (optional but recommended)
resource "google_storage_bucket_iam_member" "terraform_state" {
  bucket = google_storage_bucket.terraform_state.name
  role   = "roles/storage.objectAdmin"
  member = "serviceAccount:${var.terraform_sa_email}"
}

output "bucket_name" {
  value = google_storage_bucket.terraform_state.name
}
```

### Step 2: Configure the backend

```hcl
# terraform.tf or backend.tf
terraform {
  required_version = ">= 1.0.0"

  backend "gcs" {
    bucket = "my-project-terraform-state"
    prefix = "production/infrastructure"
  }

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}
```

### Step 3: Initialize

```bash
# Initialize with new backend
terraform init

# If you already had a local state, Terraform will ask if you want to migrate
# Do you want to copy existing state to the new backend?
# Enter a value: yes
```

### Recommended prefix structure

```
bucket: my-project-terraform-state/
├── production/
│   ├── networking/default.tfstate
│   ├── compute/default.tfstate
│   └── database/default.tfstate
├── staging/
│   ├── networking/default.tfstate
│   └── compute/default.tfstate
└── development/
    └── full-stack/default.tfstate
```

---

## Configure S3 backend

### Step 1: Create infrastructure for state

```hcl
# bootstrap/main.tf
provider "aws" {
  region = var.region
}

# S3 bucket for state
resource "aws_s3_bucket" "terraform_state" {
  bucket = "${var.project_name}-terraform-state"

  tags = {
    Name       = "Terraform State"
    Purpose    = "terraform-state"
    ManagedBy  = "terraform"
  }
}

# Enable versioning
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Server-side encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# DynamoDB table for locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "${var.project_name}-terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = {
    Name      = "Terraform State Locks"
    Purpose   = "terraform-locking"
    ManagedBy = "terraform"
  }
}

output "s3_bucket_name" {
  value = aws_s3_bucket.terraform_state.id
}

output "dynamodb_table_name" {
  value = aws_dynamodb_table.terraform_locks.name
}
```

### Step 2: Configure the backend

```hcl
# terraform.tf or backend.tf
terraform {
  required_version = ">= 1.0.0"

  backend "s3" {
    bucket         = "my-project-terraform-state"
    key            = "production/infrastructure/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "my-project-terraform-locks"
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### Additional S3 backend options

```hcl
backend "s3" {
  bucket         = "my-state-bucket"
  key            = "path/to/terraform.tfstate"
  region         = "eu-west-1"
  
  # Encryption
  encrypt        = true
  kms_key_id     = "alias/terraform-state"  # Custom KMS key
  
  # Locking with DynamoDB
  dynamodb_table = "terraform-locks"
  
  # AWS profile (if not using default)
  profile        = "terraform-admin"
  
  # Assume role (for cross-account)
  role_arn       = "arn:aws:iam::123456789012:role/TerraformRole"
  
  # Workspace key prefix
  workspace_key_prefix = "workspaces"
}
```

---

## State locking

### What is state locking?

**State locking** prevents multiple processes from modifying state simultaneously.

```
Without locking:                With locking:
┌────────┐   ┌────────┐         ┌────────┐   ┌────────┐
│ User1  │   │ User2  │         │ User1  │   │ User2  │
└───┬────┘   └───┬────┘         └───┬────┘   └───┬────┘
    │            │                  │            │
    ▼            ▼                  ▼            │
   read        read                read          │
    │            │                  │            │
    ▼            ▼                  ▼            │
  modify      modify              LOCK           │ wait...
    │            │                  │            │
    ▼            ▼                  ▼            │
  write       write              modify          │
    │            │                  │            │
    └────────────┘                 write          │
          ↑                         │            │
      CONFLICT!                  UNLOCK ─────────▶ LOCK
                                                 │
                                                 ▼
                                              proceed
```

### GCS Locking (automatic)

GCS has built-in locking automatically. No additional configuration needed.

```hcl
backend "gcs" {
  bucket = "my-terraform-state"
  prefix = "project"
  # Locking is enabled automatically
}
```

### S3 Locking (requires DynamoDB)

```hcl
# DynamoDB table must exist
backend "s3" {
  bucket         = "my-terraform-state"
  key            = "terraform.tfstate"
  region         = "eu-west-1"
  dynamodb_table = "terraform-locks"  # Required for locking
}
```

### Force unlock

If a process fails and leaves the lock active:

```bash
# View lock information
terraform force-unlock LOCK_ID

# Example
terraform force-unlock "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

> ⚠️ **Warning**: Only use `force-unlock` if you're sure no other operation is in progress.

---

## Migrate state between backends

### From local to remote

```bash
# 1. Configure the new backend in terraform.tf
# backend "gcs" { ... }

# 2. Initialize with migration
terraform init -migrate-state

# Terraform will ask:
# Do you want to copy existing state to the new backend?
# Enter a value: yes
```

### From one remote to another

```bash
# 1. Pull current state
terraform state pull > backup.tfstate

# 2. Change backend configuration

# 3. Initialize with migration
terraform init -migrate-state

# Or if you prefer to do it manually:
terraform init -reconfigure
terraform state push backup.tfstate
```

### Without automatic migration

```bash
# If you just want to start fresh (lose previous state)
terraform init -reconfigure
```

---

## Partial configuration

**Partial configuration** allows you to not hardcode sensitive values in code.

### Using configuration files

```hcl
# backend.tf
terraform {
  backend "s3" {
    # These values will be provided during init
  }
}
```

```bash
# backend.hcl
bucket         = "my-state-bucket"
key            = "production/terraform.tfstate"
region         = "eu-west-1"
dynamodb_table = "terraform-locks"
encrypt        = true
```

```bash
# Initialize with configuration file
terraform init -backend-config=backend.hcl
```

### Using command line flags

```bash
terraform init \
  -backend-config="bucket=my-state-bucket" \
  -backend-config="key=production/terraform.tfstate" \
  -backend-config="region=eu-west-1" \
  -backend-config="dynamodb_table=terraform-locks" \
  -backend-config="encrypt=true"
```

### Using environment variables (GCS)

```bash
export GOOGLE_BACKEND_CREDENTIALS="/path/to/credentials.json"
terraform init
```

### Complete partial config example

**backend.tf**
```hcl
terraform {
  backend "s3" {
    # Only key is hardcoded, rest comes from backend config
    key = "infrastructure/terraform.tfstate"
  }
}
```

**environments/production.backend.hcl**
```hcl
bucket         = "production-terraform-state"
region         = "eu-west-1"
dynamodb_table = "production-terraform-locks"
encrypt        = true
```

**environments/staging.backend.hcl**
```hcl
bucket         = "staging-terraform-state"
region         = "eu-west-1"
dynamodb_table = "staging-terraform-locks"
encrypt        = true
```

```bash
# For production
terraform init -backend-config=environments/production.backend.hcl

# For staging
terraform init -backend-config=environments/staging.backend.hcl
```

---

## Best practices

### 1. Always use remote backend for production

```hcl
# ✅ Production
terraform {
  backend "gcs" {
    bucket = "prod-terraform-state"
    prefix = "production"
  }
}

# ❌ Only for local development
# backend "local" { }
```

### 2. Enable versioning on bucket

```hcl
# GCP
versioning {
  enabled = true
}

# AWS
resource "aws_s3_bucket_versioning" "state" {
  versioning_configuration {
    status = "Enabled"
  }
}
```

### 3. Enable encryption

```hcl
# S3
encrypt = true

# With custom KMS
kms_key_id = "alias/terraform-state"
```

### 4. Use descriptive prefixes/keys

```hcl
# ✅ Good
backend "gcs" {
  prefix = "web-project/production/networking"
}

# ❌ Bad
backend "gcs" {
  prefix = "state"
}
```

### 5. Enable locking

```hcl
# S3: Always include DynamoDB
dynamodb_table = "terraform-locks"

# GCS: Automatic
```

### 6. Restrict access with IAM

```hcl
# GCP
resource "google_storage_bucket_iam_binding" "state" {
  bucket = google_storage_bucket.state.name
  role   = "roles/storage.objectAdmin"
  members = [
    "serviceAccount:terraform@project.iam.gserviceaccount.com",
  ]
}

# AWS
resource "aws_s3_bucket_policy" "state" {
  bucket = aws_s3_bucket.state.id
  policy = data.aws_iam_policy_document.state.json
}
```

### 7. Separate states by component/environment

```
# Recommended structure
├── networking/
│   └── terraform.tfstate
├── compute/
│   └── terraform.tfstate
├── database/
│   └── terraform.tfstate
└── monitoring/
    └── terraform.tfstate
```

### 8. Make regular backups

```bash
# Backup script
terraform state pull > backup-$(date +%Y%m%d-%H%M%S).tfstate
```

---

## Practical exercises

### Exercise 1: Configure GCS backend

1. Create a GCS bucket manually or with Terraform
2. Configure the backend in an existing project
3. Migrate local state to remote
4. Verify state is in GCS

<details>
<summary>View solution</summary>

```hcl
# terraform.tf
terraform {
  backend "gcs" {
    bucket = "my-project-terraform-state"
    prefix = "exercise-01"
  }

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# Run
# terraform init -migrate-state
```

</details>

### Exercise 2: Configure S3 backend with DynamoDB

1. Create S3 bucket and DynamoDB table
2. Configure backend with locking
3. Verify locking by running two simultaneous terraform plans

<details>
<summary>View solution</summary>

```hcl
# terraform.tf
terraform {
  backend "s3" {
    bucket         = "my-project-terraform-state"
    key            = "exercise-02/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "my-project-terraform-locks"
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# To test locking:
# Terminal 1: terraform plan
# Terminal 2: terraform plan (should wait or show lock error)
```

</details>

### Exercise 3: Partial configuration

Create a configuration that allows using different backends for dev and prod.

<details>
<summary>View solution</summary>

```hcl
# backend.tf
terraform {
  backend "s3" {
    key = "my-app/terraform.tfstate"
    # bucket, region, dynamodb_table come from -backend-config
  }
}
```

```hcl
# config/dev.backend.hcl
bucket         = "dev-terraform-state"
region         = "eu-west-1"
dynamodb_table = "dev-terraform-locks"
encrypt        = true
```

```hcl
# config/prod.backend.hcl
bucket         = "prod-terraform-state"
region         = "eu-west-1"
dynamodb_table = "prod-terraform-locks"
encrypt        = true
```

```bash
# Usage
terraform init -backend-config=config/dev.backend.hcl
# or
terraform init -backend-config=config/prod.backend.hcl
```

</details>

---

## 📚 Additional resources

- [Backend Configuration](https://www.terraform.io/language/settings/backends/configuration)
- [S3 Backend](https://www.terraform.io/language/settings/backends/s3)
- [GCS Backend](https://www.terraform.io/language/settings/backends/gcs)
- [State Locking](https://www.terraform.io/language/state/locking)
- [Partial Configuration](https://www.terraform.io/language/settings/backends/configuration#partial-configuration)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Conditionals and Loops](../08-condicionales-bucles/README_EN.md) | [Workspaces →](../10-workspaces/README_EN.md) |
