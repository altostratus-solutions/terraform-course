# 📘 Lección 03: Variables y Outputs

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [Introducción a las variables](#introducción-a-las-variables)
- [Tipos de variables](#tipos-de-variables)
- [Declaración de variables](#declaración-de-variables)
- [Asignación de valores](#asignación-de-valores)
- [Precedencia de variables](#precedencia-de-variables)
- [Variables sensibles](#variables-sensibles)
- [Variables de validación](#variables-de-validación)
- [Outputs](#outputs)
- [Ejemplos prácticos](#ejemplos-prácticos)
- [Ejercicios](#ejercicios)

---

## Introducción a las variables

Las **variables** en Terraform permiten parametrizar tu configuración, haciendo que sea reutilizable y flexible. En lugar de codificar valores directamente, puedes usar variables para:

- ✅ Reutilizar configuraciones en diferentes entornos
- ✅ Mantener valores sensibles fuera del código
- ✅ Facilitar la colaboración en equipo
- ✅ Documentar los parámetros esperados

### Sin variables vs con variables

**❌ Sin variables (código rígido):**
```hcl
resource "google_storage_bucket" "bucket" {
  name     = "mi-bucket-produccion"
  location = "europe-west1"
}
```

**✅ Con variables (código flexible):**
```hcl
resource "google_storage_bucket" "bucket" {
  name     = var.bucket_name
  location = var.region
}
```

---

## Tipos de variables

Terraform soporta varios tipos de datos para variables:

### Tipos primitivos

```hcl
# String (cadena de texto)
variable "nombre" {
  type    = string
  default = "mi-recurso"
}

# Number (número)
variable "cantidad_instancias" {
  type    = number
  default = 3
}

# Bool (booleano)
variable "habilitar_logs" {
  type    = bool
  default = true
}
```

### Tipos complejos

#### List (Lista)

Una colección ordenada de valores del mismo tipo.

```hcl
variable "zonas_disponibilidad" {
  type    = list(string)
  default = ["europe-west1-b", "europe-west1-c", "europe-west1-d"]
}

# Uso
resource "google_compute_instance" "servidor" {
  zone = var.zonas_disponibilidad[0]  # Primera zona
}
```

#### Set (Conjunto)

Similar a list, pero sin duplicados y sin orden específico.

```hcl
variable "puertos_permitidos" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

#### Map (Mapa)

Colección de pares clave-valor.

```hcl
variable "etiquetas" {
  type = map(string)
  default = {
    entorno = "desarrollo"
    equipo  = "plataforma"
    proyecto = "web"
  }
}

# Uso
resource "google_storage_bucket" "bucket" {
  labels = var.etiquetas
}
```

#### Object (Objeto)

Estructura con atributos nombrados de diferentes tipos.

```hcl
variable "configuracion_servidor" {
  type = object({
    nombre       = string
    tipo_maquina = string
    disco_gb     = number
    habilitado   = bool
  })
  default = {
    nombre       = "web-server"
    tipo_maquina = "e2-medium"
    disco_gb     = 50
    habilitado   = true
  }
}

# Uso
resource "google_compute_instance" "servidor" {
  name         = var.configuracion_servidor.nombre
  machine_type = var.configuracion_servidor.tipo_maquina
}
```

#### Tuple (Tupla)

Lista con tipos específicos en cada posición.

```hcl
variable "configuracion_red" {
  type    = tuple([string, number, bool])
  default = ["10.0.0.0/16", 3, true]
}

# configuracion_red[0] = "10.0.0.0/16" (string)
# configuracion_red[1] = 3 (number)
# configuracion_red[2] = true (bool)
```

### Tipo any

Acepta cualquier tipo de valor.

```hcl
variable "configuracion_flexible" {
  type    = any
  default = "puede ser cualquier cosa"
}
```

---

## Declaración de variables

Las variables se declaran en bloques `variable`:

```hcl
variable "nombre_variable" {
  description = "Descripción de la variable"
  type        = string
  default     = "valor por defecto"
  sensitive   = false
  nullable    = true

  validation {
    condition     = length(var.nombre_variable) > 0
    error_message = "El nombre no puede estar vacío."
  }
}
```

### Atributos de una variable

| Atributo | Descripción | Obligatorio |
|----------|-------------|-------------|
| `description` | Descripción legible | Recomendado |
| `type` | Tipo de dato | Recomendado |
| `default` | Valor por defecto | Opcional |
| `sensitive` | Ocultar en logs | Opcional |
| `nullable` | Permite valor null | Opcional |
| `validation` | Reglas de validación | Opcional |

### Ejemplos de declaraciones

**Variable obligatoria (sin default):**
```hcl
variable "project_id" {
  description = "ID del proyecto de GCP"
  type        = string
}
```

**Variable con valor por defecto:**
```hcl
variable "region" {
  description = "Región de despliegue"
  type        = string
  default     = "europe-west1"
}
```

**Variable con validación:**
```hcl
variable "environment" {
  description = "Entorno de despliegue"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "El entorno debe ser: dev, staging o prod."
  }
}
```

---

## Asignación de valores

Hay varias formas de asignar valores a las variables, ordenadas por prioridad (de menor a mayor):

### 1. Valores por defecto (en variable)

```hcl
variable "region" {
  default = "europe-west1"
}
```

### 2. Archivo terraform.tfvars

```hcl
# terraform.tfvars
project_id = "mi-proyecto-gcp"
region     = "europe-west1"
environment = "produccion"
```

### 3. Archivos *.auto.tfvars

Cualquier archivo que termine en `.auto.tfvars` se carga automáticamente.

```hcl
# produccion.auto.tfvars
environment = "prod"
replicas    = 5
```

### 4. Archivo específico con -var-file

```bash
terraform apply -var-file="entornos/produccion.tfvars"
```

```hcl
# entornos/produccion.tfvars
environment = "prod"
replicas    = 10
```

### 5. Variables de entorno (TF_VAR_*)

```bash
export TF_VAR_project_id="mi-proyecto"
export TF_VAR_region="europe-west1"

terraform apply
```

### 6. Línea de comandos con -var

```bash
terraform apply -var="project_id=mi-proyecto" -var="region=us-central1"
```

---

## Precedencia de variables

Cuando un valor se define en múltiples lugares, Terraform usa la siguiente precedencia (de menor a mayor prioridad):

```
1. Valor default en la declaración de variable
2. Archivo terraform.tfvars
3. Archivos *.auto.tfvars (en orden alfabético)
4. -var-file en línea de comandos
5. Variables de entorno TF_VAR_*
6. -var en línea de comandos
```

### Ejemplo de precedencia

```hcl
# variables.tf
variable "region" {
  default = "us-east-1"  # Prioridad: 1
}
```

```hcl
# terraform.tfvars
region = "eu-west-1"  # Prioridad: 2
```

```bash
# Variable de entorno
export TF_VAR_region="eu-central-1"  # Prioridad: 5
```

```bash
# Línea de comandos
terraform apply -var="region=ap-south-1"  # Prioridad: 6 (GANA)
```

---

## Variables sensibles

Para datos sensibles como contraseñas o tokens:

```hcl
variable "database_password" {
  description = "Contraseña de la base de datos"
  type        = string
  sensitive   = true
}
```

**Comportamiento con `sensitive = true`:**

- ❌ No se muestra en `terraform plan`
- ❌ No se muestra en `terraform apply`
- ❌ No aparece en logs
- ✅ Se almacena en el state (proteger el state!)

```bash
# Pasar variable sensible
terraform apply -var="database_password=MiContraseñaSecreta123"
```

### Ejemplo completo con secretos

```hcl
# variables.tf
variable "db_username" {
  description = "Usuario de la base de datos"
  type        = string
}

variable "db_password" {
  description = "Contraseña de la base de datos"
  type        = string
  sensitive   = true
}

# main.tf (GCP)
resource "google_sql_user" "usuario" {
  name     = var.db_username
  instance = google_sql_database_instance.main.name
  password = var.db_password
}

# main.tf (AWS)
resource "aws_db_instance" "database" {
  identifier = "mi-database"
  username   = var.db_username
  password   = var.db_password
  # ...
}
```

---

## Variables de validación

Las validaciones permiten definir reglas que los valores deben cumplir:

### Validación simple

```hcl
variable "instance_type" {
  type        = string
  description = "Tipo de instancia"

  validation {
    condition     = can(regex("^e2-", var.instance_type))
    error_message = "El tipo de instancia debe comenzar con 'e2-'."
  }
}
```

### Validaciones múltiples

```hcl
variable "bucket_name" {
  type        = string
  description = "Nombre del bucket"

  validation {
    condition     = length(var.bucket_name) >= 3 && length(var.bucket_name) <= 63
    error_message = "El nombre debe tener entre 3 y 63 caracteres."
  }

  validation {
    condition     = can(regex("^[a-z0-9][a-z0-9-]*[a-z0-9]$", var.bucket_name))
    error_message = "El nombre solo puede contener letras minúsculas, números y guiones."
  }
}
```

### Validación con listas

```hcl
variable "environment" {
  type        = string
  description = "Entorno de despliegue"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Entorno válido: dev, staging, prod."
  }
}
```

### Validación de rangos numéricos

```hcl
variable "disk_size_gb" {
  type        = number
  description = "Tamaño del disco en GB"

  validation {
    condition     = var.disk_size_gb >= 10 && var.disk_size_gb <= 1000
    error_message = "El tamaño del disco debe estar entre 10 y 1000 GB."
  }
}
```

---

## Outputs

Los **outputs** permiten exponer valores de tu infraestructura. Son útiles para:

- Mostrar información importante tras aplicar
- Pasar valores entre módulos
- Integrarse con otras herramientas (scripts, CI/CD)

### Sintaxis básica

```hcl
output "nombre_output" {
  description = "Descripción del output"
  value       = recurso.nombre.atributo
  sensitive   = false
}
```

### Ejemplos de outputs

**Output simple:**
```hcl
output "bucket_url" {
  description = "URL del bucket creado"
  value       = google_storage_bucket.main.url
}
```

**Output con expresión:**
```hcl
output "bucket_full_path" {
  description = "Ruta completa del bucket"
  value       = "gs://${google_storage_bucket.main.name}"
}
```

**Output sensible:**
```hcl
output "connection_string" {
  description = "Cadena de conexión a la base de datos"
  value       = "postgresql://${var.db_user}:${var.db_password}@${google_sql_database_instance.main.public_ip_address}/mydb"
  sensitive   = true
}
```

**Output de lista:**
```hcl
output "instance_ips" {
  description = "IPs de todas las instancias"
  value       = google_compute_instance.servers[*].network_interface[0].network_ip
}
```

**Output de mapa:**
```hcl
output "bucket_info" {
  description = "Información del bucket"
  value = {
    name     = google_storage_bucket.main.name
    location = google_storage_bucket.main.location
    url      = google_storage_bucket.main.url
  }
}
```

### Usar outputs

```bash
# Ver todos los outputs
terraform output

# Ver un output específico
terraform output bucket_url

# Output en formato JSON
terraform output -json

# Output sin comillas (útil para scripts)
terraform output -raw bucket_url
```

---

## Ejemplos prácticos

### Ejemplo 1: Proyecto completo GCP

**Estructura:**
```
proyecto-gcp/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── terraform.tfvars.example
```

**variables.tf**
```hcl
# ===== Variables del proyecto =====
variable "project_id" {
  description = "ID del proyecto de GCP"
  type        = string
}

variable "region" {
  description = "Región de GCP"
  type        = string
  default     = "europe-west1"
}

variable "environment" {
  description = "Entorno de despliegue"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Entorno válido: dev, staging, prod."
  }
}

# ===== Variables del bucket =====
variable "bucket_config" {
  description = "Configuración del bucket"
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

# ===== Variables de etiquetas =====
variable "labels" {
  description = "Etiquetas para los recursos"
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
  # Combinar etiquetas por defecto con las proporcionadas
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
  description = "Nombre del bucket creado"
  value       = google_storage_bucket.main.name
}

output "bucket_url" {
  description = "URL del bucket"
  value       = google_storage_bucket.main.url
}

output "bucket_self_link" {
  description = "Self link del bucket"
  value       = google_storage_bucket.main.self_link
}

output "environment" {
  description = "Entorno desplegado"
  value       = var.environment
}
```

**terraform.tfvars.example**
```hcl
# Copia este archivo a terraform.tfvars y rellena los valores
project_id  = "tu-proyecto-id"
region      = "europe-west1"
environment = "dev"

bucket_config = {
  name          = "mi-aplicacion-data"
  storage_class = "STANDARD"
  versioning    = true
}

labels = {
  equipo   = "plataforma"
  proyecto = "web-app"
}
```

### Ejemplo 2: Proyecto completo AWS

**variables.tf**
```hcl
# ===== Variables del proyecto =====
variable "aws_region" {
  description = "Región de AWS"
  type        = string
  default     = "eu-west-1"
}

variable "environment" {
  description = "Entorno de despliegue"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Entorno válido: dev, staging, prod."
  }
}

# ===== Variables del bucket S3 =====
variable "bucket_name" {
  description = "Nombre base del bucket S3"
  type        = string

  validation {
    condition     = length(var.bucket_name) >= 3
    error_message = "El nombre del bucket debe tener al menos 3 caracteres."
  }
}

variable "enable_versioning" {
  description = "Habilitar versionado en el bucket"
  type        = bool
  default     = true
}

# ===== Variables de etiquetas =====
variable "tags" {
  description = "Tags para los recursos"
  type        = map(string)
  default     = {}
}

# ===== Variables de red =====
variable "vpc_config" {
  description = "Configuración de la VPC"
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

# Bucket S3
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
# ===== Outputs del bucket =====
output "bucket_id" {
  description = "ID del bucket S3"
  value       = aws_s3_bucket.main.id
}

output "bucket_arn" {
  description = "ARN del bucket S3"
  value       = aws_s3_bucket.main.arn
}

output "bucket_domain_name" {
  description = "Nombre de dominio del bucket"
  value       = aws_s3_bucket.main.bucket_domain_name
}

# ===== Outputs de la VPC =====
output "vpc_id" {
  description = "ID de la VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "CIDR block de la VPC"
  value       = aws_vpc.main.cidr_block
}

# ===== Output combinado =====
output "infrastructure_summary" {
  description = "Resumen de la infraestructura"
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

## Ejercicios

### Ejercicio 1: Variables básicas

Crea una configuración que:

1. Defina variables para: `project_name`, `environment` y `owner`
2. Use estas variables para crear un bucket con nombre dinámico
3. Añada las variables como etiquetas/tags al recurso
4. Cree outputs para mostrar el nombre completo del bucket

<details>
<summary>Ver solución</summary>

```hcl
# variables.tf
variable "project_name" {
  description = "Nombre del proyecto"
  type        = string
}

variable "environment" {
  description = "Entorno"
  type        = string
  default     = "dev"
}

variable "owner" {
  description = "Propietario del recurso"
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

### Ejercicio 2: Validaciones

Crea variables con validaciones para:

1. `instance_count`: número entre 1 y 10
2. `environment`: solo permite "dev", "staging", "prod"
3. `email`: debe contener "@"

<details>
<summary>Ver solución</summary>

```hcl
variable "instance_count" {
  type        = number
  description = "Número de instancias"

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 10
    error_message = "El número de instancias debe estar entre 1 y 10."
  }
}

variable "environment" {
  type        = string
  description = "Entorno"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "El entorno debe ser: dev, staging o prod."
  }
}

variable "email" {
  type        = string
  description = "Email del propietario"

  validation {
    condition     = can(regex("@", var.email))
    error_message = "Debe ser un email válido (contener @)."
  }
}
```

</details>

### Ejercicio 3: Variables complejas

Crea una variable de tipo `object` para configurar una instancia con:
- nombre (string)
- tipo de máquina (string)
- tamaño de disco (number)
- tags (map de strings)

<details>
<summary>Ver solución</summary>

```hcl
variable "instance_config" {
  description = "Configuración de la instancia"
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

# Uso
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

## 📚 Recursos adicionales

- [Variables de entrada - Documentación oficial](https://www.terraform.io/language/values/variables)
- [Valores de salida - Documentación oficial](https://www.terraform.io/language/values/outputs)
- [Tipos de datos en Terraform](https://www.terraform.io/language/expressions/types)
- [Validación de variables](https://www.terraform.io/language/values/variables#custom-validation-rules)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Instalación y Primeros Pasos](../02-instalacion-primeros-pasos/README.md) | [Estado de Terraform →](../04-estado/README.md) |
