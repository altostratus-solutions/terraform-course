# 📘 Lección 13: Mejores Prácticas

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [Estructura de proyectos](#estructura-de-proyectos)
- [Convenciones de nombres](#convenciones-de-nombres)
- [Gestión de secretos](#gestión-de-secretos)
- [Organización del código](#organización-del-código)
- [Versionado y pinning](#versionado-y-pinning)
- [Seguridad](#seguridad)
- [Colaboración en equipo](#colaboración-en-equipo)
- [Testing](#testing)
- [Rendimiento](#rendimiento)
- [Checklist de producción](#checklist-de-producción)

---

## Estructura de proyectos

### Proyecto pequeño (single-environment)

```
proyecto/
├── main.tf              # Recursos principales
├── variables.tf         # Declaración de variables
├── outputs.tf           # Valores de salida
├── providers.tf         # Configuración de providers
├── versions.tf          # Versiones requeridas
├── terraform.tfvars     # Valores de variables (no commitear)
├── terraform.tfvars.example  # Ejemplo de valores
├── .gitignore
└── README.md
```

### Proyecto mediano (multi-environment)

```
proyecto/
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/
│   │   └── ...
│   └── database/
│       └── ...
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
├── .gitignore
└── README.md
```

### Proyecto grande (enterprise)

```
infrastructure/
├── modules/                          # Módulos reutilizables
│   ├── networking/
│   ├── compute/
│   ├── database/
│   ├── security/
│   └── monitoring/
├── live/                             # Configuraciones desplegadas
│   ├── shared/                       # Recursos compartidos
│   │   ├── dns/
│   │   ├── iam/
│   │   └── networking/
│   ├── dev/
│   │   ├── app/
│   │   ├── database/
│   │   └── monitoring/
│   ├── staging/
│   │   └── ...
│   └── prod/
│       ├── eu-west-1/
│       │   ├── app/
│       │   ├── database/
│       │   └── cdn/
│       └── us-east-1/
│           └── ...
├── scripts/                          # Scripts auxiliares
│   ├── bootstrap.sh
│   └── deploy.sh
├── docs/                             # Documentación
├── .github/
│   └── workflows/
│       └── terraform.yml
├── .gitignore
├── Makefile
└── README.md
```

---

## Convenciones de nombres

### Recursos

```hcl
# ✅ Bien: snake_case, descriptivo, singular
resource "aws_instance" "web_server" { }
resource "google_storage_bucket" "application_data" { }
resource "aws_security_group" "database_access" { }

# ❌ Mal: camelCase, genérico, abreviaturas
resource "aws_instance" "webServer" { }
resource "google_storage_bucket" "bucket1" { }
resource "aws_security_group" "sg" { }
```

### Variables

```hcl
# ✅ Bien: descriptivas, con type y description
variable "instance_type" {
  description = "Tipo de instancia EC2"
  type        = string
  default     = "t3.micro"
}

variable "database_password" {
  description = "Contraseña de la base de datos"
  type        = string
  sensitive   = true
}

# ❌ Mal: sin descripción, nombres genéricos
variable "x" { }
variable "var1" { }
```

### Nombres de recursos en la nube

```hcl
# Patrón recomendado: {proyecto}-{entorno}-{componente}-{recurso}
locals {
  name_prefix = "${var.project}-${var.environment}"
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs"
  # Resultado: "mi-app-prod-logs"
}

resource "google_compute_instance" "api" {
  name = "${local.name_prefix}-api-server"
  # Resultado: "mi-app-prod-api-server"
}
```

### Outputs

```hcl
# ✅ Bien: formato {recurso}_{atributo}
output "vpc_id" {
  description = "ID de la VPC principal"
  value       = aws_vpc.main.id
}

output "database_endpoint" {
  description = "Endpoint de conexión a la base de datos"
  value       = aws_db_instance.main.endpoint
}
```

### Archivos

```
# Convención de archivos
main.tf          # Recursos principales (o separar por componente)
variables.tf     # Declaraciones de variables
outputs.tf       # Outputs
providers.tf     # Providers y backend
versions.tf      # Versiones requeridas
locals.tf        # Valores locales
data.tf          # Data sources

# Separar por componente en proyectos grandes
networking.tf    # VPC, subredes, rutas
compute.tf       # Instancias, ASG
database.tf      # RDS, CloudSQL
security.tf      # Security groups, IAM
monitoring.tf    # CloudWatch, alertas
```

---

## Gestión de secretos

### ❌ NUNCA hacer esto

```hcl
# NUNCA hardcodear secretos
variable "db_password" {
  default = "MiContraseñaSecreta123!"  # ❌ ¡NUNCA!
}

provider "aws" {
  access_key = "AKIAIOSFODNN7EXAMPLE"   # ❌ ¡NUNCA!
  secret_key = "wJalrXUtnFEMI/K7MDENG"  # ❌ ¡NUNCA!
}
```

### ✅ Opciones seguras

#### 1. Variables de entorno

```bash
export TF_VAR_db_password="valor-seguro"
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
```

#### 2. Gestores de secretos

```hcl
# GCP Secret Manager
data "google_secret_manager_secret_version" "db_password" {
  secret = "database-password"
}

# AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "prod/database/password"
}

# Usar el secreto
resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db_password.secret_string
}
```

#### 3. Archivos .tfvars no versionados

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

resource "aws_db_instance" "main" {
  password = data.vault_generic_secret.database.data["password"]
}
```

### Proteger el state

```hcl
# El state contiene secretos en texto plano
# SIEMPRE:
# 1. Backend remoto encriptado
backend "s3" {
  encrypt = true
  kms_key_id = "alias/terraform-state"
}

# 2. IAM restringido
# 3. Versionado habilitado
# 4. NUNCA commitear el state
```

---

## Organización del código

### Separar providers de recursos

```hcl
# providers.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket = "mi-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "eu-west-1"
  }
}

provider "aws" {
  region = var.aws_region
  
  default_tags {
    tags = local.common_tags
  }
}
```

### Usar locals para lógica compleja

```hcl
# locals.tf
locals {
  # Tags comunes
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
    Owner       = var.owner
  }

  # Configuración por entorno
  env_config = {
    dev  = { instance_type = "t3.micro", replicas = 1 }
    prod = { instance_type = "m5.large", replicas = 3 }
  }

  # Selección de configuración
  config = local.env_config[var.environment]

  # Nombres
  name_prefix = "${var.project_name}-${var.environment}"
}
```

### Un recurso por bloque, un propósito por archivo

```hcl
# ✅ Bien: claro y organizado
# networking.tf
resource "aws_vpc" "main" { ... }
resource "aws_subnet" "public" { ... }
resource "aws_subnet" "private" { ... }

# compute.tf
resource "aws_instance" "web" { ... }
resource "aws_autoscaling_group" "web" { ... }
```

---

## Versionado y pinning

### Versión de Terraform

```hcl
terraform {
  # ✅ Restringir versión de Terraform
  required_version = ">= 1.5.0, < 2.0.0"
}
```

### Versiones de providers

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.30"  # ✅ Permite patches, bloquea major/minor
    }
    google = {
      source  = "hashicorp/google"
      version = "5.10.0"   # ✅ Versión exacta para producción
    }
  }
}
```

### Versiones de módulos

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"  # ✅ Versión exacta
}
```

### Lock file

```bash
# terraform.lock.hcl se genera automáticamente
# ✅ SIEMPRE commitear este archivo
git add .terraform.lock.hcl
```

---

## Seguridad

### Principio de mínimo privilegio

```hcl
# ✅ Permisos específicos
resource "aws_iam_role_policy" "app" {
  policy = jsonencode({
    Statement = [{
      Effect = "Allow"
      Action = [
        "s3:GetObject",
        "s3:PutObject"
      ]
      Resource = ["${aws_s3_bucket.data.arn}/*"]
    }]
  })
}

# ❌ Permisos demasiado amplios
resource "aws_iam_role_policy" "app" {
  policy = jsonencode({
    Statement = [{
      Effect   = "Allow"
      Action   = ["*"]
      Resource = ["*"]
    }]
  })
}
```

### Encriptación por defecto

```hcl
# S3 con encriptación
resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

# GCS con encriptación
resource "google_storage_bucket" "data" {
  name = "my-data"
  encryption {
    default_kms_key_name = google_kms_crypto_key.terraform.id
  }
}
```

### Bloquear acceso público

```hcl
# AWS S3
resource "aws_s3_bucket_public_access_block" "data" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# GCP
resource "google_storage_bucket" "data" {
  name                        = "my-data"
  public_access_prevention    = "enforced"
  uniform_bucket_level_access = true
}
```

### Herramientas de escaneo

```bash
# tfsec - Escaneo de seguridad
tfsec .

# checkov - Compliance scanning
checkov -d .

# terrascan - Policy as Code
terrascan scan

# trivy - Vulnerability scanning
trivy config .
```

---

## Colaboración en equipo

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

- [ ] ¿`terraform plan` no tiene cambios inesperados?
- [ ] ¿Variables sensibles marcadas como `sensitive = true`?
- [ ] ¿Providers y módulos con versiones fijadas?
- [ ] ¿Nombres de recursos descriptivos?
- [ ] ¿Outputs documentados?
- [ ] ¿Tests actualizados?
- [ ] ¿Documentación actualizada?

### Makefile para equipos

```makefile
.PHONY: init plan apply destroy fmt validate lint

ENV ?= dev

init:
	cd environments/$(ENV) && terraform init

plan:
	cd environments/$(ENV) && terraform plan -out=tfplan

apply:
	cd environments/$(ENV) && terraform apply tfplan

destroy:
	cd environments/$(ENV) && terraform destroy

fmt:
	terraform fmt -recursive

validate:
	terraform validate

lint:
	tflint --recursive
	tfsec .

docs:
	terraform-docs markdown table . > TERRAFORM_DOCS.md
```

---

## Testing

### terraform validate

```bash
# Validación básica de sintaxis
terraform validate
```

### terraform plan como test

```bash
# Plan sin aplicar = test de integración
terraform plan -detailed-exitcode
# Exit code 0: No changes
# Exit code 1: Error
# Exit code 2: Changes present
```

### Terratest (Go)

```go
// test/terraform_test.go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestS3Bucket(t *testing.T) {
    terraformOptions := &terraform.Options{
        TerraformDir: "../environments/test",
    }

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    bucketName := terraform.Output(t, terraformOptions, "bucket_name")
    assert.Contains(t, bucketName, "test")
}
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

  assert {
    condition     = aws_s3_bucket_versioning.main.versioning_configuration[0].status == "Enabled"
    error_message = "Versioning should be enabled"
  }
}
```

---

## Rendimiento

### Paralelismo

```bash
# Aumentar paralelismo (default: 10)
terraform apply -parallelism=20

# Reducir si hay rate limiting
terraform apply -parallelism=5
```

### Targets para aplicar parcialmente

```bash
# Solo aplicar un recurso específico
terraform apply -target=aws_instance.web

# Solo aplicar un módulo
terraform apply -target=module.networking
```

### Dividir states grandes

```
# En lugar de un monolito:
# ❌ Un state con 500 recursos

# ✅ Múltiples states pequeños:
networking/    → 20 recursos
compute/       → 30 recursos
database/      → 10 recursos
monitoring/    → 15 recursos
```

### Refresh selectivo

```bash
# Desactivar refresh (si sabes que no hay cambios manuales)
terraform plan -refresh=false

# Refresh solo de un recurso
terraform apply -refresh-only -target=aws_instance.web
```

---

## Checklist de producción

### Antes de desplegar a producción

- [ ] **State**: Backend remoto con encriptación y locking
- [ ] **Versiones**: Terraform, providers y módulos fijados
- [ ] **Seguridad**: Sin secretos en código, mínimo privilegio
- [ ] **Validación**: `terraform validate` + linters pasando
- [ ] **Plan**: Revisado por al menos una persona
- [ ] **Backup**: State con versionado habilitado
- [ ] **Recuperación**: Plan de rollback documentado
- [ ] **Monitoring**: Alertas configuradas
- [ ] **Documentación**: README actualizado
- [ ] **CI/CD**: Pipeline configurado y probado
- [ ] **Tags**: Todos los recursos etiquetados
- [ ] **prevent_destroy**: Recursos críticos protegidos

### lifecycle para recursos críticos

```hcl
resource "aws_db_instance" "production" {
  # ...

  lifecycle {
    prevent_destroy = true  # Evita eliminación accidental
  }
}

resource "google_storage_bucket" "critical_data" {
  # ...

  lifecycle {
    prevent_destroy = true
  }
}
```

---

## 📚 Recursos adicionales

- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Google Cloud Terraform Best Practices](https://cloud.google.com/docs/terraform/best-practices-for-terraform)
- [AWS Terraform Best Practices](https://aws-ia.github.io/standards-terraform/)
- [tfsec](https://aquasecurity.github.io/tfsec/)
- [Terratest](https://terratest.gruntwork.io/)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Import de Recursos](../12-import/README.md) | [CI/CD con Terraform →](../14-cicd/README.md) |
