# 📘 Lesson 05: Modules

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What are modules?](#what-are-modules)
- [Types of modules](#types-of-modules)
- [Create a local module](#create-a-local-module)
- [Using modules](#using-modules)
- [Input and output variables](#input-and-output-variables)
- [Registry modules](#registry-modules)
- [Module versioning](#module-versioning)
- [Best practices](#best-practices)
- [Practical examples](#practical-examples)
- [Exercises](#exercises)

---

## What are modules?

A **module** in Terraform is a container for multiple resources that are used together. Modules allow you to:

- ✅ **Reuse** infrastructure code
- ✅ **Organize** complex configurations
- ✅ **Encapsulate** logic and best practices
- ✅ **Share** configurations between teams
- ✅ **Abstract** complexity

### Analogy

Think of modules as **functions** in programming:

```
Programming                     Terraform
───────────                     ─────────
function()          ───▶        module {}
parameters          ───▶        variables
return              ───▶        outputs
library             ───▶        published module
```

### Basic structure

```
my-module/
├── main.tf          # Main resources
├── variables.tf     # Input variables
├── outputs.tf       # Output values
├── versions.tf      # Provider versions
└── README.md        # Documentation
```

---

## Types of modules

### 1. Root Module

The working directory where you run `terraform apply`. Always exists.

```
my-project/           # ← Root module
├── main.tf
├── variables.tf
└── outputs.tf
```

### 2. Child Modules

Modules called from the root module.

```
my-project/           # Root module
├── main.tf
├── modules/          # Child modules
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── compute/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
```

### 3. Published modules

Modules available in the [Terraform Registry](https://registry.terraform.io/).

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 7.0"
}
```

---

## Create a local module

### Example: Storage bucket module

We'll create a reusable module for creating buckets with standard configurations.

**Structure:**
```
modules/
└── storage-bucket/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md
```

**modules/storage-bucket/variables.tf**
```hcl
variable "bucket_name" {
  description = "Bucket name"
  type        = string

  validation {
    condition     = length(var.bucket_name) >= 3 && length(var.bucket_name) <= 63
    error_message = "Name must be between 3 and 63 characters."
  }
}

variable "location" {
  description = "Bucket location"
  type        = string
  default     = "EU"
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be: dev, staging, or prod."
  }
}

variable "enable_versioning" {
  description = "Enable versioning"
  type        = bool
  default     = true
}

variable "lifecycle_rules" {
  description = "Lifecycle rules"
  type = list(object({
    age_days = number
    action   = string
  }))
  default = []
}

variable "labels" {
  description = "Additional labels"
  type        = map(string)
  default     = {}
}
```

**modules/storage-bucket/main.tf (GCP)**
```hcl
locals {
  default_labels = {
    environment = var.environment
    managed_by  = "terraform"
  }
  all_labels = merge(local.default_labels, var.labels)
}

resource "google_storage_bucket" "this" {
  name          = var.bucket_name
  location      = var.location
  force_destroy = var.environment != "prod"
  
  storage_class = var.environment == "prod" ? "STANDARD" : "NEARLINE"

  versioning {
    enabled = var.enable_versioning
  }

  dynamic "lifecycle_rule" {
    for_each = var.lifecycle_rules
    content {
      condition {
        age = lifecycle_rule.value.age_days
      }
      action {
        type = lifecycle_rule.value.action
      }
    }
  }

  labels = local.all_labels
}
```

**modules/storage-bucket/main.tf (AWS)**
```hcl
locals {
  default_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
  all_tags = merge(local.default_tags, var.labels)
}

resource "aws_s3_bucket" "this" {
  bucket = var.bucket_name
  tags   = local.all_tags
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id

  versioning_configuration {
    status = var.enable_versioning ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "this" {
  count  = length(var.lifecycle_rules) > 0 ? 1 : 0
  bucket = aws_s3_bucket.this.id

  dynamic "rule" {
    for_each = var.lifecycle_rules
    content {
      id     = "rule-${rule.key}"
      status = "Enabled"

      expiration {
        days = rule.value.age_days
      }
    }
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**modules/storage-bucket/outputs.tf (GCP)**
```hcl
output "bucket_name" {
  description = "Bucket name"
  value       = google_storage_bucket.this.name
}

output "bucket_url" {
  description = "Bucket URL"
  value       = google_storage_bucket.this.url
}

output "bucket_self_link" {
  description = "Bucket self link"
  value       = google_storage_bucket.this.self_link
}
```

**modules/storage-bucket/outputs.tf (AWS)**
```hcl
output "bucket_name" {
  description = "Bucket name"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "Bucket ARN"
  value       = aws_s3_bucket.this.arn
}

output "bucket_domain_name" {
  description = "Bucket domain name"
  value       = aws_s3_bucket.this.bucket_domain_name
}
```

---

## Using modules

### Call a local module

```hcl
# main.tf (root module)
module "data_bucket" {
  source = "./modules/storage-bucket"

  bucket_name       = "my-app-data-${var.environment}"
  location          = "EU"
  environment       = var.environment
  enable_versioning = true

  lifecycle_rules = [
    {
      age_days = 90
      action   = "Delete"
    }
  ]

  labels = {
    team    = "backend"
    project = "my-app"
  }
}

module "logs_bucket" {
  source = "./modules/storage-bucket"

  bucket_name       = "my-app-logs-${var.environment}"
  location          = "EU"
  environment       = var.environment
  enable_versioning = false

  lifecycle_rules = [
    {
      age_days = 30
      action   = "Delete"
    }
  ]

  labels = {
    team    = "platform"
    project = "my-app"
  }
}

# Use module outputs
output "data_bucket_url" {
  value = module.data_bucket.bucket_url
}

output "logs_bucket_url" {
  value = module.logs_bucket.bucket_url
}
```

### Multiple instances with for_each

```hcl
variable "buckets" {
  description = "Bucket configurations"
  type = map(object({
    location          = string
    enable_versioning = bool
    team              = string
  }))
  default = {
    data = {
      location          = "EU"
      enable_versioning = true
      team              = "backend"
    }
    logs = {
      location          = "EU"
      enable_versioning = false
      team              = "platform"
    }
    backup = {
      location          = "US"
      enable_versioning = true
      team              = "infrastructure"
    }
  }
}

module "buckets" {
  for_each = var.buckets
  source   = "./modules/storage-bucket"

  bucket_name       = "my-app-${each.key}-${var.environment}"
  location          = each.value.location
  environment       = var.environment
  enable_versioning = each.value.enable_versioning

  labels = {
    team = each.value.team
  }
}

# Outputs for all buckets
output "all_bucket_urls" {
  value = { for k, v in module.buckets : k => v.bucket_url }
}
```

---

## Input and output variables

### Pass values between modules

```hcl
# Network module
module "network" {
  source = "./modules/network"

  project_id = var.project_id
  region     = var.region
}

# Compute module that uses network outputs
module "compute" {
  source = "./modules/compute"

  project_id = var.project_id
  region     = var.region
  
  # Use network module outputs
  network_id    = module.network.network_id
  subnetwork_id = module.network.subnetwork_id
}

# Database module that uses network outputs
module "database" {
  source = "./modules/database"

  project_id = var.project_id
  region     = var.region
  
  network_id         = module.network.network_id
  private_ip_address = module.network.private_ip_range
}
```

### Dependencies between modules

Terraform detects dependencies automatically, but you can make them explicit:

```hcl
module "database" {
  source = "./modules/database"
  # ...

  # Explicit dependency
  depends_on = [module.network]
}
```

---

## Registry modules

### Terraform Registry

The [Terraform Registry](https://registry.terraform.io/) contains verified and community modules.

### Use public modules

**GCP - VPC Module:**
```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 9.0"

  project_id   = var.project_id
  network_name = "my-vpc"

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = "europe-west1"
    }
  ]
}
```

**AWS - VPC Module:**
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = false

  tags = {
    Environment = var.environment
  }
}
```

### Module sources

```hcl
# Public registry
module "consul" {
  source  = "hashicorp/consul/aws"
  version = "0.1.0"
}

# GitHub
module "consul" {
  source = "github.com/hashicorp/example"
}

# GitHub with reference
module "consul" {
  source = "github.com/hashicorp/example?ref=v1.2.0"
}

# Bitbucket
module "consul" {
  source = "bitbucket.org/hashicorp/example"
}

# S3
module "consul" {
  source = "s3::https://s3-eu-west-1.amazonaws.com/examplecorp-terraform-modules/vpc.zip"
}

# GCS
module "consul" {
  source = "gcs::https://www.googleapis.com/storage/v1/modules/example.zip"
}

# Local directory
module "consul" {
  source = "./modules/consul"
}
```

---

## Module versioning

### Specify versions

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"         # Exact version
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"        # >= 5.0.0, < 6.0.0
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = ">= 5.0, < 6.0" # Explicit range
}
```

### Versions from Git

```hcl
# Using tags
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=v1.2.0"
}

# Using branch
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=develop"
}

# Using commit
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=abc1234"
}
```

---

## Best practices

### 1. Clear structure

```
modules/
├── compute/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── versions.tf
│   └── README.md
├── network/
│   └── ...
└── storage/
    └── ...
```

### 2. Documentation

Each module should include:

**README.md**
```markdown
# Storage Bucket Module

Creates a storage bucket with standard security configurations.

## Usage

\```hcl
module "bucket" {
  source = "./modules/storage-bucket"

  bucket_name = "my-bucket"
  environment = "dev"
}
\```

## Variables

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| bucket_name | Bucket name | string | - | yes |
| environment | Environment | string | - | yes |
| enable_versioning | Enable versioning | bool | true | no |

## Outputs

| Name | Description |
|------|-------------|
| bucket_url | Bucket URL |
```

### 3. Semantic versioning

```
v1.0.0 → Initial version
v1.1.0 → New feature (compatible)
v1.1.1 → Bug fix
v2.0.0 → Breaking changes
```

### 4. Variable validation

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be: dev, staging, or prod."
  }
}
```

### 5. Descriptive outputs

```hcl
output "bucket_url" {
  description = "Bucket URL to access objects"
  value       = google_storage_bucket.this.url
}
```

### 6. Don't hardcode values

```hcl
# ❌ Bad
resource "google_storage_bucket" "this" {
  location = "EU"  # Hardcoded
}

# ✅ Good
resource "google_storage_bucket" "this" {
  location = var.location
}
```

---

## Practical examples

### Example 1: Compute instance module

**modules/compute-instance/variables.tf**
```hcl
variable "name" {
  description = "Instance name"
  type        = string
}

variable "machine_type" {
  description = "Machine type"
  type        = string
  default     = "e2-medium"
}

variable "zone" {
  description = "Deployment zone"
  type        = string
}

variable "image" {
  description = "Operating system image"
  type        = string
  default     = "debian-cloud/debian-11"
}

variable "network" {
  description = "Network to connect to"
  type        = string
}

variable "subnetwork" {
  description = "Subnetwork to connect to"
  type        = string
}

variable "tags" {
  description = "Network tags"
  type        = list(string)
  default     = []
}

variable "labels" {
  description = "Labels"
  type        = map(string)
  default     = {}
}
```

**modules/compute-instance/main.tf (GCP)**
```hcl
resource "google_compute_instance" "this" {
  name         = var.name
  machine_type = var.machine_type
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = var.image
    }
  }

  network_interface {
    network    = var.network
    subnetwork = var.subnetwork

    access_config {
      // Ephemeral public IP
    }
  }

  tags   = var.tags
  labels = var.labels

  metadata = {
    enable-oslogin = "TRUE"
  }

  shielded_instance_config {
    enable_secure_boot = true
  }
}
```

**modules/compute-instance/outputs.tf**
```hcl
output "instance_id" {
  description = "Instance ID"
  value       = google_compute_instance.this.instance_id
}

output "internal_ip" {
  description = "Internal IP"
  value       = google_compute_instance.this.network_interface[0].network_ip
}

output "external_ip" {
  description = "External IP"
  value       = google_compute_instance.this.network_interface[0].access_config[0].nat_ip
}

output "self_link" {
  description = "Instance self link"
  value       = google_compute_instance.this.self_link
}
```

### Example 2: Use multiple modules together

```hcl
# main.tf
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

# Network module
module "network" {
  source = "./modules/network"

  name       = "my-app-vpc"
  project_id = var.project_id
  region     = var.region
}

# Storage module
module "storage" {
  source = "./modules/storage-bucket"

  bucket_name       = "my-app-data-${var.environment}"
  location          = var.region
  environment       = var.environment
  enable_versioning = true
}

# Multiple compute instances
module "web_servers" {
  source   = "./modules/compute-instance"
  for_each = toset(["web-1", "web-2", "web-3"])

  name         = each.key
  machine_type = "e2-medium"
  zone         = "${var.region}-b"
  network      = module.network.network_name
  subnetwork   = module.network.subnetwork_name

  tags = ["web", "http-server"]

  labels = {
    environment = var.environment
    role        = "web"
  }
}

# Outputs
output "web_server_ips" {
  description = "Web server IPs"
  value       = { for k, v in module.web_servers : k => v.external_ip }
}

output "storage_url" {
  description = "Storage bucket URL"
  value       = module.storage.bucket_url
}
```

---

## Exercises

### Exercise 1: Create a basic module

Create a module that:
1. Creates a bucket with standard labels
2. Has variables for name, location, and environment
3. Exports the bucket name and URL

<details>
<summary>View solution</summary>

```hcl
# modules/simple-bucket/variables.tf
variable "name" {
  type = string
}

variable "location" {
  type    = string
  default = "EU"
}

variable "environment" {
  type = string
}

# modules/simple-bucket/main.tf
resource "google_storage_bucket" "this" {
  name     = var.name
  location = var.location

  labels = {
    environment = var.environment
    managed_by  = "terraform"
  }
}

# modules/simple-bucket/outputs.tf
output "name" {
  value = google_storage_bucket.this.name
}

output "url" {
  value = google_storage_bucket.this.url
}

# Usage in main.tf
module "my_bucket" {
  source = "./modules/simple-bucket"

  name        = "my-unique-bucket-12345"
  environment = "dev"
}
```

</details>

### Exercise 2: Module with for_each

Use the module from exercise 1 to create 3 buckets with different configurations.

<details>
<summary>View solution</summary>

```hcl
variable "buckets" {
  default = {
    data   = { location = "EU" }
    logs   = { location = "EU" }
    backup = { location = "US" }
  }
}

module "buckets" {
  for_each = var.buckets
  source   = "./modules/simple-bucket"

  name        = "my-app-${each.key}-12345"
  location    = each.value.location
  environment = "dev"
}

output "bucket_urls" {
  value = { for k, v in module.buckets : k => v.url }
}
```

</details>

### Exercise 3: Use a Registry module

Use the official VPC module from AWS or GCP to create a network with subnets.

<details>
<summary>View GCP solution</summary>

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 9.0"

  project_id   = var.project_id
  network_name = "my-vpc-exercise"

  subnets = [
    {
      subnet_name   = "subnet-web"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = "europe-west1"
    },
    {
      subnet_name   = "subnet-app"
      subnet_ip     = "10.10.20.0/24"
      subnet_region = "europe-west1"
    }
  ]
}

output "network_name" {
  value = module.vpc.network_name
}

output "subnets" {
  value = module.vpc.subnets_names
}
```

</details>

---

## 📚 Additional resources

- [Modules - Official Documentation](https://www.terraform.io/language/modules)
- [Terraform Registry](https://registry.terraform.io/)
- [Publishing modules](https://www.terraform.io/registry/modules/publish)
- [Module best practices](https://www.terraform.io/language/modules/develop)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Terraform State](../04-estado/README_EN.md) | [Data Sources →](../06-data-sources/README_EN.md) |
