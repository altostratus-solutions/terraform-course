# 📘 Lección 06: Data Sources

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué son los Data Sources?](#qué-son-los-data-sources)
- [Sintaxis básica](#sintaxis-básica)
- [Data Sources vs Resources](#data-sources-vs-resources)
- [Data Sources comunes en GCP](#data-sources-comunes-en-gcp)
- [Data Sources comunes en AWS](#data-sources-comunes-en-aws)
- [Filtrado y búsqueda](#filtrado-y-búsqueda)
- [Casos de uso prácticos](#casos-de-uso-prácticos)
- [Mejores prácticas](#mejores-prácticas)
- [Ejercicios](#ejercicios)

---

## ¿Qué son los Data Sources?

Los **Data Sources** (fuentes de datos) permiten a Terraform consultar información de recursos que existen fuera de su gestión. Son de solo lectura y se usan para:

- ✅ Obtener información de recursos existentes
- ✅ Referenciar infraestructura creada manualmente
- ✅ Conectar con recursos de otros estados de Terraform
- ✅ Consultar datos dinámicos (AMIs, imágenes, zonas)

### Analogía

```
Resources (recursos)     →  CREATE, UPDATE, DELETE
Data Sources            →  READ only (solo lectura)
```

### Diagrama conceptual

```
┌─────────────────────────────────────────────────────────────┐
│                    TU CONFIGURACIÓN                          │
│                                                              │
│  data "google_compute_network" "existing" {                  │
│    name = "mi-vpc-existente"                                 │
│  }                                                           │
│                                                              │
│  resource "google_compute_instance" "server" {               │
│    network = data.google_compute_network.existing.self_link  │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ CONSULTA (READ)
┌─────────────────────────────────────────────────────────────┐
│                 INFRAESTRUCTURA EXISTENTE                    │
│                                                              │
│  [VPC: mi-vpc-existente]  ←── Creada manualmente o por      │
│                               otro proyecto Terraform        │
└─────────────────────────────────────────────────────────────┘
```

---

## Sintaxis básica

### Estructura de un Data Source

```hcl
data "tipo_de_recurso" "nombre_local" {
  # Argumentos para identificar el recurso
  filtro1 = "valor1"
  filtro2 = "valor2"
}
```

### Referenciar un Data Source

```hcl
# Sintaxis: data.<tipo>.<nombre>.<atributo>
data.google_compute_network.existing.self_link
data.aws_vpc.main.id
```

### Ejemplo básico GCP

```hcl
# Consultar una red existente
data "google_compute_network" "existing_vpc" {
  name    = "default"
  project = var.project_id
}

# Usar la información consultada
resource "google_compute_instance" "server" {
  name         = "mi-servidor"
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

### Ejemplo básico AWS

```hcl
# Consultar una VPC existente
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["mi-vpc-produccion"]
  }
}

# Usar la información consultada
resource "aws_subnet" "new_subnet" {
  vpc_id     = data.aws_vpc.existing.id
  cidr_block = "10.0.100.0/24"

  tags = {
    Name = "nueva-subnet"
  }
}
```

---

## Data Sources vs Resources

| Aspecto | Resource | Data Source |
|---------|----------|-------------|
| **Operación** | CRUD (Create, Read, Update, Delete) | Solo Read |
| **Gestión** | Terraform gestiona el ciclo de vida | Solo consulta |
| **State** | Se guarda en el state | Se guarda en el state (solo datos) |
| **Prefijo** | `resource` | `data` |
| **Sintaxis referencia** | `tipo.nombre.atributo` | `data.tipo.nombre.atributo` |

### Cuándo usar cada uno

```hcl
# RESOURCE: Cuando Terraform debe gestionar el recurso
resource "google_storage_bucket" "nuevo" {
  name     = "mi-nuevo-bucket"
  location = "EU"
}

# DATA SOURCE: Cuando el recurso ya existe
data "google_storage_bucket" "existente" {
  name = "bucket-creado-manualmente"
}
```

---

## Data Sources comunes en GCP

### Proyecto actual

```hcl
# Obtener información del proyecto actual
data "google_project" "current" {}

output "project_number" {
  value = data.google_project.current.number
}

output "project_id" {
  value = data.google_project.current.project_id
}
```

### Cliente actual (cuenta de servicio)

```hcl
# Obtener información del cliente autenticado
data "google_client_config" "current" {}

output "access_token" {
  value     = data.google_client_config.current.access_token
  sensitive = true
}

output "region" {
  value = data.google_client_config.current.region
}
```

### Zonas disponibles

```hcl
# Listar zonas disponibles en una región
data "google_compute_zones" "available" {
  region = "europe-west1"
}

output "zones" {
  value = data.google_compute_zones.available.names
}

# Usar la primera zona disponible
resource "google_compute_instance" "server" {
  zone = data.google_compute_zones.available.names[0]
  # ...
}
```

### Imagen de Compute Engine

```hcl
# Obtener la última imagen de Debian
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

### Red y subred existentes

```hcl
# Consultar VPC existente
data "google_compute_network" "vpc" {
  name    = "mi-vpc"
  project = var.project_id
}

# Consultar subred existente
data "google_compute_subnetwork" "subnet" {
  name    = "mi-subred"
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
# Consultar service account existente
data "google_service_account" "existing" {
  account_id = "mi-service-account"
}

# Usar en un recurso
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
# Consultar un secreto existente
data "google_secret_manager_secret_version" "db_password" {
  secret = "database-password"
}

# Usar el valor del secreto
resource "google_sql_user" "user" {
  name     = "admin"
  instance = google_sql_database_instance.main.name
  password = data.google_secret_manager_secret_version.db_password.secret_data
}
```

---

## Data Sources comunes en AWS

### Cuenta y región actual

```hcl
# Información de la cuenta actual
data "aws_caller_identity" "current" {}

# Región actual
data "aws_region" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}

output "region" {
  value = data.aws_region.current.name
}
```

### Zonas de disponibilidad

```hcl
# Listar AZs disponibles
data "aws_availability_zones" "available" {
  state = "available"
}

output "azs" {
  value = data.aws_availability_zones.available.names
}

# Crear subredes en cada AZ
resource "aws_subnet" "private" {
  count             = length(data.aws_availability_zones.available.names)
  vpc_id            = aws_vpc.main.id
  availability_zone = data.aws_availability_zones.available.names[count.index]
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
}
```

### AMI más reciente

```hcl
# Obtener la AMI más reciente de Amazon Linux 2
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

### VPC existente

```hcl
# Por ID
data "aws_vpc" "by_id" {
  id = "vpc-12345678"
}

# Por tag
data "aws_vpc" "by_tag" {
  filter {
    name   = "tag:Name"
    values = ["produccion-vpc"]
  }
}

# VPC por defecto
data "aws_vpc" "default" {
  default = true
}
```

### Subredes

```hcl
# Todas las subredes de una VPC
data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }

  tags = {
    Tier = "private"
  }
}

# Detalles de una subred específica
data "aws_subnet" "selected" {
  id = data.aws_subnets.private.ids[0]
}
```

### Security Group

```hcl
# Consultar security group existente
data "aws_security_group" "existing" {
  filter {
    name   = "group-name"
    values = ["mi-sg-web"]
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

### IAM Role y Policy

```hcl
# Consultar rol IAM existente
data "aws_iam_role" "existing" {
  name = "mi-rol-existente"
}

# Consultar policy document
data "aws_iam_policy_document" "s3_access" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:ListBucket"
    ]
    resources = [
      "arn:aws:s3:::mi-bucket",
      "arn:aws:s3:::mi-bucket/*"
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
# Consultar secreto existente
data "aws_secretsmanager_secret" "db_credentials" {
  name = "prod/database/credentials"
}

data "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = data.aws_secretsmanager_secret.db_credentials.id
}

# Decodificar JSON del secreto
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

## Filtrado y búsqueda

### Filtros en AWS

```hcl
# Múltiples filtros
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

### Filtros en GCP

```hcl
# Filtrar instancias por etiqueta
data "google_compute_instance" "web_servers" {
  name    = "web-server-1"
  zone    = "europe-west1-b"
  project = var.project_id
}

# Filtrar imágenes
data "google_compute_image" "custom" {
  family  = "mi-familia-custom"
  project = var.project_id
}
```

### Usar expresiones con filtros

```hcl
# Obtener subredes y filtrar con for
data "aws_subnets" "all" {
  filter {
    name   = "vpc-id"
    values = [var.vpc_id]
  }
}

locals {
  # Obtener solo los primeros 3 IDs
  subnet_ids = slice(data.aws_subnets.all.ids, 0, 3)
}
```

---

## Casos de uso prácticos

### Caso 1: Conectar a infraestructura existente

```hcl
# Escenario: Desplegar en una VPC creada por otro equipo

# Consultar VPC existente
data "google_compute_network" "shared_vpc" {
  name    = "shared-vpc-produccion"
  project = "proyecto-networking"
}

data "google_compute_subnetwork" "app_subnet" {
  name    = "subnet-aplicaciones"
  region  = var.region
  project = "proyecto-networking"
}

# Crear instancia en la red compartida
resource "google_compute_instance" "app_server" {
  name         = "mi-app-server"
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

### Caso 2: Usar la última imagen disponible

```hcl
# Siempre usar la última AMI de Amazon Linux 2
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

### Caso 3: Distribuir recursos en todas las AZs

```hcl
# Obtener todas las AZs disponibles
data "aws_availability_zones" "available" {
  state = "available"
}

# Crear una subred en cada AZ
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

### Caso 4: Obtener secretos de forma segura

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

# Usar en la configuración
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

### Caso 5: Referencias cruzadas entre proyectos

```hcl
# Consultar recursos de otro estado de Terraform
data "terraform_remote_state" "networking" {
  backend = "gcs"
  config = {
    bucket = "terraform-state-bucket"
    prefix = "networking/production"
  }
}

# Usar outputs del otro estado
resource "google_compute_instance" "app" {
  # ...
  network_interface {
    network    = data.terraform_remote_state.networking.outputs.vpc_self_link
    subnetwork = data.terraform_remote_state.networking.outputs.subnet_self_link
  }
}
```

---

## Mejores prácticas

### 1. Usa data sources para recursos externos

```hcl
# ✅ Bien: Recursos que no gestionamos
data "aws_vpc" "shared" {
  tags = { Name = "shared-vpc" }
}

# ❌ Mal: Usar data source para algo que deberíamos gestionar
# data "aws_s3_bucket" "mi_bucket" { ... }
# resource "aws_s3_bucket_policy" "policy" { ... }
```

### 2. Maneja errores cuando el recurso no existe

```hcl
# Usar count para hacer el data source opcional
data "aws_vpc" "existing" {
  count = var.use_existing_vpc ? 1 : 0

  filter {
    name   = "tag:Name"
    values = [var.existing_vpc_name]
  }
}

# Referencia condicional
locals {
  vpc_id = var.use_existing_vpc ? data.aws_vpc.existing[0].id : aws_vpc.new[0].id
}
```

### 3. Documenta las dependencias externas

```hcl
# ===== DEPENDENCIAS EXTERNAS =====
# Este proyecto depende de:
# - VPC "shared-vpc" en el proyecto "networking-prod"
# - Subred "app-subnet" en la misma VPC
# - Service Account "app-sa" en este proyecto

data "google_compute_network" "shared" {
  name    = "shared-vpc"
  project = "networking-prod"
}
```

### 4. Usa outputs para exponer datos importantes

```hcl
output "vpc_info" {
  description = "Información de la VPC consultada"
  value = {
    id         = data.aws_vpc.main.id
    cidr_block = data.aws_vpc.main.cidr_block
    tags       = data.aws_vpc.main.tags
  }
}
```

### 5. Evita dependencias circulares

```hcl
# ❌ Mal: Dependencia circular
# data "aws_instance" "server" {
#   filter {
#     name   = "tag:Name"
#     values = [aws_instance.server.tags["Name"]]  # Referencia a sí mismo
#   }
# }
```

---

## Ejercicios

### Ejercicio 1: Consultar VPC existente

Crea una configuración que:
1. Consulte la VPC por defecto
2. Liste todas sus subredes
3. Muestre la información como outputs

<details>
<summary>Ver solución AWS</summary>

```hcl
# VPC por defecto
data "aws_vpc" "default" {
  default = true
}

# Subredes de la VPC
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# Detalles de cada subred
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

### Ejercicio 2: Obtener la última imagen

Escribe una configuración que obtenga la última imagen de Ubuntu 22.04 y la use para crear una instancia.

<details>
<summary>Ver solución AWS</summary>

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

### Ejercicio 3: Crear subredes en todas las AZs

Crea subredes privadas en todas las zonas de disponibilidad de una región.

<details>
<summary>Ver solución AWS</summary>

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

## 📚 Recursos adicionales

- [Data Sources - Documentación oficial](https://www.terraform.io/language/data-sources)
- [GCP Data Sources](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [AWS Data Sources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [terraform_remote_state](https://www.terraform.io/language/state/remote-state-data)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Módulos](../05-modulos/README.md) | [Expresiones y Funciones →](../07-expresiones-funciones/README.md) |
