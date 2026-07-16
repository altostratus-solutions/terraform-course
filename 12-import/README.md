# 📘 Lección 12: Import de Recursos Existentes

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué es terraform import?](#qué-es-terraform-import)
- [Cuándo importar recursos](#cuándo-importar-recursos)
- [Flujo de trabajo de importación](#flujo-de-trabajo-de-importación)
- [terraform import (CLI)](#terraform-import-cli)
- [import block (Terraform 1.5+)](#import-block-terraform-15)
- [Generar configuración automática](#generar-configuración-automática)
- [Ejemplos con GCP](#ejemplos-con-gcp)
- [Ejemplos con AWS](#ejemplos-con-aws)
- [Mejores prácticas](#mejores-prácticas)
- [Ejercicios](#ejercicios)

---

## ¿Qué es terraform import?

`terraform import` permite adoptar recursos existentes (creados manualmente o por otra herramienta) en la gestión de Terraform, sin recrearlos.

### Diagrama conceptual

```
┌──────────────────────────────────────────────────────────────┐
│ ANTES: Recurso existente NO gestionado por Terraform          │
│                                                               │
│  [Bucket GCS: mi-bucket-manual]  ←── Creado en consola       │
└──────────────────────────────────────────────────────────────┘
                              │
                     terraform import
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ DESPUÉS: Recurso gestionado por Terraform                     │
│                                                               │
│  terraform.tfstate ←→ [Bucket GCS: mi-bucket-manual]          │
│  main.tf (configuración del recurso)                          │
└──────────────────────────────────────────────────────────────┘
```

### Importante

- ✅ Importa el recurso al state
- ❌ NO genera automáticamente el código .tf (excepto con `-generate-config-out` en Terraform 1.5+)
- ⚠️ Debes escribir la configuración .tf manualmente o generarla

---

## Cuándo importar recursos

### Casos de uso comunes

1. **Migración**: Infraestructura creada manualmente que quieres gestionar con Terraform
2. **Adopción**: Equipo que empieza a usar Terraform en un proyecto existente
3. **Recuperación**: Recrear el state tras pérdida
4. **Refactoring**: Mover recursos entre módulos o estados
5. **Compliance**: Poner bajo control infraestructura "shadow IT"

---

## Flujo de trabajo de importación

### Paso 1: Identificar el recurso

```bash
# GCP - Obtener ID del recurso
gcloud storage buckets describe gs://mi-bucket-manual
gcloud compute instances describe mi-instancia --zone=europe-west1-b

# AWS - Obtener ID del recurso
aws s3api get-bucket-location --bucket mi-bucket-manual
aws ec2 describe-instances --instance-ids i-1234567890abcdef0
```

### Paso 2: Escribir la configuración

```hcl
# main.tf - Escribir la configuración que represente el recurso
resource "google_storage_bucket" "imported" {
  name     = "mi-bucket-manual"
  location = "EU"
}
```

### Paso 3: Importar al state

```bash
terraform import google_storage_bucket.imported mi-bucket-manual
```

### Paso 4: Verificar

```bash
# Verificar que no hay cambios pendientes
terraform plan

# Si hay diferencias, ajustar la configuración .tf
# hasta que plan muestre "No changes"
```

---

## terraform import (CLI)

### Sintaxis

```bash
terraform import [opciones] DIRECCIÓN_RECURSO ID_RECURSO
```

### Ejemplos básicos

```bash
# GCP - Bucket
terraform import google_storage_bucket.main mi-proyecto/mi-bucket

# GCP - Instancia
terraform import google_compute_instance.server projects/mi-proyecto/zones/europe-west1-b/instances/mi-instancia

# GCP - VPC
terraform import google_compute_network.vpc projects/mi-proyecto/global/networks/mi-vpc

# AWS - Bucket S3
terraform import aws_s3_bucket.main mi-bucket-nombre

# AWS - Instancia EC2
terraform import aws_instance.server i-1234567890abcdef0

# AWS - VPC
terraform import aws_vpc.main vpc-12345678

# AWS - Security Group
terraform import aws_security_group.web sg-12345678
```

### Importar con módulos

```bash
# Importar recurso dentro de un módulo
terraform import module.storage.google_storage_bucket.main mi-bucket

# Importar recurso con index (count)
terraform import 'aws_instance.servers[0]' i-12345678
terraform import 'aws_instance.servers[1]' i-87654321

# Importar recurso con for_each
terraform import 'aws_instance.servers["web"]' i-12345678
terraform import 'aws_instance.servers["api"]' i-87654321
```

---

## import block (Terraform 1.5+)

Desde Terraform 1.5, puedes usar bloques `import` directamente en el código:

### Sintaxis

```hcl
import {
  to = RECURSO_TERRAFORM
  id = "ID_DEL_RECURSO_REAL"
}
```

### Ejemplo GCP

```hcl
# import.tf
import {
  to = google_storage_bucket.existing
  id = "mi-proyecto/mi-bucket-existente"
}

import {
  to = google_compute_instance.server
  id = "projects/mi-proyecto/zones/europe-west1-b/instances/mi-servidor"
}

# main.tf
resource "google_storage_bucket" "existing" {
  name     = "mi-bucket-existente"
  location = "EU"
  project  = "mi-proyecto"
}

resource "google_compute_instance" "server" {
  name         = "mi-servidor"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"
  # ... completar con atributos reales
}
```

### Ejemplo AWS

```hcl
# import.tf
import {
  to = aws_s3_bucket.data
  id = "mi-bucket-datos-prod"
}

import {
  to = aws_instance.web
  id = "i-0abc123def456789"
}

# main.tf
resource "aws_s3_bucket" "data" {
  bucket = "mi-bucket-datos-prod"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  # ... completar con atributos reales
}
```

### Ejecutar la importación

```bash
# Plan mostrará las importaciones pendientes
terraform plan

# Apply ejecutará las importaciones
terraform apply
```

### Ventajas del import block vs CLI

| Aspecto | CLI (`terraform import`) | import block |
|---------|--------------------------|--------------|
| **Versionable** | ❌ No | ✅ Sí (en código) |
| **Auditable** | ❌ No | ✅ Sí |
| **Batch** | Manual uno a uno | ✅ Múltiples a la vez |
| **Plan preview** | ❌ No | ✅ Sí |
| **Generación de config** | ❌ No | ✅ Con -generate-config-out |

---

## Generar configuración automática

### Terraform 1.5+: -generate-config-out

```hcl
# import.tf
import {
  to = google_storage_bucket.existing
  id = "mi-proyecto/mi-bucket-existente"
}
```

```bash
# Generar configuración automáticamente
terraform plan -generate-config-out=generated.tf
```

Esto genera un archivo `generated.tf` con la configuración del recurso:

```hcl
# generated.tf (generado automáticamente)
resource "google_storage_bucket" "existing" {
  force_destroy            = false
  location                 = "EU"
  name                     = "mi-bucket-existente"
  project                  = "mi-proyecto"
  public_access_prevention = "inherited"
  storage_class            = "STANDARD"

  versioning {
    enabled = true
  }
}
```

### Flujo completo con generación automática

```bash
# 1. Escribir import blocks
cat > import.tf << 'EOF'
import {
  to = aws_s3_bucket.legacy
  id = "legacy-data-bucket"
}
EOF

# 2. Generar configuración
terraform plan -generate-config-out=generated_resources.tf

# 3. Revisar y limpiar el código generado
# (eliminar atributos computed, formatear, etc.)

# 4. Aplicar la importación
terraform apply

# 5. Verificar
terraform plan
# No changes. Your infrastructure matches the configuration.

# 6. Eliminar import blocks (ya no son necesarios)
rm import.tf
```

---

## Ejemplos con GCP

### Importar bucket de Cloud Storage

```hcl
# main.tf
resource "google_storage_bucket" "data" {
  name          = "mi-empresa-datos-prod"
  location      = "EU"
  storage_class = "STANDARD"
  project       = "mi-proyecto-id"

  versioning {
    enabled = true
  }

  labels = {
    environment = "production"
  }
}
```

```bash
terraform import google_storage_bucket.data mi-proyecto-id/mi-empresa-datos-prod
```

### Importar instancia de Compute Engine

```hcl
resource "google_compute_instance" "legacy_server" {
  name         = "legacy-web-server"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"
  project      = "mi-proyecto-id"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
      size  = 20
    }
  }

  network_interface {
    network    = "default"
    subnetwork = "default"
  }
}
```

```bash
terraform import google_compute_instance.legacy_server \
  projects/mi-proyecto-id/zones/europe-west1-b/instances/legacy-web-server
```

### Importar VPC

```bash
# Red
terraform import google_compute_network.vpc \
  projects/mi-proyecto/global/networks/mi-vpc

# Subred
terraform import google_compute_subnetwork.private \
  projects/mi-proyecto/regions/europe-west1/subnetworks/mi-subred

# Firewall rule
terraform import google_compute_firewall.allow_http \
  projects/mi-proyecto/global/firewalls/allow-http
```

---

## Ejemplos con AWS

### Importar bucket S3

```hcl
resource "aws_s3_bucket" "legacy" {
  bucket = "empresa-legacy-data"
}

resource "aws_s3_bucket_versioning" "legacy" {
  bucket = aws_s3_bucket.legacy.id
  
  versioning_configuration {
    status = "Enabled"
  }
}
```

```bash
terraform import aws_s3_bucket.legacy empresa-legacy-data
terraform import aws_s3_bucket_versioning.legacy empresa-legacy-data
```

### Importar instancia EC2

```hcl
resource "aws_instance" "legacy_server" {
  ami           = "ami-0abc123456789def0"
  instance_type = "t3.medium"
  subnet_id     = "subnet-12345678"
  key_name      = "mi-key-pair"

  vpc_security_group_ids = ["sg-12345678"]

  tags = {
    Name = "legacy-web-server"
  }
}
```

```bash
terraform import aws_instance.legacy_server i-0abc123def456789
```

### Importar VPC completa

```bash
# VPC
terraform import aws_vpc.main vpc-12345678

# Subnets
terraform import 'aws_subnet.private[0]' subnet-11111111
terraform import 'aws_subnet.private[1]' subnet-22222222

# Internet Gateway
terraform import aws_internet_gateway.main igw-12345678

# Route Table
terraform import aws_route_table.public rtb-12345678

# Security Groups
terraform import aws_security_group.web sg-12345678
```

---

## Mejores prácticas

### 1. Siempre haz plan después de importar

```bash
terraform import aws_instance.server i-12345678

# SIEMPRE verifica
terraform plan
# Ajusta la configuración hasta que no haya cambios
```

### 2. Importa en un entorno de prueba primero

```bash
# 1. Prueba en un workspace/directorio separado
terraform workspace new import-test
terraform import ...
terraform plan

# 2. Si funciona, aplica en el entorno real
terraform workspace select main
```

### 3. Documenta las importaciones

```hcl
# Este recurso fue importado el 2024-01-15
# Recurso original creado manualmente por @admin
# Ticket: INFRA-1234
resource "google_storage_bucket" "legacy_data" {
  name = "legacy-data-bucket"
  # ...
}
```

### 4. Usa -generate-config-out cuando sea posible

```bash
# Evita errores de configuración manual
terraform plan -generate-config-out=imported.tf
```

### 5. Importa recursos relacionados juntos

```bash
# Importar todos los componentes de una VPC de golpe
terraform import aws_vpc.main vpc-12345678
terraform import aws_subnet.public subnet-aaa
terraform import aws_subnet.private subnet-bbb
terraform import aws_internet_gateway.main igw-12345678
terraform import aws_route_table.public rtb-12345678
```

### 6. Elimina los import blocks después de aplicar

```hcl
# ❌ Dejar import blocks permanentemente
# import { to = ... id = "..." }

# ✅ Eliminarlos tras aplicar exitosamente
```

---

## Ejercicios

### Ejercicio 1: Importar un bucket existente

1. Crea un bucket manualmente en GCP/AWS
2. Escribe la configuración Terraform correspondiente
3. Importa el recurso
4. Verifica con `terraform plan` que no hay cambios

<details>
<summary>Ver solución GCP</summary>

```bash
# 1. Crear bucket manualmente
gsutil mb -l EU gs://ejercicio-import-12345

# 2. Escribir configuración
cat > main.tf << 'EOF'
resource "google_storage_bucket" "imported" {
  name          = "ejercicio-import-12345"
  location      = "EU"
  force_destroy = true
}
EOF

# 3. Importar
terraform init
terraform import google_storage_bucket.imported mi-proyecto/ejercicio-import-12345

# 4. Verificar
terraform plan
# Ajustar main.tf si hay diferencias

# 5. Limpiar
terraform destroy
```

</details>

<details>
<summary>Ver solución AWS</summary>

```bash
# 1. Crear bucket manualmente
aws s3 mb s3://ejercicio-import-12345

# 2. Escribir configuración
cat > main.tf << 'EOF'
resource "aws_s3_bucket" "imported" {
  bucket = "ejercicio-import-12345"
}
EOF

# 3. Importar
terraform init
terraform import aws_s3_bucket.imported ejercicio-import-12345

# 4. Verificar
terraform plan

# 5. Limpiar
terraform destroy
```

</details>

### Ejercicio 2: Usar import block (Terraform 1.5+)

Importa un recurso usando el bloque `import` y genera la configuración automáticamente.

<details>
<summary>Ver solución</summary>

```hcl
# import.tf
import {
  to = aws_s3_bucket.legacy
  id = "mi-bucket-legacy"
}
```

```bash
# Generar configuración
terraform plan -generate-config-out=generated.tf

# Revisar generated.tf y limpiar
# Luego aplicar
terraform apply

# Verificar
terraform plan
# No changes

# Limpiar import block
rm import.tf
```

</details>

---

## 📚 Recursos adicionales

- [terraform import - Documentación](https://www.terraform.io/cli/commands/import)
- [Import Block](https://www.terraform.io/language/import)
- [Generating Configuration](https://www.terraform.io/language/import/generating-configuration)
- [GCP Import Formats](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [AWS Import Formats](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Provisioners](../11-provisioners/README.md) | [Mejores Prácticas →](../13-mejores-practicas/README.md) |
