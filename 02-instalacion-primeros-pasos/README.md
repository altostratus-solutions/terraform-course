# 📘 Lección 02: Instalación y Primeros Pasos

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [Instalación de Terraform](#instalación-de-terraform)
- [Verificar la instalación](#verificar-la-instalación)
- [Configuración del editor](#configuración-del-editor)
- [Configuración de credenciales](#configuración-de-credenciales)
- [Tu primer proyecto Terraform](#tu-primer-proyecto-terraform)
- [Comandos básicos de Terraform](#comandos-básicos-de-terraform)
- [Ejercicios prácticos](#ejercicios-prácticos)

---

## Instalación de Terraform

### macOS

#### Opción 1: Homebrew (Recomendado)

```bash
# Instalar Terraform
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Actualizar Terraform
brew upgrade hashicorp/tap/terraform
```

#### Opción 2: Descarga manual

```bash
# Descargar desde https://www.terraform.io/downloads
# Descomprimir y mover al PATH
sudo mv terraform /usr/local/bin/
```

### Linux (Ubuntu/Debian)

```bash
# Añadir la clave GPG de HashiCorp
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Añadir el repositorio
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Instalar Terraform
sudo apt update && sudo apt install terraform
```

### Linux (RHEL/CentOS/Fedora)

```bash
# Añadir el repositorio
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo

# Instalar Terraform
sudo yum -y install terraform
```

### Windows

#### Opción 1: Chocolatey

```powershell
choco install terraform
```

#### Opción 2: Scoop

```powershell
scoop install terraform
```

#### Opción 3: Descarga manual

1. Descarga el archivo ZIP desde [terraform.io/downloads](https://www.terraform.io/downloads)
2. Extrae `terraform.exe`
3. Añade la ubicación al PATH del sistema

---

## Verificar la instalación

```bash
# Verificar versión instalada
terraform version

# Salida esperada:
# Terraform v1.x.x
# on darwin_arm64 (o tu plataforma)
```

```bash
# Ver comandos disponibles
terraform -help

# Ayuda de un comando específico
terraform plan -help
```

---

## Configuración del editor

### Visual Studio Code (Recomendado)

Instala la extensión oficial de HashiCorp:

1. Abre VS Code
2. Ve a Extensions (Cmd+Shift+X / Ctrl+Shift+X)
3. Busca "HashiCorp Terraform"
4. Instala la extensión oficial

**Funcionalidades de la extensión:**

- ✅ Resaltado de sintaxis
- ✅ Autocompletado inteligente
- ✅ Formateo automático
- ✅ Validación de código
- ✅ Navegación de código (Go to Definition)

### Configuración recomendada de VS Code

Añade a tu `settings.json`:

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

## Configuración de credenciales

### Google Cloud Platform (GCP)

#### Paso 1: Instalar Google Cloud CLI

```bash
# macOS
brew install google-cloud-sdk

# Ubuntu/Debian
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
sudo apt update && sudo apt install google-cloud-cli
```

#### Paso 2: Autenticarse

```bash
# Iniciar sesión (abre navegador)
gcloud auth login

# Configurar proyecto por defecto
gcloud config set project TU_PROYECTO_ID

# Crear credenciales para aplicaciones (incluye Terraform)
gcloud auth application-default login
```

#### Paso 3: Verificar

```bash
# Listar proyectos accesibles
gcloud projects list

# Ver configuración actual
gcloud config list
```

### Amazon Web Services (AWS)

#### Paso 1: Instalar AWS CLI

```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

#### Paso 2: Configurar credenciales

```bash
# Configuración interactiva
aws configure

# Te pedirá:
# AWS Access Key ID: TU_ACCESS_KEY
# AWS Secret Access Key: TU_SECRET_KEY
# Default region name: eu-west-1
# Default output format: json
```

#### Paso 3: Verificar

```bash
# Verificar identidad
aws sts get-caller-identity

# Listar buckets S3 (prueba de permisos)
aws s3 ls
```

### Métodos alternativos de autenticación

#### Variables de entorno (GCP)

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/ruta/a/tu/service-account.json"
export GOOGLE_PROJECT="tu-proyecto-id"
```

#### Variables de entorno (AWS)

```bash
export AWS_ACCESS_KEY_ID="tu-access-key"
export AWS_SECRET_ACCESS_KEY="tu-secret-key"
export AWS_DEFAULT_REGION="eu-west-1"
```

> ⚠️ **Nota de seguridad**: Nunca incluyas credenciales directamente en tu código Terraform ni las subas a repositorios Git.

---

## Tu primer proyecto Terraform

### Estructura de un proyecto

```
mi-proyecto-terraform/
├── main.tf           # Recursos principales
├── variables.tf      # Declaración de variables
├── outputs.tf        # Valores de salida
├── providers.tf      # Configuración de providers
├── terraform.tfvars  # Valores de variables (no subir a Git)
└── .gitignore        # Archivos a ignorar
```

### Ejemplo 1: Bucket en GCP

Crea un directorio y los siguientes archivos:

```bash
mkdir mi-primer-proyecto && cd mi-primer-proyecto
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
  description = "ID del proyecto de GCP"
  type        = string
}

variable "region" {
  description = "Región de GCP"
  type        = string
  default     = "europe-west1"
}

variable "bucket_name" {
  description = "Nombre del bucket (debe ser único globalmente)"
  type        = string
}
```

**main.tf**
```hcl
# Crear un bucket de Cloud Storage
resource "google_storage_bucket" "mi_bucket" {
  name          = var.bucket_name
  location      = var.region
  force_destroy = true

  # Configuración de ciclo de vida
  lifecycle_rule {
    condition {
      age = 30  # días
    }
    action {
      type = "Delete"
    }
  }

  # Etiquetas
  labels = {
    entorno = "desarrollo"
    creado  = "terraform"
  }
}
```

**outputs.tf**
```hcl
output "bucket_url" {
  description = "URL del bucket creado"
  value       = google_storage_bucket.mi_bucket.url
}

output "bucket_self_link" {
  description = "Self link del bucket"
  value       = google_storage_bucket.mi_bucket.self_link
}
```

**terraform.tfvars**
```hcl
project_id  = "tu-proyecto-id"
region      = "europe-west1"
bucket_name = "mi-bucket-terraform-demo-12345"  # Cambia por un nombre único
```

**.gitignore**
```
# Archivos de estado
*.tfstate
*.tfstate.*
.terraform/

# Variables con secretos
terraform.tfvars
*.auto.tfvars

# Logs
crash.log
crash.*.log

# Archivos del sistema
.DS_Store
*.swp
```

### Ejemplo 2: Bucket en AWS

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
  description = "Región de AWS"
  type        = string
  default     = "eu-west-1"
}

variable "bucket_name" {
  description = "Nombre del bucket S3 (debe ser único globalmente)"
  type        = string
}

variable "environment" {
  description = "Entorno de despliegue"
  type        = string
  default     = "desarrollo"
}
```

**main.tf**
```hcl
# Crear bucket S3
resource "aws_s3_bucket" "mi_bucket" {
  bucket = var.bucket_name

  tags = {
    Name        = var.bucket_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# Configurar versionado
resource "aws_s3_bucket_versioning" "mi_bucket_versioning" {
  bucket = aws_s3_bucket.mi_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Bloquear acceso público
resource "aws_s3_bucket_public_access_block" "mi_bucket_public_access" {
  bucket = aws_s3_bucket.mi_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**outputs.tf**
```hcl
output "bucket_id" {
  description = "ID del bucket S3"
  value       = aws_s3_bucket.mi_bucket.id
}

output "bucket_arn" {
  description = "ARN del bucket S3"
  value       = aws_s3_bucket.mi_bucket.arn
}

output "bucket_domain_name" {
  description = "Nombre de dominio del bucket"
  value       = aws_s3_bucket.mi_bucket.bucket_domain_name
}
```

**terraform.tfvars**
```hcl
region      = "eu-west-1"
bucket_name = "mi-bucket-terraform-aws-12345"  # Cambia por un nombre único
environment = "desarrollo"
```

---

## Comandos básicos de Terraform

### terraform init

Inicializa el directorio de trabajo. Descarga providers y configura el backend.

```bash
terraform init
```

**Salida esperada:**
```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/google versions matching "~> 5.0"...
- Installing hashicorp/google v5.x.x...
- Installed hashicorp/google v5.x.x

Terraform has been successfully initialized!
```

### terraform validate

Valida la sintaxis y configuración.

```bash
terraform validate

# Salida esperada:
# Success! The configuration is valid.
```

### terraform fmt

Formatea los archivos `.tf` según el estilo estándar.

```bash
# Formatear archivos
terraform fmt

# Formatear recursivamente
terraform fmt -recursive

# Ver cambios sin aplicar
terraform fmt -check -diff
```

### terraform plan

Muestra los cambios que se aplicarán.

```bash
terraform plan
```

**Salida esperada:**
```
Terraform will perform the following actions:

  # google_storage_bucket.mi_bucket will be created
  + resource "google_storage_bucket" "mi_bucket" {
      + force_destroy = true
      + id            = (known after apply)
      + location      = "EUROPE-WEST1"
      + name          = "mi-bucket-terraform-demo-12345"
      + url           = (known after apply)
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### terraform apply

Aplica los cambios en la infraestructura.

```bash
# Aplicar con confirmación
terraform apply

# Aplicar sin confirmación (usar con cuidado)
terraform apply -auto-approve
```

### terraform show

Muestra el estado actual.

```bash
terraform show
```

### terraform output

Muestra los valores de salida.

```bash
# Todos los outputs
terraform output

# Un output específico
terraform output bucket_url

# Output en formato JSON
terraform output -json
```

### terraform destroy

Destruye toda la infraestructura gestionada.

```bash
# Destruir con confirmación
terraform destroy

# Destruir sin confirmación (usar con mucho cuidado)
terraform destroy -auto-approve
```

### Resumen de comandos

| Comando | Descripción |
|---------|-------------|
| `terraform init` | Inicializa el proyecto |
| `terraform validate` | Valida la configuración |
| `terraform fmt` | Formatea el código |
| `terraform plan` | Muestra cambios pendientes |
| `terraform apply` | Aplica los cambios |
| `terraform show` | Muestra el estado |
| `terraform output` | Muestra valores de salida |
| `terraform destroy` | Destruye la infraestructura |

---

## Ejercicios prácticos

### Ejercicio 1: Crear tu primer bucket en GCP

1. Crea un nuevo directorio `ejercicio-gcp`
2. Copia los archivos del Ejemplo 1 (GCP)
3. Modifica `terraform.tfvars` con tu proyecto y un nombre de bucket único
4. Ejecuta:
   ```bash
   terraform init
   terraform validate
   terraform plan
   terraform apply
   ```
5. Verifica en la consola de GCP que el bucket existe
6. Destruye los recursos:
   ```bash
   terraform destroy
   ```

### Ejercicio 2: Crear tu primer bucket en AWS

1. Crea un nuevo directorio `ejercicio-aws`
2. Copia los archivos del Ejemplo 2 (AWS)
3. Modifica `terraform.tfvars` con un nombre de bucket único
4. Ejecuta los comandos de Terraform
5. Verifica en la consola de AWS que el bucket existe
6. Destruye los recursos

### Ejercicio 3: Modificar recursos existentes

1. Usando el ejercicio 1 o 2, aplica la configuración inicial
2. Modifica `main.tf` para añadir una nueva etiqueta:
   ```hcl
   labels = {
     entorno   = "desarrollo"
     creado    = "terraform"
     ejercicio = "leccion02"  # Nueva etiqueta
   }
   ```
3. Ejecuta `terraform plan` y observa los cambios
4. Aplica los cambios con `terraform apply`
5. Destruye los recursos

### Ejercicio 4: Explorar errores comunes

Intenta provocar estos errores y observa los mensajes:

1. **Nombre de bucket duplicado**: Usa un nombre de bucket que ya existe
2. **Credenciales incorrectas**: Modifica temporalmente tus credenciales
3. **Error de sintaxis**: Quita una llave `}` de un archivo
4. **Variable no definida**: Borra una variable de `terraform.tfvars`

> 💡 **Tip**: Entender los mensajes de error de Terraform te ayudará a depurar problemas más rápido en el futuro.

---

## 📚 Recursos adicionales

- [Documentación de terraform init](https://www.terraform.io/cli/commands/init)
- [Documentación de terraform plan](https://www.terraform.io/cli/commands/plan)
- [Documentación de terraform apply](https://www.terraform.io/cli/commands/apply)
- [Provider de GCP](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Provider de AWS](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Introducción a Terraform](../01-introduccion/README.md) | [Variables y Outputs →](../03-variables-outputs/README.md) |
