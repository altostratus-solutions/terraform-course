# 📘 Lección 09: Backends Remotos

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué son los backends?](#qué-son-los-backends)
- [Backend local vs remoto](#backend-local-vs-remoto)
- [Configurar backend en GCS](#configurar-backend-en-gcs)
- [Configurar backend en S3](#configurar-backend-en-s3)
- [State locking](#state-locking)
- [Migrar state entre backends](#migrar-state-entre-backends)
- [Partial configuration](#partial-configuration)
- [Mejores prácticas](#mejores-prácticas)
- [Ejercicios prácticos](#ejercicios-prácticos)

---

## ¿Qué son los backends?

Un **backend** en Terraform define dónde se almacena el archivo de estado (state) y cómo se ejecutan las operaciones.

### Funciones de un backend

```
┌─────────────────────────────────────────────────────────────┐
│                      BACKEND                                 │
├─────────────────────────────────────────────────────────────┤
│  1. Almacenar el state                                       │
│  2. State locking (prevenir modificaciones concurrentes)     │
│  3. Ejecutar operaciones remotamente (algunos backends)      │
└─────────────────────────────────────────────────────────────┘
```

### Backends disponibles

| Backend | Provider | Locking | Descripción |
|---------|----------|---------|-------------|
| `local` | - | ❌ | Por defecto, archivo local |
| `s3` | AWS | ✅ (DynamoDB) | Amazon S3 |
| `gcs` | GCP | ✅ | Google Cloud Storage |
| `azurerm` | Azure | ✅ | Azure Blob Storage |
| `remote` | HashiCorp | ✅ | Terraform Cloud/Enterprise |
| `http` | - | ❌ | HTTP endpoint |
| `consul` | HashiCorp | ✅ | HashiCorp Consul |

---

## Backend local vs remoto

### Backend local (por defecto)

```hcl
# Por defecto, Terraform usa backend local
# El state se guarda en ./terraform.tfstate

terraform {
  # backend "local" es implícito
}
```

**Problemas del backend local:**

- ❌ No hay locking (riesgo de corrupción)
- ❌ No hay colaboración en equipo
- ❌ No hay backup automático
- ❌ Datos sensibles en disco local

### Backend remoto (recomendado)

```hcl
terraform {
  backend "gcs" {
    bucket = "mi-terraform-state"
    prefix = "proyecto/entorno"
  }
}
```

**Ventajas del backend remoto:**

- ✅ State locking automático
- ✅ Colaboración en equipo
- ✅ Versionado y backup
- ✅ Encriptación
- ✅ Acceso controlado (IAM)

---

## Configurar backend en GCS

### Paso 1: Crear el bucket

```hcl
# bootstrap/main.tf
# Este archivo se ejecuta una vez para crear el bucket de state

provider "google" {
  project = var.project_id
  region  = var.region
}

# Bucket para el state
resource "google_storage_bucket" "terraform_state" {
  name          = "${var.project_id}-terraform-state"
  location      = "EU"
  force_destroy = false

  # Versionado obligatorio para recuperación
  versioning {
    enabled = true
  }

  # Encriptación con clave gestionada por Google
  encryption {
    default_kms_key_name = null  # Usa encriptación por defecto de Google
  }

  # Prevenir eliminación accidental
  lifecycle {
    prevent_destroy = true
  }

  # Reglas de ciclo de vida para versiones antiguas
  lifecycle_rule {
    condition {
      num_newer_versions = 5
    }
    action {
      type = "Delete"
    }
  }

  # Etiquetas
  labels = {
    purpose    = "terraform-state"
    managed_by = "terraform"
  }
}

# IAM para el bucket (opcional pero recomendado)
resource "google_storage_bucket_iam_member" "terraform_state" {
  bucket = google_storage_bucket.terraform_state.name
  role   = "roles/storage.objectAdmin"
  member = "serviceAccount:${var.terraform_sa_email}"
}

output "bucket_name" {
  value = google_storage_bucket.terraform_state.name
}
```

### Paso 2: Configurar el backend

```hcl
# terraform.tf o backend.tf
terraform {
  required_version = ">= 1.0.0"

  backend "gcs" {
    bucket = "mi-proyecto-terraform-state"
    prefix = "produccion/infraestructura"
  }

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}
```

### Paso 3: Inicializar

```bash
# Inicializar con el nuevo backend
terraform init

# Si ya tenías un state local, Terraform preguntará si quieres migrarlo
# Do you want to copy existing state to the new backend?
# Enter a value: yes
```

### Estructura de prefijos recomendada

```
bucket: mi-proyecto-terraform-state/
├── produccion/
│   ├── networking/default.tfstate
│   ├── compute/default.tfstate
│   └── database/default.tfstate
├── staging/
│   ├── networking/default.tfstate
│   └── compute/default.tfstate
└── desarrollo/
    └── full-stack/default.tfstate
```

---

## Configurar backend en S3

### Paso 1: Crear infraestructura para el state

```hcl
# bootstrap/main.tf
provider "aws" {
  region = var.region
}

# Bucket S3 para el state
resource "aws_s3_bucket" "terraform_state" {
  bucket = "${var.project_name}-terraform-state"

  tags = {
    Name       = "Terraform State"
    Purpose    = "terraform-state"
    ManagedBy  = "terraform"
  }
}

# Habilitar versionado
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Encriptación server-side
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

# Bloquear acceso público
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Tabla DynamoDB para locking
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

### Paso 2: Configurar el backend

```hcl
# terraform.tf o backend.tf
terraform {
  required_version = ">= 1.0.0"

  backend "s3" {
    bucket         = "mi-proyecto-terraform-state"
    key            = "produccion/infraestructura/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "mi-proyecto-terraform-locks"
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### Opciones adicionales del backend S3

```hcl
backend "s3" {
  bucket         = "mi-bucket-state"
  key            = "path/to/terraform.tfstate"
  region         = "eu-west-1"
  
  # Encriptación
  encrypt        = true
  kms_key_id     = "alias/terraform-state"  # KMS key personalizada
  
  # Locking con DynamoDB
  dynamodb_table = "terraform-locks"
  
  # Perfil de AWS (si no usas el default)
  profile        = "terraform-admin"
  
  # Assume role (para cross-account)
  role_arn       = "arn:aws:iam::123456789012:role/TerraformRole"
  
  # Workspace key prefix
  workspace_key_prefix = "workspaces"
}
```

---

## State locking

### ¿Qué es el state locking?

El **state locking** previene que múltiples procesos modifiquen el state simultáneamente.

```
Sin locking:                    Con locking:
┌────────┐   ┌────────┐         ┌────────┐   ┌────────┐
│Usuario1│   │Usuario2│         │Usuario1│   │Usuario2│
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
      CONFLICTO!                 UNLOCK ─────────▶ LOCK
                                                 │
                                                 ▼
                                              proceed
```

### GCS Locking (automático)

GCS tiene locking incorporado automáticamente. No necesitas configuración adicional.

```hcl
backend "gcs" {
  bucket = "mi-terraform-state"
  prefix = "proyecto"
  # Locking está habilitado automáticamente
}
```

### S3 Locking (requiere DynamoDB)

```hcl
# La tabla DynamoDB debe existir
backend "s3" {
  bucket         = "mi-terraform-state"
  key            = "terraform.tfstate"
  region         = "eu-west-1"
  dynamodb_table = "terraform-locks"  # Requerido para locking
}
```

### Forzar desbloqueo

Si un proceso falla y deja el lock activo:

```bash
# Ver información del lock
terraform force-unlock LOCK_ID

# Ejemplo
terraform force-unlock "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

> ⚠️ **Advertencia**: Solo usa `force-unlock` si estás seguro de que no hay otra operación en curso.

---

## Migrar state entre backends

### De local a remoto

```bash
# 1. Configura el nuevo backend en terraform.tf
# backend "gcs" { ... }

# 2. Inicializa con migración
terraform init -migrate-state

# Terraform preguntará:
# Do you want to copy existing state to the new backend?
# Enter a value: yes
```

### De un remoto a otro

```bash
# 1. Pull del state actual
terraform state pull > backup.tfstate

# 2. Cambia la configuración del backend

# 3. Inicializa con migración
terraform init -migrate-state

# O si prefieres hacerlo manualmente:
terraform init -reconfigure
terraform state push backup.tfstate
```

### Sin migración automática

```bash
# Si solo quieres empezar fresh (perder el state anterior)
terraform init -reconfigure
```

---

## Partial configuration

La **partial configuration** permite no hardcodear valores sensibles en el código.

### Usando archivos de configuración

```hcl
# backend.tf
terraform {
  backend "s3" {
    # Estos valores se proporcionarán durante init
  }
}
```

```bash
# backend.hcl
bucket         = "mi-bucket-state"
key            = "produccion/terraform.tfstate"
region         = "eu-west-1"
dynamodb_table = "terraform-locks"
encrypt        = true
```

```bash
# Inicializar con el archivo de configuración
terraform init -backend-config=backend.hcl
```

### Usando flags de línea de comandos

```bash
terraform init \
  -backend-config="bucket=mi-bucket-state" \
  -backend-config="key=produccion/terraform.tfstate" \
  -backend-config="region=eu-west-1" \
  -backend-config="dynamodb_table=terraform-locks" \
  -backend-config="encrypt=true"
```

### Usando variables de entorno (GCS)

```bash
export GOOGLE_BACKEND_CREDENTIALS="/path/to/credentials.json"
terraform init
```

### Ejemplo completo de partial config

**backend.tf**
```hcl
terraform {
  backend "s3" {
    # Solo la key está hardcoded, el resto viene de backend config
    key = "infraestructura/terraform.tfstate"
  }
}
```

**environments/production.backend.hcl**
```hcl
bucket         = "produccion-terraform-state"
region         = "eu-west-1"
dynamodb_table = "produccion-terraform-locks"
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
# Para producción
terraform init -backend-config=environments/production.backend.hcl

# Para staging
terraform init -backend-config=environments/staging.backend.hcl
```

---

## Mejores prácticas

### 1. Siempre usa backend remoto para producción

```hcl
# ✅ Producción
terraform {
  backend "gcs" {
    bucket = "prod-terraform-state"
    prefix = "production"
  }
}

# ❌ Solo para desarrollo local
# backend "local" { }
```

### 2. Habilita versionado en el bucket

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

### 3. Habilita encriptación

```hcl
# S3
encrypt = true

# Con KMS personalizada
kms_key_id = "alias/terraform-state"
```

### 4. Usa prefijos/keys descriptivos

```hcl
# ✅ Bien
backend "gcs" {
  prefix = "proyecto-web/produccion/networking"
}

# ❌ Mal
backend "gcs" {
  prefix = "state"
}
```

### 5. Habilita locking

```hcl
# S3: Siempre incluye DynamoDB
dynamodb_table = "terraform-locks"

# GCS: Automático
```

### 6. Restringe acceso con IAM

```hcl
# GCP
resource "google_storage_bucket_iam_binding" "state" {
  bucket = google_storage_bucket.state.name
  role   = "roles/storage.objectAdmin"
  members = [
    "serviceAccount:terraform@proyecto.iam.gserviceaccount.com",
  ]
}

# AWS
resource "aws_s3_bucket_policy" "state" {
  bucket = aws_s3_bucket.state.id
  policy = data.aws_iam_policy_document.state.json
}
```

### 7. Separa states por componente/entorno

```
# Estructura recomendada
├── networking/
│   └── terraform.tfstate
├── compute/
│   └── terraform.tfstate
├── database/
│   └── terraform.tfstate
└── monitoring/
    └── terraform.tfstate
```

### 8. Haz backups regulares

```bash
# Script de backup
terraform state pull > backup-$(date +%Y%m%d-%H%M%S).tfstate
```

---

## Ejercicios prácticos

### Ejercicio 1: Configurar backend GCS

1. Crea un bucket de GCS manualmente o con Terraform
2. Configura el backend en un proyecto existente
3. Migra el state local al remoto
4. Verifica que el state está en GCS

<details>
<summary>Ver solución</summary>

```hcl
# terraform.tf
terraform {
  backend "gcs" {
    bucket = "mi-proyecto-terraform-state"
    prefix = "ejercicio-01"
  }

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# Ejecutar
# terraform init -migrate-state
```

</details>

### Ejercicio 2: Configurar backend S3 con DynamoDB

1. Crea el bucket S3 y tabla DynamoDB
2. Configura el backend con locking
3. Verifica el locking ejecutando dos terraform plan simultáneos

<details>
<summary>Ver solución</summary>

```hcl
# terraform.tf
terraform {
  backend "s3" {
    bucket         = "mi-proyecto-terraform-state"
    key            = "ejercicio-02/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "mi-proyecto-terraform-locks"
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Para probar el locking:
# Terminal 1: terraform plan
# Terminal 2: terraform plan (debería esperar o mostrar error de lock)
```

</details>

### Ejercicio 3: Partial configuration

Crea una configuración que permita usar diferentes backends para dev y prod.

<details>
<summary>Ver solución</summary>

```hcl
# backend.tf
terraform {
  backend "s3" {
    key = "mi-app/terraform.tfstate"
    # bucket, region, dynamodb_table vienen de -backend-config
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
# Uso
terraform init -backend-config=config/dev.backend.hcl
# o
terraform init -backend-config=config/prod.backend.hcl
```

</details>

---

## 📚 Recursos adicionales

- [Backend Configuration](https://www.terraform.io/language/settings/backends/configuration)
- [Backend S3](https://www.terraform.io/language/settings/backends/s3)
- [Backend GCS](https://www.terraform.io/language/settings/backends/gcs)
- [State Locking](https://www.terraform.io/language/state/locking)
- [Partial Configuration](https://www.terraform.io/language/settings/backends/configuration#partial-configuration)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Condicionales y Bucles](../08-condicionales-bucles/README.md) | [Workspaces →](../10-workspaces/README.md) |
