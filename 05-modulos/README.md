# 📘 Lección 05: Módulos

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué son los módulos?](#qué-son-los-módulos)
- [Tipos de módulos](#tipos-de-módulos)
- [Crear un módulo local](#crear-un-módulo-local)
- [Usar módulos](#usar-módulos)
- [Variables de entrada y salida](#variables-de-entrada-y-salida)
- [Módulos del Registry](#módulos-del-registry)
- [Versionado de módulos](#versionado-de-módulos)
- [Mejores prácticas](#mejores-prácticas)
- [Ejemplos prácticos](#ejemplos-prácticos)
- [Ejercicios](#ejercicios)

---

## ¿Qué son los módulos?

Un **módulo** en Terraform es un contenedor para múltiples recursos que se usan juntos. Los módulos permiten:

- ✅ **Reutilizar** código de infraestructura
- ✅ **Organizar** configuraciones complejas
- ✅ **Encapsular** lógica y mejores prácticas
- ✅ **Compartir** configuraciones entre equipos
- ✅ **Abstraer** complejidad

### Analogía

Piensa en los módulos como **funciones** en programación:

```
Programación                    Terraform
─────────────                   ─────────
función()           ───▶        module {}
parámetros          ───▶        variables
return              ───▶        outputs
librería            ───▶        módulo publicado
```

### Estructura básica

```
mi-modulo/
├── main.tf          # Recursos principales
├── variables.tf     # Variables de entrada
├── outputs.tf       # Valores de salida
├── versions.tf      # Versiones de providers
└── README.md        # Documentación
```

---

## Tipos de módulos

### 1. Root Module

Es el directorio de trabajo donde ejecutas `terraform apply`. Siempre existe.

```
mi-proyecto/           # ← Root module
├── main.tf
├── variables.tf
└── outputs.tf
```

### 2. Child Modules (Módulos hijos)

Son módulos llamados desde el root module.

```
mi-proyecto/           # Root module
├── main.tf
├── modules/           # Child modules
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── compute/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
```

### 3. Módulos publicados

Módulos disponibles en el [Terraform Registry](https://registry.terraform.io/).

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 7.0"
}
```

---

## Crear un módulo local

### Ejemplo: Módulo de bucket de almacenamiento

Crearemos un módulo reutilizable para crear buckets con configuraciones estándar.

**Estructura:**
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
  description = "Nombre del bucket"
  type        = string

  validation {
    condition     = length(var.bucket_name) >= 3 && length(var.bucket_name) <= 63
    error_message = "El nombre debe tener entre 3 y 63 caracteres."
  }
}

variable "location" {
  description = "Ubicación del bucket"
  type        = string
  default     = "EU"
}

variable "environment" {
  description = "Entorno (dev, staging, prod)"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "El entorno debe ser: dev, staging o prod."
  }
}

variable "enable_versioning" {
  description = "Habilitar versionado"
  type        = bool
  default     = true
}

variable "lifecycle_rules" {
  description = "Reglas de ciclo de vida"
  type = list(object({
    age_days = number
    action   = string
  }))
  default = []
}

variable "labels" {
  description = "Etiquetas adicionales"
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
  description = "Nombre del bucket"
  value       = google_storage_bucket.this.name
}

output "bucket_url" {
  description = "URL del bucket"
  value       = google_storage_bucket.this.url
}

output "bucket_self_link" {
  description = "Self link del bucket"
  value       = google_storage_bucket.this.self_link
}
```

**modules/storage-bucket/outputs.tf (AWS)**
```hcl
output "bucket_name" {
  description = "Nombre del bucket"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "ARN del bucket"
  value       = aws_s3_bucket.this.arn
}

output "bucket_domain_name" {
  description = "Nombre de dominio del bucket"
  value       = aws_s3_bucket.this.bucket_domain_name
}
```

---

## Usar módulos

### Llamar a un módulo local

```hcl
# main.tf (root module)
module "bucket_datos" {
  source = "./modules/storage-bucket"

  bucket_name       = "mi-app-datos-${var.environment}"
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
    project = "mi-app"
  }
}

module "bucket_logs" {
  source = "./modules/storage-bucket"

  bucket_name       = "mi-app-logs-${var.environment}"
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
    project = "mi-app"
  }
}

# Usar outputs del módulo
output "datos_bucket_url" {
  value = module.bucket_datos.bucket_url
}

output "logs_bucket_url" {
  value = module.bucket_logs.bucket_url
}
```

### Múltiples instancias con for_each

```hcl
variable "buckets" {
  description = "Configuración de buckets"
  type = map(object({
    location          = string
    enable_versioning = bool
    team              = string
  }))
  default = {
    datos = {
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

  bucket_name       = "mi-app-${each.key}-${var.environment}"
  location          = each.value.location
  environment       = var.environment
  enable_versioning = each.value.enable_versioning

  labels = {
    team = each.value.team
  }
}

# Outputs de todos los buckets
output "all_bucket_urls" {
  value = { for k, v in module.buckets : k => v.bucket_url }
}
```

---

## Variables de entrada y salida

### Pasar valores entre módulos

```hcl
# Módulo de red
module "network" {
  source = "./modules/network"

  project_id = var.project_id
  region     = var.region
}

# Módulo de compute que usa outputs de network
module "compute" {
  source = "./modules/compute"

  project_id = var.project_id
  region     = var.region
  
  # Usar outputs del módulo network
  network_id    = module.network.network_id
  subnetwork_id = module.network.subnetwork_id
}

# Módulo de base de datos que usa outputs de network
module "database" {
  source = "./modules/database"

  project_id = var.project_id
  region     = var.region
  
  network_id         = module.network.network_id
  private_ip_address = module.network.private_ip_range
}
```

### Dependencias entre módulos

Terraform detecta dependencias automáticamente, pero puedes hacerlas explícitas:

```hcl
module "database" {
  source = "./modules/database"
  # ...

  # Dependencia explícita
  depends_on = [module.network]
}
```

---

## Módulos del Registry

### Terraform Registry

El [Terraform Registry](https://registry.terraform.io/) contiene módulos verificados y de la comunidad.

### Usar módulos públicos

**GCP - Módulo de VPC:**
```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 9.0"

  project_id   = var.project_id
  network_name = "mi-vpc"

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = "europe-west1"
    }
  ]
}
```

**AWS - Módulo de VPC:**
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "mi-vpc"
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

### Fuentes de módulos

```hcl
# Registry público
module "consul" {
  source  = "hashicorp/consul/aws"
  version = "0.1.0"
}

# GitHub
module "consul" {
  source = "github.com/hashicorp/example"
}

# GitHub con referencia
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

# Directorio local
module "consul" {
  source = "./modules/consul"
}
```

---

## Versionado de módulos

### Especificar versiones

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"         # Versión exacta
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"        # >= 5.0.0, < 6.0.0
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = ">= 5.0, < 6.0" # Rango explícito
}
```

### Versiones desde Git

```hcl
# Usando tags
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=v1.2.0"
}

# Usando branch
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=develop"
}

# Usando commit
module "vpc" {
  source = "git::https://github.com/org/terraform-modules.git//vpc?ref=abc1234"
}
```

---

## Mejores prácticas

### 1. Estructura clara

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

### 2. Documentación

Cada módulo debe incluir:

**README.md**
```markdown
# Módulo Storage Bucket

Crea un bucket de almacenamiento con configuraciones de seguridad estándar.

## Uso

\```hcl
module "bucket" {
  source = "./modules/storage-bucket"

  bucket_name = "mi-bucket"
  environment = "dev"
}
\```

## Variables

| Nombre | Descripción | Tipo | Default | Requerido |
|--------|-------------|------|---------|-----------|
| bucket_name | Nombre del bucket | string | - | sí |
| environment | Entorno | string | - | sí |
| enable_versioning | Habilitar versionado | bool | true | no |

## Outputs

| Nombre | Descripción |
|--------|-------------|
| bucket_url | URL del bucket |
```

### 3. Versionado semántico

```
v1.0.0 → Versión inicial
v1.1.0 → Nueva funcionalidad (compatible)
v1.1.1 → Fix de bugs
v2.0.0 → Cambios incompatibles
```

### 4. Validación de variables

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "El entorno debe ser: dev, staging o prod."
  }
}
```

### 5. Outputs descriptivos

```hcl
output "bucket_url" {
  description = "URL del bucket para acceder a los objetos"
  value       = google_storage_bucket.this.url
}
```

### 6. No hardcodear valores

```hcl
# ❌ Mal
resource "google_storage_bucket" "this" {
  location = "EU"  # Hardcoded
}

# ✅ Bien
resource "google_storage_bucket" "this" {
  location = var.location
}
```

---

## Ejemplos prácticos

### Ejemplo 1: Módulo de instancia de compute

**modules/compute-instance/variables.tf**
```hcl
variable "name" {
  description = "Nombre de la instancia"
  type        = string
}

variable "machine_type" {
  description = "Tipo de máquina"
  type        = string
  default     = "e2-medium"
}

variable "zone" {
  description = "Zona de despliegue"
  type        = string
}

variable "image" {
  description = "Imagen del sistema operativo"
  type        = string
  default     = "debian-cloud/debian-11"
}

variable "network" {
  description = "Red a la que conectar"
  type        = string
}

variable "subnetwork" {
  description = "Subred a la que conectar"
  type        = string
}

variable "tags" {
  description = "Tags de red"
  type        = list(string)
  default     = []
}

variable "labels" {
  description = "Etiquetas"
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
  description = "ID de la instancia"
  value       = google_compute_instance.this.instance_id
}

output "internal_ip" {
  description = "IP interna"
  value       = google_compute_instance.this.network_interface[0].network_ip
}

output "external_ip" {
  description = "IP externa"
  value       = google_compute_instance.this.network_interface[0].access_config[0].nat_ip
}

output "self_link" {
  description = "Self link de la instancia"
  value       = google_compute_instance.this.self_link
}
```

### Ejemplo 2: Usar múltiples módulos juntos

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

# Módulo de red
module "network" {
  source = "./modules/network"

  name       = "mi-app-vpc"
  project_id = var.project_id
  region     = var.region
}

# Módulo de almacenamiento
module "storage" {
  source = "./modules/storage-bucket"

  bucket_name       = "mi-app-data-${var.environment}"
  location          = var.region
  environment       = var.environment
  enable_versioning = true
}

# Múltiples instancias de compute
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
  description = "IPs de los servidores web"
  value       = { for k, v in module.web_servers : k => v.external_ip }
}

output "storage_url" {
  description = "URL del bucket de almacenamiento"
  value       = module.storage.bucket_url
}
```

---

## Ejercicios

### Ejercicio 1: Crear un módulo básico

Crea un módulo que:
1. Cree un bucket con etiquetas estándar
2. Tenga variables para nombre, ubicación y entorno
3. Exporte el nombre y URL del bucket

<details>
<summary>Ver solución</summary>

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

# Uso en main.tf
module "mi_bucket" {
  source = "./modules/simple-bucket"

  name        = "mi-bucket-unico-12345"
  environment = "dev"
}
```

</details>

### Ejercicio 2: Módulo con for_each

Usa el módulo del ejercicio 1 para crear 3 buckets con diferentes configuraciones.

<details>
<summary>Ver solución</summary>

```hcl
variable "buckets" {
  default = {
    datos  = { location = "EU" }
    logs   = { location = "EU" }
    backup = { location = "US" }
  }
}

module "buckets" {
  for_each = var.buckets
  source   = "./modules/simple-bucket"

  name        = "mi-app-${each.key}-12345"
  location    = each.value.location
  environment = "dev"
}

output "bucket_urls" {
  value = { for k, v in module.buckets : k => v.url }
}
```

</details>

### Ejercicio 3: Usar un módulo del Registry

Usa el módulo oficial de VPC de AWS o GCP para crear una red con subredes.

<details>
<summary>Ver solución GCP</summary>

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 9.0"

  project_id   = var.project_id
  network_name = "mi-vpc-ejercicio"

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

## 📚 Recursos adicionales

- [Módulos - Documentación oficial](https://www.terraform.io/language/modules)
- [Terraform Registry](https://registry.terraform.io/)
- [Publicar módulos](https://www.terraform.io/registry/modules/publish)
- [Mejores prácticas para módulos](https://www.terraform.io/language/modules/develop)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Estado de Terraform](../04-estado/README.md) | [Data Sources →](../06-data-sources/README.md) |
