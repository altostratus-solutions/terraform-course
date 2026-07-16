# 📘 Lesson 04: Terraform State

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What is State?](#what-is-state)
- [State file structure](#state-file-structure)
- [Importance of State](#importance-of-state)
- [terraform state commands](#terraform-state-commands)
- [State management](#state-management)
- [State Lock](#state-lock)
- [Best practices](#best-practices)
- [Common problems and solutions](#common-problems-and-solutions)
- [Practical exercises](#practical-exercises)

---

## What is State?

The **State** is the heart of Terraform. It's a file that maintains a record of all resources managed by Terraform and their current state.

### Why is it necessary?

```
┌─────────────────────────────────────────────────────────────┐
│                    YOUR CONFIGURATION (.tf)                  │
│                                                              │
│  resource "google_storage_bucket" "main" {                   │
│    name = "my-bucket"                                        │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TERRAFORM STATE                           │
│                                                              │
│  {                                                           │
│    "resources": [{                                           │
│      "name": "main",                                         │
│      "type": "google_storage_bucket",                        │
│      "instances": [{                                         │
│        "attributes": {                                       │
│          "id": "my-bucket",                                  │
│          "self_link": "..."                                  │
│        }                                                     │
│      }]                                                      │
│    }]                                                        │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    REAL INFRASTRUCTURE                       │
│                                                              │
│  [GCP Cloud Storage Bucket: my-bucket]                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

Terraform uses state to:

- ✅ **Map** resources from your configuration to real resources
- ✅ **Track** metadata (IDs, computed attributes)
- ✅ **Improve performance** by caching information
- ✅ **Detect drift** (manual changes to infrastructure)
- ✅ **Manage dependencies** between resources

### Default file

By default, state is saved locally in `terraform.tfstate`:

```bash
$ ls -la
.terraform/
main.tf
variables.tf
terraform.tfstate        # ← State file
terraform.tfstate.backup # ← Automatic backup
```

---

## State file structure

The `terraform.tfstate` file is a JSON containing:

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "serial": 5,
  "lineage": "abc123-def456-...",
  "outputs": {
    "bucket_name": {
      "value": "my-bucket-prod",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "google_storage_bucket",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/google\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "id": "my-bucket-prod",
            "name": "my-bucket-prod",
            "location": "EU",
            "storage_class": "STANDARD",
            "self_link": "https://www.googleapis.com/storage/v1/b/my-bucket-prod",
            "labels": {
              "environment": "prod"
            }
          }
        }
      ]
    }
  ]
}
```

### Important fields

| Field | Description |
|-------|-------------|
| `version` | State format version |
| `terraform_version` | Terraform version that created the state |
| `serial` | Incremental number that changes with each modification |
| `lineage` | Unique ID of the state instance |
| `outputs` | Defined output values |
| `resources` | List of managed resources |

---

## Importance of State

### 1. Resource mapping

Without state, Terraform wouldn't know which resources already exist:

```hcl
# Configuration
resource "aws_s3_bucket" "data" {
  bucket = "my-data-bucket"
}
```

```json
// State - Maps configuration to real resource
{
  "type": "aws_s3_bucket",
  "name": "data",
  "instances": [{
    "attributes": {
      "id": "my-data-bucket",
      "arn": "arn:aws:s3:::my-data-bucket"
    }
  }]
}
```

### 2. Change detection

```bash
# Terraform compares:
# 1. Your configuration (.tf)
# 2. The state (terraform.tfstate)
# 3. Real infrastructure (cloud API)

$ terraform plan

# google_storage_bucket.main will be updated in-place
~ resource "google_storage_bucket" "main" {
    ~ storage_class = "STANDARD" -> "NEARLINE"
  }
```

### 3. Metadata

State stores information that isn't in your code:

```json
{
  "attributes": {
    "id": "my-bucket-prod",
    "self_link": "https://www.googleapis.com/...",
    "url": "gs://my-bucket-prod",
    "creation_time": "2024-01-15T10:30:00Z"
  }
}
```

---

## terraform state commands

### terraform state list

Lists all resources in state.

```bash
$ terraform state list

google_storage_bucket.main
google_storage_bucket.backup
google_compute_network.vpc
google_compute_subnetwork.private
```

### terraform state show

Shows details of a specific resource.

```bash
$ terraform state show google_storage_bucket.main

# google_storage_bucket.main:
resource "google_storage_bucket" "main" {
    id                          = "my-bucket-prod"
    location                    = "EU"
    name                        = "my-bucket-prod"
    storage_class               = "STANDARD"
    url                         = "gs://my-bucket-prod"

    labels = {
        "environment" = "prod"
    }

    versioning {
        enabled = true
    }
}
```

### terraform state mv

Moves/renames resources in state.

```bash
# Rename a resource
$ terraform state mv google_storage_bucket.main google_storage_bucket.primary

# Move to a module
$ terraform state mv google_storage_bucket.main module.storage.google_storage_bucket.main
```

**Use case:** Rename resources without destroying and recreating them.

```hcl
# Before
resource "google_storage_bucket" "main" {
  name = "my-bucket"
}

# After (we want to change resource name, not bucket name)
resource "google_storage_bucket" "primary" {
  name = "my-bucket"
}
```

```bash
# Without state mv: Terraform would destroy main and create primary
# With state mv: Only updates state
$ terraform state mv google_storage_bucket.main google_storage_bucket.primary

Move "google_storage_bucket.main" to "google_storage_bucket.primary"
Successfully moved 1 object(s).
```

### terraform state rm

Removes a resource from state (doesn't destroy it in infrastructure).

```bash
$ terraform state rm google_storage_bucket.legacy

Removed google_storage_bucket.legacy
Successfully removed 1 resource instance(s).
```

**Use case:** When you want Terraform to stop managing a resource without deleting it.

### terraform state pull

Downloads remote state and displays it.

```bash
$ terraform state pull > state_backup.json
```

### terraform state push

Uploads a local state to remote backend. **Use with extreme caution!**

```bash
$ terraform state push state_modified.json
```

### terraform refresh

Updates state with actual infrastructure state.

```bash
$ terraform refresh

google_storage_bucket.main: Refreshing state...
```

> ⚠️ `terraform refresh` is deprecated. Use `terraform apply -refresh-only` instead.

```bash
$ terraform apply -refresh-only
```

---

## State management

### Local vs remote State

| Aspect | Local State | Remote State |
|--------|-------------|--------------|
| **Location** | Local `terraform.tfstate` | S3, GCS, Azure Blob, etc. |
| **Collaboration** | ❌ Difficult | ✅ Easy |
| **Security** | ❌ On local disk | ✅ Encrypted |
| **Locking** | ❌ No | ✅ Yes |
| **Backup** | Manual | Automatic |

### Configure remote backend (GCS)

```hcl
terraform {
  backend "gcs" {
    bucket  = "my-terraform-state"
    prefix  = "terraform/state"
  }
}
```

### Configure remote backend (S3)

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "terraform/state/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"  # For locking
  }
}
```

> 📝 **Note:** We'll cover remote backends in detail in [Lesson 09](../09-backends-remotos/README_EN.md).

---

## State Lock

**Locking** prevents multiple users from modifying state simultaneously.

### Without locking (problem)

```
User A                       User B
    │                            │
    ├─ terraform apply           │
    │                            ├─ terraform apply
    │   (reads state)            │   (reads state)
    │                            │
    │   (modifies state)         │   (modifies state)
    │                            │
    └─ saves state ←──────────── CONFLICT!
```

### With locking (solution)

```
User A                       User B
    │                            │
    ├─ terraform apply           │
    │   (acquires lock)          │
    │                            ├─ terraform apply
    │   (working...)             │   (waiting for lock...)
    │                            │   
    └─ releases lock ────────────┤
                                 │
                                 └─ (acquires lock, works...)
```

### Force unlock

If a process fails and leaves the lock active:

```bash
$ terraform force-unlock LOCK_ID

Do you really want to force-unlock?
  Terraform will remove the lock on the remote state.
  This will allow local Terraform commands to modify this state, even though it
  may still be in use. Only 'yes' will be accepted to confirm.

  Enter a value: yes

Terraform state has been successfully unlocked!
```

---

## Best practices

### 1. Never edit state manually

```bash
# ❌ BAD
vim terraform.tfstate

# ✅ GOOD
terraform state mv ...
terraform state rm ...
```

### 2. Use remote backend

```hcl
# ✅ Always for shared environments
terraform {
  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "project/environment"
  }
}
```

### 3. Protect state

State may contain sensitive data (passwords, tokens):

```bash
# .gitignore
*.tfstate
*.tfstate.*
```

### 4. Enable versioning on bucket

```hcl
# GCP
resource "google_storage_bucket" "terraform_state" {
  name     = "my-terraform-state"
  location = "EU"

  versioning {
    enabled = true
  }
}

# AWS
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

### 5. Separate states by environment

```
terraform-states/
├── project-a/
│   ├── dev/
│   │   └── terraform.tfstate
│   ├── staging/
│   │   └── terraform.tfstate
│   └── prod/
│       └── terraform.tfstate
└── project-b/
    └── ...
```

### 6. Use workspaces or separate directories

```bash
# Option 1: Workspaces
terraform workspace new dev
terraform workspace new prod

# Option 2: Separate directories
environments/
├── dev/
│   └── main.tf
├── staging/
│   └── main.tf
└── prod/
    └── main.tf
```

---

## Common problems and solutions

### Problem 1: Corrupt state

**Symptoms:**
```bash
$ terraform plan
Error: Failed to load state
```

**Solution:**
```bash
# 1. Recover from backup
cp terraform.tfstate.backup terraform.tfstate

# 2. Or from bucket versioning
gsutil cp gs://my-bucket/terraform/state/default.tfstate terraform.tfstate
```

### Problem 2: Manually deleted resource

**Symptoms:**
```bash
$ terraform plan
Error: Error reading resource: googleapi: Error 404: Not found
```

**Solution:**
```bash
# Remove from state the resource that no longer exists
terraform state rm google_storage_bucket.deleted

# Or recreate the resource
terraform apply
```

### Problem 3: Drift detected

**Symptoms:**
```bash
$ terraform plan
# Shows changes you didn't expect
```

**Solution:**
```bash
# Option 1: Update state with actual state
terraform apply -refresh-only

# Option 2: Revert infrastructure changes
terraform apply
```

### Problem 4: Lock not released

**Symptoms:**
```bash
$ terraform apply
Error: Error acquiring the state lock
Lock Info:
  ID:        abc123...
  Path:      terraform.tfstate
  Operation: OperationTypeApply
```

**Solution:**
```bash
# Only if you're sure no other operation is in progress
terraform force-unlock abc123...
```

### Problem 5: State too large

**Symptoms:** Slow operations, timeouts

**Solution:**
```bash
# Split into multiple states
# Before: Everything in one state

# After:
# - networking/terraform.tfstate
# - compute/terraform.tfstate
# - storage/terraform.tfstate
```

---

## Practical exercises

### Exercise 1: Explore state

1. Create a simple configuration with a bucket
2. Apply the configuration
3. Explore state with commands:

```bash
terraform state list
terraform state show google_storage_bucket.main
cat terraform.tfstate | jq .
```

### Exercise 2: Rename a resource

1. Create a resource named `bucket_old`
2. Apply the configuration
3. Rename the resource to `bucket_new` in code
4. Use `terraform state mv` to avoid recreation
5. Verify with `terraform plan` (should show no changes)

<details>
<summary>View solution</summary>

```bash
# 1. Create and apply
cat > main.tf << 'EOF'
resource "google_storage_bucket" "bucket_old" {
  name     = "my-exercise-bucket-12345"
  location = "EU"
}
EOF

terraform init
terraform apply -auto-approve

# 2. Rename in code
cat > main.tf << 'EOF'
resource "google_storage_bucket" "bucket_new" {
  name     = "my-exercise-bucket-12345"
  location = "EU"
}
EOF

# 3. Move in state
terraform state mv google_storage_bucket.bucket_old google_storage_bucket.bucket_new

# 4. Verify
terraform plan
# No changes. Your infrastructure matches the configuration.

# 5. Clean up
terraform destroy -auto-approve
```

</details>

### Exercise 3: Recover from an error

1. Create a bucket
2. Delete it manually from GCP/AWS console
3. Try running `terraform plan` (you'll see an error)
4. Solve the problem

<details>
<summary>View solution</summary>

```bash
# Option A: Remove from state
terraform state rm google_storage_bucket.main

# Option B: Recreate the resource
terraform apply
```

</details>

### Exercise 4: Analyze state JSON

1. Apply a configuration
2. Use `jq` to extract information from state:
   - Number of resources
   - Resource names
   - Terraform version

<details>
<summary>View solution</summary>

```bash
# Number of resources
cat terraform.tfstate | jq '.resources | length'

# Resource names
cat terraform.tfstate | jq '.resources[].name'

# Terraform version
cat terraform.tfstate | jq '.terraform_version'

# Resources with type and name
cat terraform.tfstate | jq '.resources[] | {type: .type, name: .name}'
```

</details>

---

## 📚 Additional resources

- [State - Official Documentation](https://www.terraform.io/language/state)
- [terraform state command](https://www.terraform.io/cli/commands/state)
- [Backends - Official Documentation](https://www.terraform.io/language/settings/backends)
- [State Locking](https://www.terraform.io/language/state/locking)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Variables and Outputs](../03-variables-outputs/README_EN.md) | [Modules →](../05-modulos/README_EN.md) |
