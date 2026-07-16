# 📘 Lesson 06: Data Sources

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What are Data Sources?](#what-are-data-sources)
- [Basic syntax](#basic-syntax)
- [Data Sources vs Resources](#data-sources-vs-resources)
- [Common GCP Data Sources](#common-gcp-data-sources)
- [Common AWS Data Sources](#common-aws-data-sources)
- [Filtering and searching](#filtering-and-searching)
- [Practical use cases](#practical-use-cases)
- [Best practices](#best-practices)
- [Exercises](#exercises)

---

## What are Data Sources?

**Data Sources** allow Terraform to query information from resources that exist outside of its management. They are read-only and used to:

- ✅ Get information from existing resources
- ✅ Reference manually created infrastructure
- ✅ Connect with resources from other Terraform states
- ✅ Query dynamic data (AMIs, images, zones)

### Analogy

```
Resources              →  CREATE, UPDATE, DELETE
Data Sources           →  READ only
```

### Conceptual diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    YOUR CONFIGURATION                        │
│                                                              │
│  data "google_compute_network" "existing" {                  │
│    name = "my-existing-vpc"                                  │
│  }                                                           │
│                                                              │
│  resource "google_compute_instance" "server" {               │
│    network = data.google_compute_network.existing.self_link  │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ QUERY (READ)
┌─────────────────────────────────────────────────────────────┐
│                 EXISTING INFRASTRUCTURE                      │
│                                                              │
│  [VPC: my-existing-vpc]  ←── Created manually or by         │
│                              another Terraform project       │
└─────────────────────────────────────────────────────────────┘
```

---

## Basic syntax

### Data Source structure

```hcl
data "resource_type" "local_name" {
  # Arguments to identify the resource
  filter1 = "value1"
  filter2 = "value2"
}
```

### Reference a Data Source

```hcl
# Syntax: data.<type>.<name>.<attribute>
data.google_compute_network.existing.self_link
data.aws_vpc.main.id
```

### Basic GCP example

```hcl
# Query an existing network
data "google_compute_network" "existing_vpc" {
  name    = "default"
  project = var.project_id
}

# Use the queried information
resource "google_compute_instance" "server" {
  name         = "my-server"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network = data.google_compute_network.existing_vpc.self_link
  }
}
```

### Basic AWS example

```hcl
# Query an existing VPC
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["my-production-vpc"]
  }
}

# Use the queried information
resource "aws_subnet" "new_subnet" {
  vpc_id     = data.aws_vpc.existing.id
  cidr_block = "10.0.100.0/24"

  tags = {
    Name = "new-subnet"
  }
}
```

---

## Data Sources vs Resources

| Aspect | Resource | Data Source |
|--------|----------|-------------|
| **Operation** | CRUD (Create, Read, Update, Delete) | Read only |
| **Management** | Terraform manages lifecycle | Query only |
| **State** | Saved in state | Saved in state (data only) |
| **Prefix** | `resource` | `data` |
| **Reference syntax** | `type.name.attribute` | `data.type.name.attribute` |

### When to use each

```hcl
# RESOURCE: When Terraform should manage the resource
resource "google_storage_bucket" "new" {
  name     = "my-new-bucket"
  location = "EU"
}

# DATA SOURCE: When the resource already exists
data "google_storage_bucket" "existing" {
  name = "manually-created-bucket"
}
```

---

## Common GCP Data Sources

### Current project

```hcl
# Get current project information
data "google_project" "current" {}

output "project_number" {
  value = data.google_project.current.number
}

output "project_id" {
  value = data.google_project.current.project_id
}
```

### Current client (service account)

```hcl
# Get authenticated client information
data "google_client_config" "current" {}

output "access_token" {
  value     = data.google_client_config.current.access_token
  sensitive = true
}

output "region" {
  value = data.google_client_config.current.region
}
```

### Available zones

```hcl
# List available zones in a region
data "google_compute_zones" "available" {
  region = "europe-west1"
}

output "zones" {
  value = data.google_compute_zones.available.names
}

# Use the first available zone
resource "google_compute_instance" "server" {
  zone = data.google_compute_zones.available.names[0]
  # ...
}
```

### Compute Engine image

```hcl
# Get the latest Debian image
data "google_compute_image" "debian" {
  family  = "debian-11"
  project = "debian-cloud"
}

resource "google_compute_instance" "server" {
  # ...
  boot_disk {
    initialize_params {
      image = data.google_compute_image.debian.self_link
    }
  }
}
```

### Existing network and subnet

```hcl
# Query existing VPC
data "google_compute_network" "vpc" {
  name    = "my-vpc"
  project = var.project_id
}

# Query existing subnet
data "google_compute_subnetwork" "subnet" {
  name    = "my-subnet"
  region  = "europe-west1"
  project = var.project_id
}

output "vpc_self_link" {
  value = data.google_compute_network.vpc.self_link
}

output "subnet_cidr" {
  value = data.google_compute_subnetwork.subnet.ip_cidr_range
}
```

### Service Account

```hcl
# Query existing service account
data "google_service_account" "existing" {
  account_id = "my-service-account"
}

# Use in a resource
resource "google_compute_instance" "server" {
  # ...
  service_account {
    email  = data.google_service_account.existing.email
    scopes = ["cloud-platform"]
  }
}
```

### Secret Manager

```hcl
# Query an existing secret
data "google_secret_manager_secret_version" "db_password" {
  secret = "database-password"
}

# Use the secret value
resource "google_sql_user" "user" {
  name     = "admin"
  instance = google_sql_database_instance.main.name
  password = data.google_secret_manager_secret_version.db_password.secret_data
}
```

---

## Common AWS Data Sources

### Current account and region

```hcl
# Current account information
data "aws_caller_identity" "current" {}

# Current region
data "aws_region" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}

output "region" {
  value = data.aws_region.current.name
}
```

### Availability zones

```hcl
# List available AZs
data "aws_availability_zones" "available" {
  state = "available"
}

output "azs" {
  value = data.aws_availability_zones.available.names
}

# Create subnets in each AZ
resource "aws_subnet" "private" {
  count             = length(data.aws_availability_zones.available.names)
  vpc_id            = aws_vpc.main.id
  availability_zone = data.aws_availability_zones.available.names[count.index]
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
}
```

### Most recent AMI

```hcl
# Get the most recent Amazon Linux 2 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

### Existing VPC

```hcl
# By ID
data "aws_vpc" "by_id" {
  id = "vpc-12345678"
}

# By tag
data "aws_vpc" "by_tag" {
  filter {
    name   = "tag:Name"
    values = ["production-vpc"]
  }
}

# Default VPC
data "aws_vpc" "default" {
  default = true
}
```

### Subnets

```hcl
# All subnets in a VPC
data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }

  tags = {
    Tier = "private"
  }
}

# Details of a specific subnet
data "aws_subnet" "selected" {
  id = data.aws_subnets.private.ids[0]
}
```

### Security Group

```hcl
# Query existing security group
data "aws_security_group" "existing" {
  filter {
    name   = "group-name"
    values = ["my-web-sg"]
  }

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }
}

resource "aws_instance" "server" {
  # ...
  vpc_security_group_ids = [data.aws_security_group.existing.id]
}
```

### IAM Role and Policy

```hcl
# Query existing IAM role
data "aws_iam_role" "existing" {
  name = "my-existing-role"
}

# Query policy document
data "aws_iam_policy_document" "s3_access" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:ListBucket"
    ]
    resources = [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ]
  }
}

resource "aws_iam_policy" "s3_policy" {
  name   = "s3-access-policy"
  policy = data.aws_iam_policy_document.s3_access.json
}
```

### Secrets Manager

```hcl
# Query existing secret
data "aws_secretsmanager_secret" "db_credentials" {
  name = "prod/database/credentials"
}

data "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = data.aws_secretsmanager_secret.db_credentials.id
}

# Decode JSON secret
locals {
  db_credentials = jsondecode(data.aws_secretsmanager_secret_version.db_credentials.secret_string)
}

resource "aws_db_instance" "database" {
  username = local.db_credentials.username
  password = local.db_credentials.password
  # ...
}
```

---

## Filtering and searching

### AWS filters

```hcl
# Multiple filters
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "root-device-type"
    values = ["ebs"]
  }
}
```

### GCP filters

```hcl
# Filter instances by label
data "google_compute_instance" "web_servers" {
  name    = "web-server-1"
  zone    = "europe-west1-b"
  project = var.project_id
}

# Filter images
data "google_compute_image" "custom" {
  family  = "my-custom-family"
  project = var.project_id
}
```

### Using expressions with filters

```hcl
# Get subnets and filter with for
data "aws_subnets" "all" {
  filter {
    name   = "vpc-id"
    values = [var.vpc_id]
  }
}

locals {
  # Get only the first 3 IDs
  subnet_ids = slice(data.aws_subnets.all.ids, 0, 3)
}
```

---

## Practical use cases

### Case 1: Connect to existing infrastructure

```hcl
# Scenario: Deploy in a VPC created by another team

# Query existing VPC
data "google_compute_network" "shared_vpc" {
  name    = "shared-vpc-production"
  project = "networking-project"
}

data "google_compute_subnetwork" "app_subnet" {
  name    = "applications-subnet"
  region  = var.region
  project = "networking-project"
}

# Create instance in the shared network
resource "google_compute_instance" "app_server" {
  name         = "my-app-server"
  machine_type = "e2-medium"
  zone         = "${var.region}-b"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network    = data.google_compute_network.shared_vpc.self_link
    subnetwork = data.google_compute_subnetwork.app_subnet.self_link
  }
}
```

### Case 2: Use the latest available image

```hcl
# Always use the latest Amazon Linux 2 AMI
data "aws_ami" "latest_amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = data.aws_ami.latest_amazon_linux.id
  instance_type = "t3.micro"
}
```

### Case 3: Distribute resources across all AZs

```hcl
# Get all available AZs
data "aws_availability_zones" "available" {
  state = "available"
}

# Create a subnet in each AZ
resource "aws_subnet" "private" {
  count             = length(data.aws_availability_zones.available.names)
  vpc_id            = aws_vpc.main.id
  availability_zone = data.aws_availability_zones.available.names[count.index]
  cidr_block        = cidrsubnet(var.vpc_cidr, 4, count.index)

  tags = {
    Name = "private-${data.aws_availability_zones.available.names[count.index]}"
  }
}
```

### Case 4: Get secrets securely

```hcl
# GCP - Secret Manager
data "google_secret_manager_secret_version" "api_key" {
  secret  = "api-key-production"
  version = "latest"
}

# AWS - Secrets Manager
data "aws_secretsmanager_secret_version" "api_key" {
  secret_id = "prod/api/key"
}

# Use in configuration
resource "google_cloud_run_service" "api" {
  # ...
  template {
    spec {
      containers {
        env {
          name  = "API_KEY"
          value = data.google_secret_manager_secret_version.api_key.secret_data
        }
      }
    }
  }
}
```

### Case 5: Cross-project references

```hcl
# Query resources from another Terraform state
data "terraform_remote_state" "networking" {
  backend = "gcs"
  config = {
    bucket = "terraform-state-bucket"
    prefix = "networking/production"
  }
}

# Use outputs from the other state
resource "google_compute_instance" "app" {
  # ...
  network_interface {
    network    = data.terraform_remote_state.networking.outputs.vpc_self_link
    subnetwork = data.terraform_remote_state.networking.outputs.subnet_self_link
  }
}
```

---

## Best practices

### 1. Use data sources for external resources

```hcl
# ✅ Good: Resources we don't manage
data "aws_vpc" "shared" {
  tags = { Name = "shared-vpc" }
}

# ❌ Bad: Using data source for something we should manage
# data "aws_s3_bucket" "my_bucket" { ... }
# resource "aws_s3_bucket_policy" "policy" { ... }
```

### 2. Handle errors when resource doesn't exist

```hcl
# Use count to make data source optional
data "aws_vpc" "existing" {
  count = var.use_existing_vpc ? 1 : 0

  filter {
    name   = "tag:Name"
    values = [var.existing_vpc_name]
  }
}

# Conditional reference
locals {
  vpc_id = var.use_existing_vpc ? data.aws_vpc.existing[0].id : aws_vpc.new[0].id
}
```

### 3. Document external dependencies

```hcl
# ===== EXTERNAL DEPENDENCIES =====
# This project depends on:
# - VPC "shared-vpc" in project "networking-prod"
# - Subnet "app-subnet" in the same VPC
# - Service Account "app-sa" in this project

data "google_compute_network" "shared" {
  name    = "shared-vpc"
  project = "networking-prod"
}
```

### 4. Use outputs to expose important data

```hcl
output "vpc_info" {
  description = "Queried VPC information"
  value = {
    id         = data.aws_vpc.main.id
    cidr_block = data.aws_vpc.main.cidr_block
    tags       = data.aws_vpc.main.tags
  }
}
```

### 5. Avoid circular dependencies

```hcl
# ❌ Bad: Circular dependency
# data "aws_instance" "server" {
#   filter {
#     name   = "tag:Name"
#     values = [aws_instance.server.tags["Name"]]  # References itself
#   }
# }
```

---

## Exercises

### Exercise 1: Query existing VPC

Create a configuration that:
1. Queries the default VPC
2. Lists all its subnets
3. Shows the information as outputs

<details>
<summary>View AWS solution</summary>

```hcl
# Default VPC
data "aws_vpc" "default" {
  default = true
}

# VPC subnets
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# Details of each subnet
data "aws_subnet" "details" {
  for_each = toset(data.aws_subnets.default.ids)
  id       = each.value
}

output "vpc_info" {
  value = {
    id         = data.aws_vpc.default.id
    cidr_block = data.aws_vpc.default.cidr_block
  }
}

output "subnets" {
  value = {
    for id, subnet in data.aws_subnet.details : id => {
      cidr_block        = subnet.cidr_block
      availability_zone = subnet.availability_zone
    }
  }
}
```

</details>

### Exercise 2: Get the latest image

Write a configuration that gets the latest Ubuntu 22.04 image and uses it to create an instance.

<details>
<summary>View AWS solution</summary>

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "ubuntu-server"
  }
}

output "ami_info" {
  value = {
    id   = data.aws_ami.ubuntu.id
    name = data.aws_ami.ubuntu.name
  }
}
```

</details>

### Exercise 3: Create subnets in all AZs

Create private subnets in all availability zones of a region.

<details>
<summary>View AWS solution</summary>

```hcl
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "multi-az-vpc"
  }
}

resource "aws_subnet" "private" {
  count             = length(data.aws_availability_zones.available.names)
  vpc_id            = aws_vpc.main.id
  availability_zone = data.aws_availability_zones.available.names[count.index]
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)

  tags = {
    Name = "private-${data.aws_availability_zones.available.names[count.index]}"
    Tier = "private"
  }
}

output "subnet_info" {
  value = {
    for idx, subnet in aws_subnet.private : 
    data.aws_availability_zones.available.names[idx] => subnet.cidr_block
  }
}
```

</details>

---

## 📚 Additional resources

- [Data Sources - Official Documentation](https://www.terraform.io/language/data-sources)
- [GCP Data Sources](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [AWS Data Sources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [terraform_remote_state](https://www.terraform.io/language/state/remote-state-data)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Modules](../05-modulos/README_EN.md) | [Expressions and Functions →](../07-expresiones-funciones/README_EN.md) |
