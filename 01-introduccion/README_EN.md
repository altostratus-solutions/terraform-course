# 📘 Lesson 01: Introduction to Terraform and Infrastructure as Code

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What is Infrastructure as Code (IaC)?](#what-is-infrastructure-as-code-iac)
- [What is Terraform?](#what-is-terraform)
- [Benefits of using Terraform](#benefits-of-using-terraform)
- [Terraform Architecture](#terraform-architecture)
- [HashiCorp Configuration Language (HCL)](#hashicorp-configuration-language-hcl)
- [Terraform vs other tools](#terraform-vs-other-tools)
- [Hands-on exercise](#hands-on-exercise)

---

## What is Infrastructure as Code (IaC)?

**Infrastructure as Code (IaC)** is the practice of managing and provisioning technology infrastructure through machine-readable configuration files, rather than through manual processes or interactive tools.

### The traditional problem

Imagine you need to set up a web server. Traditionally, you would do something like:

1. Access the AWS/GCP console
2. Click on "Create instance"
3. Select the machine type
4. Configure network, security, etc.
5. Click "Create"

**Problems with this approach?**

- ❌ Not easily reproducible
- ❌ No change history
- ❌ Prone to human error
- ❌ Difficult to scale
- ❌ No code review

### The solution: IaC

With IaC, you describe your infrastructure in text files:

```hcl
# This is code that describes a server
resource "google_compute_instance" "web_server" {
  name         = "my-web-server"
  machine_type = "e2-micro"
  zone         = "europe-west1-b"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network = "default"
  }
}
```

**Advantages:**

- ✅ Versionable with Git
- ✅ 100% reproducible
- ✅ Automatic documentation
- ✅ Reviewable by the team
- ✅ Automatable in CI/CD

---

## What is Terraform?

**Terraform** is an open-source tool developed by HashiCorp that allows you to define, create, and manage infrastructure declaratively.

### Main features

| Feature | Description |
|---------|-------------|
| **Declarative** | You describe the desired state, not the steps to get there |
| **Multi-cloud** | Supports AWS, GCP, Azure, and 3000+ providers |
| **State** | Maintains a record of the current state of your infrastructure |
| **Execution plan** | Shows changes before applying them |
| **Resource graph** | Automatically manages dependencies |

### Basic workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   WRITE     │ ──▶ │    PLAN     │ ──▶ │   APPLY     │
│   (Code)    │     │  (Preview)  │     │  (Execute)  │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. **Write**: You write your configuration in `.tf` files
2. **Plan**: Terraform calculates what changes need to be made
3. **Apply**: Terraform executes the changes on your infrastructure

---

## Benefits of using Terraform

### 1. Versioned infrastructure

```bash
# Your infrastructure lives in Git
git log --oneline
a1b2c3d Add load balancer
e4f5g6h Increase instances to 3
i7j8k9l Initial server configuration
```

### 2. Reusability with modules

```hcl
# You can create reusable modules
module "web_server" {
  source = "./modules/web-server"
  
  name          = "production"
  instances     = 3
  machine_type  = "e2-standard-2"
}
```

### 3. Multi-cloud and hybrid

```hcl
# In the same project you can manage multiple clouds
provider "google" {
  project = "my-gcp-project"
}

provider "aws" {
  region = "eu-west-1"
}

# Resources in GCP
resource "google_storage_bucket" "data" {
  name     = "my-gcp-data"
  location = "EU"
}

# Resources in AWS
resource "aws_s3_bucket" "backup" {
  bucket = "my-aws-backups"
}
```

### 4. Drift detection

Terraform can detect if someone has manually modified the infrastructure:

```bash
$ terraform plan
# Terraform will detect manual changes and inform you
```

---

## Terraform Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    TERRAFORM CORE                         │
│  ┌─────────────────┐  ┌─────────────────┐               │
│  │ Configuration   │  │ State           │               │
│  │ Parser          │  │ Manager         │               │
│  └────────┬────────┘  └────────┬────────┘               │
│           │                     │                        │
│           ▼                     ▼                        │
│  ┌──────────────────────────────────────────┐           │
│  │           Execution Engine                │           │
│  │  (Plan, Apply, Destroy, Import, etc.)     │           │
│  └──────────────────────────────────────────┘           │
└────────────────────────┬─────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────┐
│                     PROVIDERS                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │   AWS    │  │   GCP    │  │  Azure   │  │   ...    │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
└───────┼─────────────┼─────────────┼─────────────┼────────┘
        │             │             │             │
        ▼             ▼             ▼             ▼
┌──────────────────────────────────────────────────────────┐
│                  CLOUD PROVIDERS / APIs                   │
└──────────────────────────────────────────────────────────┘
```

### Key components

1. **Terraform Core**: Main engine that processes configuration
2. **Providers**: Plugins that allow interaction with cloud APIs
3. **State**: File that stores the current state of infrastructure
4. **Configuration**: `.tf` files with your infrastructure code

---

## HashiCorp Configuration Language (HCL)

Terraform uses **HCL** (HashiCorp Configuration Language), a language designed to be readable by both humans and machines.

### Basic syntax

```hcl
# This is a comment

# Configuration block
block "type" "name" {
  argument = "value"
  
  nested_block {
    another_argument = 123
  }
}
```

### Real example with GCP

```hcl
# Provider configuration
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# Google Cloud provider
provider "google" {
  project = "my-project-id"
  region  = "europe-west1"
}

# Resource: Cloud Storage bucket
resource "google_storage_bucket" "my_bucket" {
  name          = "my-unique-bucket-123456"
  location      = "EU"
  force_destroy = true

  versioning {
    enabled = true
  }

  labels = {
    environment = "development"
    team        = "platform"
  }
}
```

### Real example with AWS

```hcl
# Provider configuration
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# AWS provider
provider "aws" {
  region = "eu-west-1"
}

# Resource: S3 bucket
resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-123456"

  tags = {
    Environment = "development"
    Team        = "platform"
  }
}

# S3 versioning configuration
resource "aws_s3_bucket_versioning" "my_bucket_versioning" {
  bucket = aws_s3_bucket.my_bucket.id
  
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Data types in HCL

```hcl
# String
name = "my-server"

# Number
port = 8080

# Boolean
enabled = true

# List
zones = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]

# Map
tags = {
  environment = "production"
  team        = "backend"
}
```

---

## Terraform vs other tools

| Feature | Terraform | CloudFormation | Pulumi | Ansible |
|---------|-----------|----------------|--------|---------|
| **Type** | Declarative | Declarative | Imperative/Declarative | Imperative |
| **Multi-cloud** | ✅ Yes | ❌ AWS only | ✅ Yes | ✅ Yes |
| **Language** | HCL | YAML/JSON | Python/TypeScript/Go | YAML |
| **State** | File | Managed by AWS | File/Cloud | Stateless |
| **Learning curve** | Medium | Medium | High | Low |
| **Config management** | ❌ No | ❌ No | ❌ No | ✅ Yes |

### When to use Terraform?

- ✅ You need to manage infrastructure across multiple clouds
- ✅ You want a simple, IaC-specific language
- ✅ You need an execution plan before applying changes
- ✅ Your team doesn't want to learn a full programming language

### When to consider alternatives?

- If you only use AWS and prefer native integration → CloudFormation
- If your team prefers Python/TypeScript → Pulumi
- If you need configuration management → Ansible + Terraform

---

## Hands-on exercise

### Objective

Familiarize yourself with HCL syntax by writing basic configurations (without executing them yet).

### Exercise 1: Analyze this code

Read the following code and answer the questions:

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = "example-project"
  region  = "europe-west1"
}

resource "google_compute_network" "my_network" {
  name                    = "main-network"
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "my_subnet" {
  name          = "web-subnet"
  ip_cidr_range = "10.0.1.0/24"
  region        = "europe-west1"
  network       = google_compute_network.my_network.id
}
```

**Questions:**

1. What version of the Google provider is being used?
2. In which region will the resources be deployed?
3. What is the IP range of the subnet?
4. How is the network referenced from the subnet resource?

<details>
<summary>View answers</summary>

1. Version 5.x (the `~>` means "compatible with 5.0 and higher minor versions")
2. `europe-west1`
3. `10.0.1.0/24` (256 IP addresses)
4. Using `google_compute_network.my_network.id` - this creates an implicit dependency

</details>

### Exercise 2: Write your first configuration

Create a file called `practice.tf` with:

1. A `terraform` block that requires the AWS provider version 5.x
2. A `provider` block for AWS in the `eu-west-1` region
3. An `aws_s3_bucket` resource with:
   - Name: `my-first-terraform-bucket-YOURNAME`
   - Tags: `Environment = "practice"` and `Course = "terraform"`

<details>
<summary>View solution</summary>

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_s3_bucket" "my_first_bucket" {
  bucket = "my-first-terraform-bucket-yourname"

  tags = {
    Environment = "practice"
    Course      = "terraform"
  }
}
```

</details>

---

## 📚 Additional resources

- [Official Terraform Documentation](https://www.terraform.io/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [HashiCorp Learn - Terraform](https://learn.hashicorp.com/terraform)
- [Terraform: Up & Running (Book)](https://www.terraformupandrunning.com/)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Back to index](../README_EN.md) | [Installation and First Steps →](../02-instalacion-primeros-pasos/README_EN.md) |
