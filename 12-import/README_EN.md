# 📘 Lesson 12: Importing Existing Resources

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What is terraform import?](#what-is-terraform-import)
- [When to import resources](#when-to-import-resources)
- [Import workflow](#import-workflow)
- [terraform import (CLI)](#terraform-import-cli)
- [import block (Terraform 1.5+)](#import-block-terraform-15)
- [Generate configuration automatically](#generate-configuration-automatically)
- [GCP examples](#gcp-examples)
- [AWS examples](#aws-examples)
- [Best practices](#best-practices)
- [Exercises](#exercises)

---

## What is terraform import?

`terraform import` allows adopting existing resources (created manually or by another tool) into Terraform management without recreating them.

### Important

- ✅ Imports the resource into state
- ❌ Does NOT automatically generate .tf code (except with `-generate-config-out` in Terraform 1.5+)
- ⚠️ You must write .tf configuration manually or generate it

---

## When to import resources

1. **Migration**: Manually created infrastructure you want to manage with Terraform
2. **Adoption**: Team starting to use Terraform on an existing project
3. **Recovery**: Recreate state after loss
4. **Refactoring**: Move resources between modules or states
5. **Compliance**: Bring "shadow IT" infrastructure under control

---

## Import workflow

### Step 1: Identify the resource

```bash
# GCP
gcloud storage buckets describe gs://my-manual-bucket
gcloud compute instances describe my-instance --zone=europe-west1-b

# AWS
aws s3api get-bucket-location --bucket my-manual-bucket
aws ec2 describe-instances --instance-ids i-1234567890abcdef0
```

### Step 2: Write the configuration

```hcl
resource "google_storage_bucket" "imported" {
  name     = "my-manual-bucket"
  location = "EU"
}
```

### Step 3: Import to state

```bash
terraform import google_storage_bucket.imported my-manual-bucket
```

### Step 4: Verify

```bash
terraform plan
# Adjust .tf configuration until plan shows "No changes"
```

---

## terraform import (CLI)

### Syntax

```bash
terraform import [options] RESOURCE_ADDRESS RESOURCE_ID
```

### Basic examples

```bash
# GCP - Bucket
terraform import google_storage_bucket.main my-project/my-bucket

# GCP - Instance
terraform import google_compute_instance.server \
  projects/my-project/zones/europe-west1-b/instances/my-instance

# GCP - VPC
terraform import google_compute_network.vpc \
  projects/my-project/global/networks/my-vpc

# AWS - S3 Bucket
terraform import aws_s3_bucket.main my-bucket-name

# AWS - EC2 Instance
terraform import aws_instance.server i-1234567890abcdef0

# AWS - VPC
terraform import aws_vpc.main vpc-12345678

# AWS - Security Group
terraform import aws_security_group.web sg-12345678
```

### Import with modules

```bash
# Import resource inside a module
terraform import module.storage.google_storage_bucket.main my-bucket

# Import with index (count)
terraform import 'aws_instance.servers[0]' i-12345678
terraform import 'aws_instance.servers[1]' i-87654321

# Import with for_each
terraform import 'aws_instance.servers["web"]' i-12345678
terraform import 'aws_instance.servers["api"]' i-87654321
```

---

## import block (Terraform 1.5+)

Since Terraform 1.5, you can use `import` blocks directly in code:

### Syntax

```hcl
import {
  to = TERRAFORM_RESOURCE
  id = "REAL_RESOURCE_ID"
}
```

### GCP example

```hcl
# import.tf
import {
  to = google_storage_bucket.existing
  id = "my-project/my-existing-bucket"
}

# main.tf
resource "google_storage_bucket" "existing" {
  name     = "my-existing-bucket"
  location = "EU"
  project  = "my-project"
}
```

### AWS example

```hcl
# import.tf
import {
  to = aws_s3_bucket.data
  id = "my-data-bucket-prod"
}

# main.tf
resource "aws_s3_bucket" "data" {
  bucket = "my-data-bucket-prod"
}
```

### Execute the import

```bash
# Plan shows pending imports
terraform plan

# Apply executes the imports
terraform apply
```

### Advantages of import block vs CLI

| Aspect | CLI (`terraform import`) | import block |
|--------|--------------------------|--------------|
| **Versionable** | ❌ No | ✅ Yes (in code) |
| **Auditable** | ❌ No | ✅ Yes |
| **Batch** | Manual one by one | ✅ Multiple at once |
| **Plan preview** | ❌ No | ✅ Yes |
| **Config generation** | ❌ No | ✅ With -generate-config-out |

---

## Generate configuration automatically

### Terraform 1.5+: -generate-config-out

```hcl
# import.tf
import {
  to = google_storage_bucket.existing
  id = "my-project/my-existing-bucket"
}
```

```bash
# Generate configuration automatically
terraform plan -generate-config-out=generated.tf
```

This generates a `generated.tf` file with the resource configuration:

```hcl
# generated.tf (automatically generated)
resource "google_storage_bucket" "existing" {
  force_destroy            = false
  location                 = "EU"
  name                     = "my-existing-bucket"
  project                  = "my-project"
  storage_class            = "STANDARD"

  versioning {
    enabled = true
  }
}
```

### Complete flow with automatic generation

```bash
# 1. Write import blocks
# 2. Generate configuration
terraform plan -generate-config-out=generated_resources.tf

# 3. Review and clean generated code
# 4. Apply the import
terraform apply

# 5. Verify
terraform plan
# No changes.

# 6. Remove import blocks (no longer needed)
rm import.tf
```

---

## GCP examples

### Import Cloud Storage bucket

```bash
terraform import google_storage_bucket.data my-project-id/my-bucket-name
```

### Import Compute Engine instance

```bash
terraform import google_compute_instance.server \
  projects/my-project/zones/europe-west1-b/instances/my-server
```

### Import VPC

```bash
terraform import google_compute_network.vpc \
  projects/my-project/global/networks/my-vpc

terraform import google_compute_subnetwork.private \
  projects/my-project/regions/europe-west1/subnetworks/my-subnet

terraform import google_compute_firewall.allow_http \
  projects/my-project/global/firewalls/allow-http
```

---

## AWS examples

### Import S3 bucket

```bash
terraform import aws_s3_bucket.legacy my-legacy-bucket
terraform import aws_s3_bucket_versioning.legacy my-legacy-bucket
```

### Import EC2 instance

```bash
terraform import aws_instance.legacy_server i-0abc123def456789
```

### Import complete VPC

```bash
terraform import aws_vpc.main vpc-12345678
terraform import 'aws_subnet.private[0]' subnet-11111111
terraform import 'aws_subnet.private[1]' subnet-22222222
terraform import aws_internet_gateway.main igw-12345678
terraform import aws_route_table.public rtb-12345678
terraform import aws_security_group.web sg-12345678
```

---

## Best practices

### 1. Always plan after importing

```bash
terraform import aws_instance.server i-12345678
terraform plan
# Adjust configuration until no changes shown
```

### 2. Import in a test environment first

```bash
terraform workspace new import-test
terraform import ...
terraform plan
# If it works, apply in real environment
```

### 3. Document imports

```hcl
# This resource was imported on 2024-01-15
# Originally created manually by @admin
# Ticket: INFRA-1234
resource "google_storage_bucket" "legacy_data" {
  name = "legacy-data-bucket"
}
```

### 4. Use -generate-config-out when possible

```bash
terraform plan -generate-config-out=imported.tf
```

### 5. Import related resources together

```bash
terraform import aws_vpc.main vpc-12345678
terraform import aws_subnet.public subnet-aaa
terraform import aws_subnet.private subnet-bbb
terraform import aws_internet_gateway.main igw-12345678
```

### 6. Remove import blocks after applying

```hcl
# ✅ Remove them after successful apply
```

---

## Exercises

### Exercise 1: Import an existing bucket

1. Create a bucket manually in GCP/AWS
2. Write the corresponding Terraform configuration
3. Import the resource
4. Verify with `terraform plan`

<details>
<summary>View AWS solution</summary>

```bash
# 1. Create manually
aws s3 mb s3://exercise-import-12345

# 2. Write configuration
cat > main.tf << 'EOF'
resource "aws_s3_bucket" "imported" {
  bucket = "exercise-import-12345"
}
EOF

# 3. Import
terraform init
terraform import aws_s3_bucket.imported exercise-import-12345

# 4. Verify
terraform plan

# 5. Clean up
terraform destroy
```

</details>

### Exercise 2: Use import block (Terraform 1.5+)

Import a resource using the `import` block and auto-generate configuration.

<details>
<summary>View solution</summary>

```hcl
# import.tf
import {
  to = aws_s3_bucket.legacy
  id = "my-legacy-bucket"
}
```

```bash
terraform plan -generate-config-out=generated.tf
terraform apply
terraform plan  # No changes
rm import.tf
```

</details>

---

## 📚 Additional resources

- [terraform import - Documentation](https://www.terraform.io/cli/commands/import)
- [Import Block](https://www.terraform.io/language/import)
- [Generating Configuration](https://www.terraform.io/language/import/generating-configuration)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Provisioners](../11-provisioners/README_EN.md) | [Best Practices →](../13-mejores-practicas/README_EN.md) |
