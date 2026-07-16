# 📘 Lección 10: Workspaces

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué son los Workspaces?](#qué-son-los-workspaces)
- [Workspace por defecto](#workspace-por-defecto)
- [Comandos de workspaces](#comandos-de-workspaces)
- [Usar workspaces en configuraciones](#usar-workspaces-en-configuraciones)
- [Workspaces con backends remotos](#workspaces-con-backends-remotos)
- [Workspaces vs directorios separados](#workspaces-vs-directorios-separados)
- [Patrones de uso](#patrones-de-uso)
- [Mejores prácticas](#mejores-prácticas)
- [Ejemplos prácticos](#ejemplos-prácticos)
- [Ejercicios](#ejercicios)

---

## ¿Qué son los Workspaces?

Los **Workspaces** permiten gestionar múltiples estados (states) de la misma configuración de Terraform. Son útiles para:

- ✅ Gestionar múltiples entornos (dev, staging, prod)
- ✅ Crear instancias paralelas de infraestructura
- ✅ Probar cambios sin afectar producción
- ✅ Mantener un solo conjunto de código

### Diagrama conceptual

```
┌─────────────────────────────────────────────────────────────┐
│                  MISMA CONFIGURACIÓN (.tf)                   │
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

## Workspace por defecto

Terraform siempre tiene un workspace llamado `default`:

```bash
$ terraform workspace list
* default
```

El asterisco (*) indica el workspace activo.

---

## Comandos de workspaces

### Listar workspaces

```bash
terraform workspace list
```

**Salida:**
```
  default
* dev
  staging
  prod
```

### Crear workspace

```bash
# Crear y cambiar a nuevo workspace
terraform workspace new dev

# Salida:
# Created and switched to workspace "dev"!
```

### Seleccionar workspace

```bash
terraform workspace select prod

# Salida:
# Switched to workspace "prod".
```

### Mostrar workspace actual

```bash
terraform workspace show

# Salida:
# dev
```

### Eliminar workspace

```bash
# Primero cambiar a otro workspace
terraform workspace select default

# Eliminar workspace (debe estar vacío o usar -force)
terraform workspace delete dev

# Con recursos existentes
terraform workspace delete -force dev
```

### Resumen de comandos

| Comando | Descripción |
|---------|-------------|
| `terraform workspace list` | Listar todos los workspaces |
| `terraform workspace new NAME` | Crear nuevo workspace |
| `terraform workspace select NAME` | Cambiar a workspace |
| `terraform workspace show` | Mostrar workspace actual |
| `terraform workspace delete NAME` | Eliminar workspace |

---

## Usar workspaces en configuraciones

### Variable terraform.workspace

La variable `terraform.workspace` contiene el nombre del workspace actual:

```hcl
# Usar en tags
resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type

  tags = {
    Name        = "server-${terraform.workspace}"
    Environment = terraform.workspace
  }
}
```

### Condicionales basados en workspace

```hcl
locals {
  # Configuración por entorno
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

  # Obtener configuración del workspace actual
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

### Nombres de recursos únicos

```hcl
# Bucket con nombre único por workspace
resource "aws_s3_bucket" "data" {
  bucket = "mi-empresa-${terraform.workspace}-data"

  tags = {
    Environment = terraform.workspace
  }
}

# GCS
resource "google_storage_bucket" "data" {
  name     = "mi-proyecto-${terraform.workspace}-data"
  location = "EU"

  labels = {
    environment = terraform.workspace
  }
}
```

### Validar workspaces permitidos

```hcl
locals {
  allowed_workspaces = ["dev", "staging", "prod"]
  
  # Fallar si el workspace no está en la lista
  validate_workspace = (
    contains(local.allowed_workspaces, terraform.workspace)
    ? true
    : tobool("ERROR: Workspace '${terraform.workspace}' no permitido. Usa: ${join(", ", local.allowed_workspaces)}")
  )
}
```

---

## Workspaces con backends remotos

### S3 Backend

Con S3, cada workspace tiene su propio archivo de state:

```hcl
terraform {
  backend "s3" {
    bucket = "mi-terraform-state"
    key    = "proyecto/terraform.tfstate"
    region = "eu-west-1"
    
    # Prefijo para workspaces
    workspace_key_prefix = "workspaces"
  }
}
```

**Estructura resultante:**
```
mi-terraform-state/
├── proyecto/terraform.tfstate              # workspace "default"
└── workspaces/
    ├── dev/proyecto/terraform.tfstate      # workspace "dev"
    ├── staging/proyecto/terraform.tfstate  # workspace "staging"
    └── prod/proyecto/terraform.tfstate     # workspace "prod"
```

### GCS Backend

```hcl
terraform {
  backend "gcs" {
    bucket = "mi-terraform-state"
    prefix = "proyecto"
  }
}
```

**Estructura resultante:**
```
mi-terraform-state/
└── proyecto/
    ├── default.tfstate    # workspace "default"
    ├── dev.tfstate        # workspace "dev"
    ├── staging.tfstate    # workspace "staging"
    └── prod.tfstate       # workspace "prod"
```

---

## Workspaces vs directorios separados

### Opción 1: Workspaces

```
proyecto/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars   # Valores comunes
```

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
terraform apply
```

**Ventajas:**
- ✅ Un solo conjunto de código
- ✅ Fácil de mantener
- ✅ Menor duplicación

**Desventajas:**
- ❌ Todas las configuraciones deben ser parametrizables
- ❌ Riesgo de aplicar en workspace equivocado
- ❌ Difícil si dev y prod son muy diferentes

### Opción 2: Directorios separados

```
infraestructura/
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

**Ventajas:**
- ✅ Aislamiento completo
- ✅ Configuraciones específicas por entorno
- ✅ Difícil cometer errores de entorno

**Desventajas:**
- ❌ Más duplicación de código
- ❌ Más mantenimiento
- ❌ Cambios deben replicarse

### Recomendación

| Escenario | Recomendación |
|-----------|---------------|
| Entornos casi idénticos | Workspaces |
| Entornos muy diferentes | Directorios separados |
| Equipo pequeño | Workspaces |
| Múltiples equipos | Directorios separados |
| Desarrollo rápido | Workspaces |
| Alta seguridad/compliance | Directorios separados |

---

## Patrones de uso

### Patrón 1: Entornos de desarrollo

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

### Patrón 2: Feature branches

```bash
# Crear workspace para feature
terraform workspace new feature-login

# Desarrollar y probar
terraform apply

# Cuando termine, limpiar
terraform destroy
terraform workspace select default
terraform workspace delete feature-login
```

### Patrón 3: Multi-región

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

### Patrón 4: Multi-cliente (SaaS)

```hcl
variable "clients" {
  default = {
    cliente-a = {
      domain = "clientea.example.com"
      tier   = "enterprise"
    }
    cliente-b = {
      domain = "clienteb.example.com"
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

## Mejores prácticas

### 1. Nombra los workspaces de forma clara

```bash
# ✅ Bien
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# ❌ Mal
terraform workspace new 1
terraform workspace new test123
```

### 2. Usa workspace en nombres de recursos

```hcl
# ✅ Bien
resource "aws_s3_bucket" "data" {
  bucket = "empresa-${terraform.workspace}-data"
}

# ❌ Mal (conflicto entre workspaces)
resource "aws_s3_bucket" "data" {
  bucket = "empresa-data"
}
```

### 3. Valida el workspace antes de aplicar

```hcl
# Prevenir ejecución en workspace equivocado
locals {
  is_prod = terraform.workspace == "prod"
}

resource "aws_instance" "server" {
  # Pedir confirmación adicional para producción
  count = local.is_prod ? var.prod_instance_count : var.default_instance_count
}
```

### 4. Documenta los workspaces disponibles

```markdown
# README.md

## Workspaces

| Workspace | Descripción | Región |
|-----------|-------------|--------|
| dev | Desarrollo | eu-west-1 |
| staging | Pre-producción | eu-west-1 |
| prod | Producción | eu-west-1 |
```

### 5. Configura CI/CD con workspaces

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
      - run: terraform apply  # Sin -auto-approve para producción
```

### 6. Evita usar el workspace "default"

```hcl
# Fallar si se usa default
locals {
  check_workspace = (
    terraform.workspace != "default"
    ? true
    : tobool("ERROR: No uses el workspace 'default'. Crea uno específico.")
  )
}
```

---

## Ejemplos prácticos

### Ejemplo 1: Infraestructura multi-entorno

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

### Ejemplo 2: Script de despliegue

```bash
#!/bin/bash
# deploy.sh

ENVIRONMENT=$1

if [ -z "$ENVIRONMENT" ]; then
  echo "Uso: ./deploy.sh <environment>"
  echo "Environments: dev, staging, prod"
  exit 1
fi

# Validar environment
if [[ ! "$ENVIRONMENT" =~ ^(dev|staging|prod)$ ]]; then
  echo "Error: Environment debe ser dev, staging o prod"
  exit 1
fi

# Seleccionar workspace
terraform workspace select $ENVIRONMENT || terraform workspace new $ENVIRONMENT

# Plan
echo "=== PLAN para $ENVIRONMENT ==="
terraform plan -out=tfplan

# Pedir confirmación para prod
if [ "$ENVIRONMENT" == "prod" ]; then
  read -p "¿Aplicar a PRODUCCIÓN? (yes/no): " CONFIRM
  if [ "$CONFIRM" != "yes" ]; then
    echo "Cancelado"
    exit 0
  fi
fi

# Apply
terraform apply tfplan
```

---

## Ejercicios

### Ejercicio 1: Crear workspaces básicos

1. Crea tres workspaces: dev, staging, prod
2. En cada uno, crea un bucket S3 con nombre único por workspace
3. Lista los workspaces y verifica

<details>
<summary>Ver solución</summary>

```hcl
# main.tf
resource "aws_s3_bucket" "data" {
  bucket = "mi-empresa-${terraform.workspace}-ejercicio"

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
# Crear workspaces
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Desplegar en cada uno
for ws in dev staging prod; do
  terraform workspace select $ws
  terraform apply -auto-approve
done

# Listar
terraform workspace list
```

</details>

### Ejercicio 2: Configuración condicional

Crea una configuración donde:
- En dev: 1 instancia t3.micro
- En staging: 2 instancias t3.small
- En prod: 3 instancias m5.large

<details>
<summary>Ver solución</summary>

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

## 📚 Recursos adicionales

- [Workspaces - Documentación oficial](https://www.terraform.io/language/state/workspaces)
- [terraform.workspace](https://www.terraform.io/language/state/workspaces#current-workspace-interpolation)
- [When to use workspaces](https://www.terraform.io/language/state/workspaces#when-to-use-multiple-workspaces)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Backends Remotos](../09-backends-remotos/README.md) | [Provisioners →](../11-provisioners/README.md) |
