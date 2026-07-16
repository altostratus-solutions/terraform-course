# 📘 Lesson 02: Installation and First Steps

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Installing Terraform](#installing-terraform)
- [Verify installation](#verify-installation)
- [Editor setup](#editor-setup)
- [Credentials configuration](#credentials-configuration)
- [Your first Terraform project](#your-first-terraform-project)
- [Basic Terraform commands](#basic-terraform-commands)
- [Hands-on exercises](#hands-on-exercises)

---

## Installing Terraform

### macOS

#### Option 1: Homebrew (Recommended)

```bash
# Install Terraform
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Update Terraform
brew upgrade hashicorp/tap/terraform
```

#### Option 2: Manual download

```bash
# Download from https://www.terraform.io/downloads
# Extract and move to PATH
sudo mv terraform /usr/local/bin/
```

### Linux (Ubuntu/Debian)

```bash
# Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Terraform
sudo apt update && sudo apt install terraform
```

### Linux (RHEL/CentOS/Fedora)

```bash
# Add the repository
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo

# Install Terraform
sudo yum -y install terraform
```

### Windows

#### Option 1: Chocolatey

```powershell
choco install terraform
```

#### Option 2: Scoop

```powershell
scoop install terraform
```

#### Option 3: Manual download

1. Download the ZIP file from [terraform.io/downloads](https://www.terraform.io/downloads)
2. Extract `terraform.exe`
3. Add the location to the system PATH

---

## Verify installation

```bash
# Check installed version
terraform version

# Expected output:
# Terraform v1.x.x
# on darwin_arm64 (or your platform)
```

```bash
# View available commands
terraform -help

# Help for a specific command
terraform plan -help
```

---

## Editor setup

### Visual Studio Code (Recommended)

Install the official HashiCorp extension:

1. Open VS Code
2. Go to Extensions (Cmd+Shift+X / Ctrl+Shift+X)
3. Search for "HashiCorp Terraform"
4. Install the official extension

**Extension features:**

- ✅ Syntax highlighting
- ✅ Intelligent autocompletion
- ✅ Automatic formatting
- ✅ Code validation
- ✅ Code navigation (Go to Definition)

### Recommended VS Code configuration

Add to your `settings.json`:

```json
{
  "[terraform]": {
    "editor.defaultFormatter": "hashicorp.terraform",
    "editor.formatOnSave": true,
    "editor.formatOnSaveMode": "file"
  },
  "[terraform-vars]": {
    "editor.defaultFormatter": "hashicorp.terraform",
    "editor.formatOnSave": true
  },
  "terraform.experimentalFeatures.validateOnSave": true
}
```

---

## Credentials configuration

### Google Cloud Platform (GCP)

#### Step 1: Install Google Cloud CLI

```bash
# macOS
brew install google-cloud-sdk

# Ubuntu/Debian
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
sudo apt update && sudo apt install google-cloud-cli
```

#### Step 2: Authenticate

```bash
# Log in (opens browser)
gcloud auth login

# Set default project
gcloud config set project YOUR_PROJECT_ID

# Create application credentials (includes Terraform)
gcloud auth application-default login
```

#### Step 3: Verify

```bash
# List accessible projects
gcloud projects list

# View current configuration
gcloud config list
```

### Amazon Web Services (AWS)

#### Step 1: Install AWS CLI

```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

#### Step 2: Configure credentials

```bash
# Interactive setup
aws configure

# It will ask for:
# AWS Access Key ID: YOUR_ACCESS_KEY
# AWS Secret Access Key: YOUR_SECRET_KEY
# Default region name: eu-west-1
# Default output format: json
```

#### Step 3: Verify

```bash
# Verify identity
aws sts get-caller-identity

# List S3 buckets (permission test)
aws s3 ls
```

### Alternative authentication methods

#### Environment variables (GCP)

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your/service-account.json"
export GOOGLE_PROJECT="your-project-id"
```

#### Environment variables (AWS)

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="eu-west-1"
```

> ⚠️ **Security note**: Never include credentials directly in your Terraform code or commit them to Git repositories.

---

## Your first Terraform project

### Project structure

```
my-terraform-project/
├── main.tf           # Main resources
├── variables.tf      # Variable declarations
├── outputs.tf        # Output values
├── providers.tf      # Provider configuration
├── terraform.tfvars  # Variable values (don't commit to Git)
└── .gitignore        # Files to ignore
```

### Example 1: GCP Bucket

Create a directory and the following files:

```bash
mkdir my-first-project && cd my-first-project
```

**providers.tf**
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
```

**variables.tf**
```hcl
variable "project_id" {
  description = "GCP project ID"
  type        = string
}

variable "region" {
  description = "GCP region"
  type        = string
  default     = "europe-west1"
}

variable "bucket_name" {
  description = "Bucket name (must be globally unique)"
  type        = string
}
```

**main.tf**
```hcl
# Create a Cloud Storage bucket
resource "google_storage_bucket" "my_bucket" {
  name          = var.bucket_name
  location      = var.region
  force_destroy = true

  # Lifecycle configuration
  lifecycle_rule {
    condition {
      age = 30  # days
    }
    action {
      type = "Delete"
    }
  }

  # Labels
  labels = {
    environment = "development"
    created_by  = "terraform"
  }
}
```

**outputs.tf**
```hcl
output "bucket_url" {
  description = "URL of the created bucket"
  value       = google_storage_bucket.my_bucket.url
}

output "bucket_self_link" {
  description = "Bucket self link"
  value       = google_storage_bucket.my_bucket.self_link
}
```

**terraform.tfvars**
```hcl
project_id  = "your-project-id"
region      = "europe-west1"
bucket_name = "my-terraform-demo-bucket-12345"  # Change to a unique name
```

**.gitignore**
```
# State files
*.tfstate
*.tfstate.*
.terraform/

# Variables with secrets
terraform.tfvars
*.auto.tfvars

# Logs
crash.log
crash.*.log

# System files
.DS_Store
*.swp
```

### Example 2: AWS Bucket

**providers.tf**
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
  region = var.region
}
```

**variables.tf**
```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "eu-west-1"
}

variable "bucket_name" {
  description = "S3 bucket name (must be globally unique)"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}
```

**main.tf**
```hcl
# Create S3 bucket
resource "aws_s3_bucket" "my_bucket" {
  bucket = var.bucket_name

  tags = {
    Name        = var.bucket_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# Configure versioning
resource "aws_s3_bucket_versioning" "my_bucket_versioning" {
  bucket = aws_s3_bucket.my_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "my_bucket_public_access" {
  bucket = aws_s3_bucket.my_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**outputs.tf**
```hcl
output "bucket_id" {
  description = "S3 bucket ID"
  value       = aws_s3_bucket.my_bucket.id
}

output "bucket_arn" {
  description = "S3 bucket ARN"
  value       = aws_s3_bucket.my_bucket.arn
}

output "bucket_domain_name" {
  description = "Bucket domain name"
  value       = aws_s3_bucket.my_bucket.bucket_domain_name
}
```

**terraform.tfvars**
```hcl
region      = "eu-west-1"
bucket_name = "my-terraform-aws-bucket-12345"  # Change to a unique name
environment = "development"
```

---

## Basic Terraform commands

### terraform init

Initializes the working directory. Downloads providers and configures the backend.

```bash
terraform init
```

**Expected output:**
```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/google versions matching "~> 5.0"...
- Installing hashicorp/google v5.x.x...
- Installed hashicorp/google v5.x.x

Terraform has been successfully initialized!
```

### terraform validate

Validates syntax and configuration.

```bash
terraform validate

# Expected output:
# Success! The configuration is valid.
```

### terraform fmt

Formats `.tf` files according to the standard style.

```bash
# Format files
terraform fmt

# Format recursively
terraform fmt -recursive

# View changes without applying
terraform fmt -check -diff
```

### terraform plan

Shows the changes that will be applied.

```bash
terraform plan
```

**Expected output:**
```
Terraform will perform the following actions:

  # google_storage_bucket.my_bucket will be created
  + resource "google_storage_bucket" "my_bucket" {
      + force_destroy = true
      + id            = (known after apply)
      + location      = "EUROPE-WEST1"
      + name          = "my-terraform-demo-bucket-12345"
      + url           = (known after apply)
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### terraform apply

Applies changes to the infrastructure.

```bash
# Apply with confirmation
terraform apply

# Apply without confirmation (use with caution)
terraform apply -auto-approve
```

### terraform show

Shows the current state.

```bash
terraform show
```

### terraform output

Shows output values.

```bash
# All outputs
terraform output

# A specific output
terraform output bucket_url

# Output in JSON format
terraform output -json
```

### terraform destroy

Destroys all managed infrastructure.

```bash
# Destroy with confirmation
terraform destroy

# Destroy without confirmation (use with extreme caution)
terraform destroy -auto-approve
```

### Command summary

| Command | Description |
|---------|-------------|
| `terraform init` | Initialize the project |
| `terraform validate` | Validate configuration |
| `terraform fmt` | Format code |
| `terraform plan` | Show pending changes |
| `terraform apply` | Apply changes |
| `terraform show` | Show state |
| `terraform output` | Show output values |
| `terraform destroy` | Destroy infrastructure |

---

## Hands-on exercises

### Exercise 1: Create your first GCP bucket

1. Create a new directory `exercise-gcp`
2. Copy the files from Example 1 (GCP)
3. Modify `terraform.tfvars` with your project and a unique bucket name
4. Run:
   ```bash
   terraform init
   terraform validate
   terraform plan
   terraform apply
   ```
5. Verify in the GCP console that the bucket exists
6. Destroy the resources:
   ```bash
   terraform destroy
   ```

### Exercise 2: Create your first AWS bucket

1. Create a new directory `exercise-aws`
2. Copy the files from Example 2 (AWS)
3. Modify `terraform.tfvars` with a unique bucket name
4. Run the Terraform commands
5. Verify in the AWS console that the bucket exists
6. Destroy the resources

### Exercise 3: Modify existing resources

1. Using exercise 1 or 2, apply the initial configuration
2. Modify `main.tf` to add a new label:
   ```hcl
   labels = {
     environment = "development"
     created_by  = "terraform"
     exercise    = "lesson02"  # New label
   }
   ```
3. Run `terraform plan` and observe the changes
4. Apply the changes with `terraform apply`
5. Destroy the resources

### Exercise 4: Explore common errors

Try to cause these errors and observe the messages:

1. **Duplicate bucket name**: Use a bucket name that already exists
2. **Incorrect credentials**: Temporarily modify your credentials
3. **Syntax error**: Remove a closing brace `}` from a file
4. **Undefined variable**: Delete a variable from `terraform.tfvars`

> 💡 **Tip**: Understanding Terraform error messages will help you debug problems faster in the future.

---

## 📚 Additional resources

- [terraform init documentation](https://www.terraform.io/cli/commands/init)
- [terraform plan documentation](https://www.terraform.io/cli/commands/plan)
- [terraform apply documentation](https://www.terraform.io/cli/commands/apply)
- [GCP Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Introduction to Terraform](../01-introduccion/README_EN.md) | [Variables and Outputs →](../03-variables-outputs/README_EN.md) |
