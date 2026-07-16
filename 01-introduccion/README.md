# 📘 Lección 01: Introducción a Terraform e Infraestructura como Código

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué es Infraestructura como Código (IaC)?](#qué-es-infraestructura-como-código-iac)
- [¿Qué es Terraform?](#qué-es-terraform)
- [Beneficios de usar Terraform](#beneficios-de-usar-terraform)
- [Arquitectura de Terraform](#arquitectura-de-terraform)
- [HashiCorp Configuration Language (HCL)](#hashicorp-configuration-language-hcl)
- [Terraform vs otras herramientas](#terraform-vs-otras-herramientas)
- [Ejercicio práctico](#ejercicio-práctico)

---

## ¿Qué es Infraestructura como Código (IaC)?

**Infraestructura como Código (IaC)** es la práctica de gestionar y aprovisionar infraestructura tecnológica mediante archivos de configuración legibles por máquinas, en lugar de procesos manuales o herramientas interactivas.

### El problema tradicional

Imagina que necesitas configurar un servidor web. Tradicionalmente, harías algo así:

1. Accedes a la consola de AWS/GCP
2. Haces clic en "Crear instancia"
3. Seleccionas el tipo de máquina
4. Configuras la red, seguridad, etc.
5. Haces clic en "Crear"

**¿Problemas de este enfoque?**

- ❌ No es reproducible fácilmente
- ❌ No hay historial de cambios
- ❌ Propenso a errores humanos
- ❌ Difícil de escalar
- ❌ No hay revisión de código

### La solución: IaC

Con IaC, describes tu infraestructura en archivos de texto:

```hcl
# Esto es código que describe un servidor
resource "google_compute_instance" "web_server" {
  name         = "mi-servidor-web"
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

**Ventajas:**

- ✅ Versionable con Git
- ✅ Reproducible al 100%
- ✅ Documentación automática
- ✅ Revisable por el equipo
- ✅ Automatizable en CI/CD

---

## ¿Qué es Terraform?

**Terraform** es una herramienta de código abierto desarrollada por HashiCorp que permite definir, crear y gestionar infraestructura de forma declarativa.

### Características principales

| Característica | Descripción |
|---------------|-------------|
| **Declarativo** | Describes el estado deseado, no los pasos para llegar a él |
| **Multi-cloud** | Soporta AWS, GCP, Azure, y +3000 providers |
| **Estado** | Mantiene un registro del estado actual de tu infraestructura |
| **Plan de ejecución** | Muestra los cambios antes de aplicarlos |
| **Grafo de recursos** | Gestiona dependencias automáticamente |

### Flujo de trabajo básico

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   WRITE     │ ──▶ │    PLAN     │ ──▶ │   APPLY     │
│  (Código)   │     │ (Previsión) │     │ (Ejecutar)  │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. **Write**: Escribes tu configuración en archivos `.tf`
2. **Plan**: Terraform calcula qué cambios necesita hacer
3. **Apply**: Terraform ejecuta los cambios en tu infraestructura

---

## Beneficios de usar Terraform

### 1. Infraestructura versionada

```bash
# Tu infraestructura vive en Git
git log --oneline
a1b2c3d Añadir balanceador de carga
e4f5g6h Aumentar instancias a 3
i7j8k9l Configuración inicial del servidor
```

### 2. Reutilización con módulos

```hcl
# Puedes crear módulos reutilizables
module "servidor_web" {
  source = "./modules/web-server"
  
  nombre      = "produccion"
  instancias  = 3
  tipo_maquina = "e2-standard-2"
}
```

### 3. Multi-cloud y hybrid

```hcl
# En el mismo proyecto puedes gestionar múltiples clouds
provider "google" {
  project = "mi-proyecto-gcp"
}

provider "aws" {
  region = "eu-west-1"
}

# Recursos en GCP
resource "google_storage_bucket" "datos" {
  name     = "mis-datos-gcp"
  location = "EU"
}

# Recursos en AWS
resource "aws_s3_bucket" "backup" {
  bucket = "mis-backups-aws"
}
```

### 4. Detección de drift

Terraform puede detectar si alguien ha modificado la infraestructura manualmente:

```bash
$ terraform plan
# Terraform detectará cambios manuales y te informará
```

---

## Arquitectura de Terraform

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

### Componentes clave

1. **Terraform Core**: Motor principal que procesa la configuración
2. **Providers**: Plugins que permiten interactuar con APIs de cloud
3. **State**: Archivo que almacena el estado actual de la infraestructura
4. **Configuration**: Archivos `.tf` con tu código de infraestructura

---

## HashiCorp Configuration Language (HCL)

Terraform utiliza **HCL** (HashiCorp Configuration Language), un lenguaje diseñado para ser legible tanto por humanos como por máquinas.

### Sintaxis básica

```hcl
# Esto es un comentario

# Bloque de configuración
bloque "tipo" "nombre" {
  argumento = "valor"
  
  bloque_anidado {
    otro_argumento = 123
  }
}
```

### Ejemplo real con GCP

```hcl
# Configuración del provider
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# Provider de Google Cloud
provider "google" {
  project = "mi-proyecto-id"
  region  = "europe-west1"
}

# Recurso: Bucket de Cloud Storage
resource "google_storage_bucket" "mi_bucket" {
  name          = "mi-bucket-unico-123456"
  location      = "EU"
  force_destroy = true

  versioning {
    enabled = true
  }

  labels = {
    entorno = "desarrollo"
    equipo  = "plataforma"
  }
}
```

### Ejemplo real con AWS

```hcl
# Configuración del provider
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Provider de AWS
provider "aws" {
  region = "eu-west-1"
}

# Recurso: Bucket S3
resource "aws_s3_bucket" "mi_bucket" {
  bucket = "mi-bucket-unico-123456"

  tags = {
    Entorno = "desarrollo"
    Equipo  = "plataforma"
  }
}

# Configuración de versionado para S3
resource "aws_s3_bucket_versioning" "mi_bucket_versioning" {
  bucket = aws_s3_bucket.mi_bucket.id
  
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Tipos de datos en HCL

```hcl
# String
nombre = "mi-servidor"

# Número
puerto = 8080

# Booleano
habilitado = true

# Lista
zonas = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]

# Mapa
etiquetas = {
  entorno = "produccion"
  equipo  = "backend"
}
```

---

## Terraform vs otras herramientas

| Característica | Terraform | CloudFormation | Pulumi | Ansible |
|---------------|-----------|----------------|--------|---------|
| **Tipo** | Declarativo | Declarativo | Imperativo/Declarativo | Imperativo |
| **Multi-cloud** | ✅ Sí | ❌ Solo AWS | ✅ Sí | ✅ Sí |
| **Lenguaje** | HCL | YAML/JSON | Python/TypeScript/Go | YAML |
| **Estado** | Archivo | Gestionado por AWS | Archivo/Cloud | Sin estado |
| **Curva aprendizaje** | Media | Media | Alta | Baja |
| **Gestión de config** | ❌ No | ❌ No | ❌ No | ✅ Sí |

### ¿Cuándo usar Terraform?

- ✅ Necesitas gestionar infraestructura en múltiples clouds
- ✅ Quieres un lenguaje sencillo y específico para IaC
- ✅ Necesitas un plan de ejecución antes de aplicar cambios
- ✅ Tu equipo no quiere aprender un lenguaje de programación completo

### ¿Cuándo considerar alternativas?

- Si solo usas AWS y prefieres integración nativa → CloudFormation
- Si tu equipo prefiere Python/TypeScript → Pulumi
- Si necesitas gestión de configuración → Ansible + Terraform

---

## Ejercicio práctico

### Objetivo

Familiarizarse con la sintaxis de HCL escribiendo configuraciones básicas (sin ejecutar aún).

### Ejercicio 1: Analiza este código

Lee el siguiente código y responde las preguntas:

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
  project = "proyecto-ejemplo"
  region  = "europe-west1"
}

resource "google_compute_network" "mi_red" {
  name                    = "red-principal"
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "mi_subred" {
  name          = "subred-web"
  ip_cidr_range = "10.0.1.0/24"
  region        = "europe-west1"
  network       = google_compute_network.mi_red.id
}
```

**Preguntas:**

1. ¿Qué versión del provider de Google se está utilizando?
2. ¿En qué región se desplegarán los recursos?
3. ¿Cuál es el rango de IPs de la subred?
4. ¿Cómo se referencia la red desde el recurso de subred?

<details>
<summary>Ver respuestas</summary>

1. Versión 5.x (el `~>` significa "compatible con 5.0 y superiores menores")
2. `europe-west1`
3. `10.0.1.0/24` (256 direcciones IP)
4. Usando `google_compute_network.mi_red.id` - esto crea una dependencia implícita

</details>

### Ejercicio 2: Escribe tu primera configuración

Crea un archivo llamado `practica.tf` con:

1. Un bloque `terraform` que requiera el provider de AWS versión 5.x
2. Un bloque `provider` para AWS en la región `eu-west-1`
3. Un recurso `aws_s3_bucket` con:
   - Nombre: `mi-primer-bucket-terraform-TUNOMBRE`
   - Tags: `Entorno = "practica"` y `Curso = "terraform"`

<details>
<summary>Ver solución</summary>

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

resource "aws_s3_bucket" "mi_primer_bucket" {
  bucket = "mi-primer-bucket-terraform-tunombre"

  tags = {
    Entorno = "practica"
    Curso   = "terraform"
  }
}
```

</details>

---

## 📚 Recursos adicionales

- [Documentación oficial de Terraform](https://www.terraform.io/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [HashiCorp Learn - Terraform](https://learn.hashicorp.com/terraform)
- [Terraform: Up & Running (Libro)](https://www.terraformupandrunning.com/)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Volver al índice](../README.md) | [Instalación y Primeros Pasos →](../02-instalacion-primeros-pasos/README.md) |
