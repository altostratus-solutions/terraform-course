# 📘 Lesson 03: Variables and Outputs

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Introduction to variables](#introduction-to-variables)
- [Variable types](#variable-types)
- [Variable declaration](#variable-declaration)
- [Assigning values](#assigning-values)
- [Variable precedence](#variable-precedence)
- [Sensitive variables](#sensitive-variables)
- [Variable validation](#variable-validation)
- [Outputs](#outputs)
- [Practical examples](#practical-examples)
- [Exercises](#exercises)

---

## Introduction to variables

**Variables** in Terraform allow you to parameterize your configuration, making it reusable and flexible. Instead of hardcoding values directly, you can use variables to:

- ✅ Reuse configurations across different environments
- ✅ Keep sensitive values out of code
- ✅ Facilitate team collaboration
- ✅ Document expected parameters

### Without variables vs with variables

**❌ Without variables (rigid code):**
```hcl
resource "google_storage_bucket" "bucket" {
  name     = "my-production-bucket"
  location = "europe-west1"
}
```

**✅ With variables (flexible code):**
```hcl
resource "google_storage_bucket" "bucket" {
  name     = var.bucket_name
  location = var.region
}
```

---

## Variable types

Terraform supports several data types for variables:

### Primitive types

```hcl
# String
variable "name" {
  type    = string
  default = "my-resource"
}

# Number
variable "instance_count" {
  type    = number
  default = 3
}

# Bool (boolean)
variable "enable_logs" {
  type    = bool
  default = true
}
```

### Complex types

#### List

An ordered collection of values of the same type.

```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["europe-west1-b", "europe-west1-c", "europe-west1-d"]
}

# Usage
resource "google_compute_instance" "server" {
  zone = var.availability_zones[0]  # First zone
}
```

#### Set

Similar to list, but without duplicates and no specific order.

```hcl
variable "allowed_ports" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

#### Map

A collection of key-value pairs.

```hcl
variable "labels" {
  type = map(string)
  default = {
    environment = "development"
    team        = "platform"
    project     = "web"
  }
}

# Usage
resource "google_storage_bucket" "bucket" {
  labels = var.labels
}
```

#### Object

A structure with named attributes of different types.

```hcl
variable "server_config" {
  type = object({
    name         = string
    machine_type = string
    disk_gb      = number
    enabled      = bool
  })
  default = {
    name         = "web-server"
    machine_type = "e2-medium"
    disk_gb      = 50
    enabled      = true
  }
}

# Usage
resource "google_compute_instance" "server" {
  name         = var.server_config.name
  machine_type = var.server_config.machine_type
}
```

#### Tuple

A list with specific types at each position.

```hcl
variable "network_config" {
  type    = tuple([string, number, bool])
  default = ["10.0.0.0/16", 3, true]
}

# network_config[0] = "10.0.0.0/16" (string)
# network_config[1] = 3 (number)
# network_config[2] = true (bool)
```

### Type any

Accepts any type of value.

```hcl
variable "flexible_config" {
  type    = any
  default = "can be anything"
}
```

---

## Variable declaration

Variables are declared in `variable` blocks:

```hcl
variable "variable_name" {
  description = "Variable description"
  type        = string
  default     = "default value"
  sensitive   = false
  nullable    = true

  validation {
    condition     = length(var.variable_name) > 0
    error_message = "Name cannot be empty."
  }
}
```

### Variable attributes

| Attribute | Description | Required |
|-----------|-------------|----------|
| `description` | Human-readable description | Recommended |
| `type` | Data type | Recommended |
| `default` | Default value | Optional |
| `sensitive` | Hide in logs | Optional |
| `nullable` | Allows null value | Optional |
| `validation` | Validation rules | Optional |

### Declaration examples

**Required variable (no default):**
```hcl
variable "project_id" {
  description = "GCP project ID"
  type        = string
}
```

**Variable with default value:**
```hcl
variable "region" {
  description = "Deployment region"
  type        = string
  default     = "europe-west1"
}
```

**Variable with validation:**
```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be: dev, staging, or prod."
  }
}
```

---

## Assigning values

There are several ways to assign values to variables, ordered by priority (from lowest to highest):

### 1. Default values (in variable)

```hcl
variable "region" {
  default = "europe-west1"
}
```

### 2. terraform.tfvars file

```hcl
# terraform.tfvars
project_id  = "my-gcp-project"
region      = "europe-west1"
environment = "production"
```

### 3. *.auto.tfvars files

Any file ending in `.auto.tfvars` is loaded automatically.

```hcl
# production.auto.tfvars
environment = "prod"
replicas    = 5
```

### 4. Specific file with -var-file

```bash
terraform apply -var-file="environments/production.tfvars"
```

```hcl
# environments/production.tfvars
environment = "prod"
replicas    = 10
```

### 5. Environment variables (TF_VAR_*)

```bash
export TF_VAR_project_id="my-project"
export TF_VAR_region="europe-west1"

terraform apply
```

### 6. Command line with -var

```bash
terraform apply -var="project_id=my-project" -var="region=us-central1"
```

---

## Variable precedence

When a value is defined in multiple places, Terraform uses the following precedence (from lowest to highest priority):

```
1. Default value in variable declaration
2. terraform.tfvars file
3. *.auto.tfvars files (in alphabetical order)
4. -var-file on command line
5. TF_VAR_* environment variables
6. -var on command line
```

### Precedence example

```hcl
# variables.tf
variable "region" {
  default = "us-east-1"  # Priority: 1
}
```

```hcl
# terraform.tfvars
region = "eu-west-1"  # Priority: 2
```

```bash
# Environment variable
export TF_VAR_region="eu-central-1"  # Priority: 5
```

```bash
# Command line
terraform apply -var="region=ap-south-1"  # Priority: 6 (WINS)
```

---

## Sensitive variables

For sensitive data like passwords or tokens:

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

**Behavior with `sensitive = true`:**

- ❌ Not shown in `terraform plan`
- ❌ Not shown in `terraform apply`
- ❌ Does not appear in logs
- ✅ Stored in state (protect the state!)

```bash
# Pass sensitive variable
terraform apply -var="database_password=MySecretPassword123"
```

### Complete example with secrets

```hcl
# variables.tf
variable "db_username" {
  description = "Database username"
  type        = string
}

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

# main.tf (GCP)
resource "google_sql_user" "user" {
  name     = var.db_username
  instance = google_sql_database_instance.main.name
  password = var.db_password
}

# main.tf (AWS)
resource "aws_db_instance" "database" {
  identifier = "my-database"
  username   = var.db_username
  password   = var.db_password
  # ...
}
```

---

## Variable validation

Validations allow you to define rules that values must meet:

### Simple validation

```hcl
variable "instance_type" {
  type        = string
  description = "Instance type"

  validation {
    condition     = can(regex("^e2-", var.instance_type))
    error_message = "Instance type must start with 'e2-'."
  }
}
```

### Multiple validations

```hcl
variable "bucket_name" {
  type        = string
  description = "Bucket name"

  validation {
    condition     = length(var.bucket_name) >= 3 && length(var.bucket_name) <= 63
    error_message = "Name must be between 3 and 63 characters."
  }

  validation {
    condition     = can(regex("^[a-z0-9][a-z0-9-]*[a-z0-9]$", var.bucket_name))
    error_message = "Name can only contain lowercase letters, numbers, and hyphens."
  }
}
```

### Validation with lists

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Valid environment: dev, staging, prod."
  }
}
```

### Numeric range validation

```hcl
variable "disk_size_gb" {
  type        = number
  description = "Disk size in GB"

  validation {
    condition     = var.disk_size_gb >= 10 && var.disk_size_gb <= 1000
    error_message = "Disk size must be between 10 and 1000 GB."
  }
}
```

---

## Outputs

**Outputs** allow you to expose values from your infrastructure. They are useful for:

- Displaying important information after applying
- Passing values between modules
- Integrating with other tools (scripts, CI/CD)

### Basic syntax

```hcl
output "output_name" {
  description = "Output description"
  value       = resource.name.attribute
  sensitive   = false
}
```

### Output examples

**Simple output:**
```hcl
output "bucket_url" {
  description = "URL of the created bucket"
  value       = google_storage_bucket.main.url
}
```

**Output with expression:**
```hcl
output "bucket_full_path" {
  description = "Full bucket path"
  value       = "gs://${google_storage_bucket.main.name}"
}
```

**Sensitive output:**
```hcl
output "connection_string" {
  description = "Database connection string"
  value       = "postgresql://${var.db_user}:${var.db_password}@${google_sql_database_instance.main.public_ip_address}/mydb"
  sensitive   = true
}
```

**List output:**
```hcl
output "instance_ips" {
  description = "IPs of all instances"
  value       = google_compute_instance.servers[*].network_interface[0].network_ip
}
```

**Map output:**
```hcl
output "bucket_info" {
  description = "Bucket information"
  value = {
    name     = google_storage_bucket.main.name
    location = google_storage_bucket.main.location
    url      = google_storage_bucket.main.url
  }
}
```

### Using outputs

```bash
# View all outputs
terraform output

# View a specific output
terraform output bucket_url

# Output in JSON format
terraform output -json

# Output without quotes (useful for scripts)
terraform output -raw bucket_url
```

---

## Practical examples

### Example 1: Complete GCP project

**Structure:**
```
gcp-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── terraform.tfvars.example
```

**variables.tf**
```hcl
# ===== Project variables =====
variable "project_id" {
  description = "GCP project ID"
  type        = string
}

variable "region" {
  description = "GCP region"
  type        = string
  default     = "europe-west1"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Valid environment: dev, staging, prod."
  }
}

# ===== Bucket variables =====
variable "bucket_config" {
  description = "Bucket configuration"
  type = object({
    name          = string
    storage_class = string
    versioning    = bool
  })
  default = {
    name          = "my-bucket"
    storage_class = "STANDARD"
    versioning    = true
  }
}

# ===== Label variables =====
variable "labels" {
  description = "Labels for resources"
  type        = map(string)
  default     = {}
}
```

**main.tf**
```hcl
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

locals {
  # Merge default labels with provided ones
  default_labels = {
    environment = var.environment
    managed_by  = "terraform"
  }
  all_labels = merge(local.default_labels, var.labels)
}

resource "google_storage_bucket" "main" {
  name          = "${var.bucket_config.name}-${var.environment}"
  location      = var.region
  storage_class = var.bucket_config.storage_class
  force_destroy = var.environment != "prod"

  versioning {
    enabled = var.bucket_config.versioning
  }

  labels = local.all_labels
}
```

**outputs.tf**
```hcl
output "bucket_name" {
  description = "Name of the created bucket"
  value       = google_storage_bucket.main.name
}

output "bucket_url" {
  description = "Bucket URL"
  value       = google_storage_bucket.main.url
}

output "bucket_self_link" {
  description = "Bucket self link"
  value       = google_storage_bucket.main.self_link
}

output "environment" {
  description = "Deployed environment"
  value       = var.environment
}
```

**terraform.tfvars.example**
```hcl
# Copy this file to terraform.tfvars and fill in the values
project_id  = "your-project-id"
region      = "europe-west1"
environment = "dev"

bucket_config = {
  name          = "my-application-data"
  storage_class = "STANDARD"
  versioning    = true
}

labels = {
  team    = "platform"
  project = "web-app"
}
```

### Example 2: Complete AWS project

**variables.tf**
```hcl
# ===== Project variables =====
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "eu-west-1"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Valid environment: dev, staging, prod."
  }
}

# ===== S3 bucket variables =====
variable "bucket_name" {
  description = "Base S3 bucket name"
  type        = string

  validation {
    condition     = length(var.bucket_name) >= 3
    error_message = "Bucket name must have at least 3 characters."
  }
}

variable "enable_versioning" {
  description = "Enable bucket versioning"
  type        = bool
  default     = true
}

# ===== Tag variables =====
variable "tags" {
  description = "Tags for resources"
  type        = map(string)
  default     = {}
}

# ===== Network variables =====
variable "vpc_config" {
  description = "VPC configuration"
  type = object({
    cidr_block           = string
    enable_dns_support   = bool
    enable_dns_hostnames = bool
  })
  default = {
    cidr_block           = "10.0.0.0/16"
    enable_dns_support   = true
    enable_dns_hostnames = true
  }
}
```

**main.tf**
```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

locals {
  default_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
  all_tags = merge(local.default_tags, var.tags)
}

# S3 Bucket
resource "aws_s3_bucket" "main" {
  bucket = "${var.bucket_name}-${var.environment}"
  tags   = local.all_tags
}

resource "aws_s3_bucket_versioning" "main" {
  bucket = aws_s3_bucket.main.id

  versioning_configuration {
    status = var.enable_versioning ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_public_access_block" "main" {
  bucket = aws_s3_bucket.main.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_config.cidr_block
  enable_dns_support   = var.vpc_config.enable_dns_support
  enable_dns_hostnames = var.vpc_config.enable_dns_hostnames

  tags = merge(local.all_tags, {
    Name = "vpc-${var.environment}"
  })
}
```

**outputs.tf**
```hcl
# ===== Bucket outputs =====
output "bucket_id" {
  description = "S3 bucket ID"
  value       = aws_s3_bucket.main.id
}

output "bucket_arn" {
  description = "S3 bucket ARN"
  value       = aws_s3_bucket.main.arn
}

output "bucket_domain_name" {
  description = "Bucket domain name"
  value       = aws_s3_bucket.main.bucket_domain_name
}

# ===== VPC outputs =====
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "VPC CIDR block"
  value       = aws_vpc.main.cidr_block
}

# ===== Combined output =====
output "infrastructure_summary" {
  description = "Infrastructure summary"
  value = {
    environment = var.environment
    region      = var.aws_region
    bucket = {
      name = aws_s3_bucket.main.id
      arn  = aws_s3_bucket.main.arn
    }
    vpc = {
      id   = aws_vpc.main.id
      cidr = aws_vpc.main.cidr_block
    }
  }
}
```

---

## Exercises

### Exercise 1: Basic variables

Create a configuration that:

1. Defines variables for: `project_name`, `environment`, and `owner`
2. Uses these variables to create a bucket with a dynamic name
3. Adds the variables as labels/tags to the resource
4. Creates outputs to display the full bucket name

<details>
<summary>View solution</summary>

```hcl
# variables.tf
variable "project_name" {
  description = "Project name"
  type        = string
}

variable "environment" {
  description = "Environment"
  type        = string
  default     = "dev"
}

variable "owner" {
  description = "Resource owner"
  type        = string
}

# main.tf (GCP)
resource "google_storage_bucket" "main" {
  name     = "${var.project_name}-${var.environment}-storage"
  location = "EU"

  labels = {
    project     = var.project_name
    environment = var.environment
    owner       = var.owner
  }
}

# outputs.tf
output "bucket_name" {
  value = google_storage_bucket.main.name
}
```

</details>

### Exercise 2: Validations

Create variables with validations for:

1. `instance_count`: number between 1 and 10
2. `environment`: only allows "dev", "staging", "prod"
3. `email`: must contain "@"

<details>
<summary>View solution</summary>

```hcl
variable "instance_count" {
  type        = number
  description = "Number of instances"

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}

variable "environment" {
  type        = string
  description = "Environment"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be: dev, staging, or prod."
  }
}

variable "email" {
  type        = string
  description = "Owner email"

  validation {
    condition     = can(regex("@", var.email))
    error_message = "Must be a valid email (contain @)."
  }
}
```

</details>

### Exercise 3: Complex variables

Create an `object` type variable to configure an instance with:
- name (string)
- machine type (string)
- disk size (number)
- tags (map of strings)

<details>
<summary>View solution</summary>

```hcl
variable "instance_config" {
  description = "Instance configuration"
  type = object({
    name         = string
    machine_type = string
    disk_size_gb = number
    tags         = map(string)
  })
  default = {
    name         = "web-server"
    machine_type = "e2-medium"
    disk_size_gb = 50
    tags = {
      environment = "dev"
      team        = "platform"
    }
  }
}

# Usage
resource "google_compute_instance" "main" {
  name         = var.instance_config.name
  machine_type = var.instance_config.machine_type
  zone         = "europe-west1-b"

  boot_disk {
    initialize_params {
      size = var.instance_config.disk_size_gb
    }
  }

  labels = var.instance_config.tags
}
```

</details>

---

## 📚 Additional resources

- [Input Variables - Official Documentation](https://www.terraform.io/language/values/variables)
- [Output Values - Official Documentation](https://www.terraform.io/language/values/outputs)
- [Terraform Data Types](https://www.terraform.io/language/expressions/types)
- [Variable Validation](https://www.terraform.io/language/values/variables#custom-validation-rules)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Installation and First Steps](../02-instalacion-primeros-pasos/README_EN.md) | [Terraform State →](../04-estado/README_EN.md) |
