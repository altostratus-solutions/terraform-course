# 📘 Lección 04: Estado de Terraform (State)

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Qué es el State?](#qué-es-el-state)
- [Estructura del archivo de estado](#estructura-del-archivo-de-estado)
- [Importancia del State](#importancia-del-state)
- [Comandos de terraform state](#comandos-de-terraform-state)
- [Gestión del State](#gestión-del-state)
- [State Lock](#state-lock)
- [Buenas prácticas](#buenas-prácticas)
- [Problemas comunes y soluciones](#problemas-comunes-y-soluciones)
- [Ejercicios prácticos](#ejercicios-prácticos)

---

## ¿Qué es el State?

El **State** (estado) es el corazón de Terraform. Es un archivo que mantiene un registro de todos los recursos gestionados por Terraform y su estado actual.

### ¿Por qué es necesario?

```
┌─────────────────────────────────────────────────────────────┐
│                    TU CONFIGURACIÓN (.tf)                    │
│                                                              │
│  resource "google_storage_bucket" "main" {                   │
│    name = "mi-bucket"                                        │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TERRAFORM STATE                           │
│                                                              │
│  {                                                           │
│    "resources": [{                                           │
│      "name": "main",                                         │
│      "type": "google_storage_bucket",                        │
│      "instances": [{                                         │
│        "attributes": {                                       │
│          "id": "mi-bucket",                                  │
│          "self_link": "..."                                  │
│        }                                                     │
│      }]                                                      │
│    }]                                                        │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    INFRAESTRUCTURA REAL                      │
│                                                              │
│  [GCP Cloud Storage Bucket: mi-bucket]                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

Terraform usa el state para:

- ✅ **Mapear** recursos de tu configuración a recursos reales
- ✅ **Rastrear** metadatos (IDs, atributos computados)
- ✅ **Mejorar rendimiento** al cachear información
- ✅ **Detectar drift** (cambios manuales en la infraestructura)
- ✅ **Gestionar dependencias** entre recursos

### Archivo por defecto

Por defecto, el state se guarda localmente en `terraform.tfstate`:

```bash
$ ls -la
.terraform/
main.tf
variables.tf
terraform.tfstate        # ← Archivo de estado
terraform.tfstate.backup # ← Backup automático
```

---

## Estructura del archivo de estado

El archivo `terraform.tfstate` es un JSON que contiene:

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "serial": 5,
  "lineage": "abc123-def456-...",
  "outputs": {
    "bucket_name": {
      "value": "mi-bucket-prod",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "google_storage_bucket",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/google\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "id": "mi-bucket-prod",
            "name": "mi-bucket-prod",
            "location": "EU",
            "storage_class": "STANDARD",
            "self_link": "https://www.googleapis.com/storage/v1/b/mi-bucket-prod",
            "labels": {
              "environment": "prod"
            }
          }
        }
      ]
    }
  ]
}
```

### Campos importantes

| Campo | Descripción |
|-------|-------------|
| `version` | Versión del formato del state |
| `terraform_version` | Versión de Terraform que creó el state |
| `serial` | Número incremental que cambia con cada modificación |
| `lineage` | ID único de la instancia del state |
| `outputs` | Valores de salida definidos |
| `resources` | Lista de recursos gestionados |

---

## Importancia del State

### 1. Mapeo de recursos

Sin el state, Terraform no sabría qué recursos ya existen:

```hcl
# Configuración
resource "aws_s3_bucket" "datos" {
  bucket = "mi-bucket-datos"
}
```

```json
// State - Mapea la configuración al recurso real
{
  "type": "aws_s3_bucket",
  "name": "datos",
  "instances": [{
    "attributes": {
      "id": "mi-bucket-datos",
      "arn": "arn:aws:s3:::mi-bucket-datos"
    }
  }]
}
```

### 2. Detección de cambios

```bash
# Terraform compara:
# 1. Tu configuración (.tf)
# 2. El state (terraform.tfstate)
# 3. La infraestructura real (API del cloud)

$ terraform plan

# google_storage_bucket.main will be updated in-place
~ resource "google_storage_bucket" "main" {
    ~ storage_class = "STANDARD" -> "NEARLINE"
  }
```

### 3. Metadatos

El state almacena información que no está en tu código:

```json
{
  "attributes": {
    "id": "mi-bucket-prod",
    "self_link": "https://www.googleapis.com/...",
    "url": "gs://mi-bucket-prod",
    "creation_time": "2024-01-15T10:30:00Z"
  }
}
```

---

## Comandos de terraform state

### terraform state list

Lista todos los recursos en el state.

```bash
$ terraform state list

google_storage_bucket.main
google_storage_bucket.backup
google_compute_network.vpc
google_compute_subnetwork.private
```

### terraform state show

Muestra detalles de un recurso específico.

```bash
$ terraform state show google_storage_bucket.main

# google_storage_bucket.main:
resource "google_storage_bucket" "main" {
    id                          = "mi-bucket-prod"
    location                    = "EU"
    name                        = "mi-bucket-prod"
    storage_class               = "STANDARD"
    url                         = "gs://mi-bucket-prod"

    labels = {
        "environment" = "prod"
    }

    versioning {
        enabled = true
    }
}
```

### terraform state mv

Mueve/renombra recursos en el state.

```bash
# Renombrar un recurso
$ terraform state mv google_storage_bucket.main google_storage_bucket.primary

# Mover a un módulo
$ terraform state mv google_storage_bucket.main module.storage.google_storage_bucket.main
```

**Caso de uso:** Renombrar recursos sin destruirlos y recrearlos.

```hcl
# Antes
resource "google_storage_bucket" "main" {
  name = "mi-bucket"
}

# Después (queremos cambiar el nombre del recurso, no del bucket)
resource "google_storage_bucket" "primary" {
  name = "mi-bucket"
}
```

```bash
# Sin state mv: Terraform destruiría main y crearía primary
# Con state mv: Solo actualiza el state
$ terraform state mv google_storage_bucket.main google_storage_bucket.primary

Move "google_storage_bucket.main" to "google_storage_bucket.primary"
Successfully moved 1 object(s).
```

### terraform state rm

Elimina un recurso del state (no lo destruye en la infraestructura).

```bash
$ terraform state rm google_storage_bucket.legacy

Removed google_storage_bucket.legacy
Successfully removed 1 resource instance(s).
```

**Caso de uso:** Cuando quieres que Terraform deje de gestionar un recurso sin eliminarlo.

### terraform state pull

Descarga el state remoto y lo muestra.

```bash
$ terraform state pull > state_backup.json
```

### terraform state push

Sube un state local al backend remoto. **¡Usar con mucho cuidado!**

```bash
$ terraform state push state_modified.json
```

### terraform refresh

Actualiza el state con el estado real de la infraestructura.

```bash
$ terraform refresh

google_storage_bucket.main: Refreshing state...
```

> ⚠️ `terraform refresh` está deprecado. Usa `terraform apply -refresh-only` en su lugar.

```bash
$ terraform apply -refresh-only
```

---

## Gestión del State

### State local vs remoto

| Aspecto | State Local | State Remoto |
|---------|-------------|--------------|
| **Ubicación** | `terraform.tfstate` local | S3, GCS, Azure Blob, etc. |
| **Colaboración** | ❌ Difícil | ✅ Fácil |
| **Seguridad** | ❌ En disco local | ✅ Encriptado |
| **Locking** | ❌ No | ✅ Sí |
| **Backup** | Manual | Automático |

### Configurar backend remoto (GCS)

```hcl
terraform {
  backend "gcs" {
    bucket  = "mi-terraform-state"
    prefix  = "terraform/state"
  }
}
```

### Configurar backend remoto (S3)

```hcl
terraform {
  backend "s3" {
    bucket         = "mi-terraform-state"
    key            = "terraform/state/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"  # Para locking
  }
}
```

> 📝 **Nota:** Veremos backends remotos en detalle en la [Lección 09](../09-backends-remotos/README.md).

---

## State Lock

El **locking** previene que múltiples usuarios modifiquen el state simultáneamente.

### Sin locking (problema)

```
Usuario A                    Usuario B
    │                            │
    ├─ terraform apply           │
    │                            ├─ terraform apply
    │   (lee state)              │   (lee state)
    │                            │
    │   (modifica state)         │   (modifica state)
    │                            │
    └─ guarda state ←─────────── CONFLICTO!
```

### Con locking (solución)

```
Usuario A                    Usuario B
    │                            │
    ├─ terraform apply           │
    │   (adquiere lock)          │
    │                            ├─ terraform apply
    │   (trabaja...)             │   (espera lock...)
    │                            │   
    └─ libera lock ──────────────┤
                                 │
                                 └─ (adquiere lock, trabaja...)
```

### Forzar desbloqueo

Si un proceso falla y deja el lock activo:

```bash
$ terraform force-unlock LOCK_ID

Do you really want to force-unlock?
  Terraform will remove the lock on the remote state.
  This will allow local Terraform commands to modify this state, even though it
  may still be in use. Only 'yes' will be accepted to confirm.

  Enter a value: yes

Terraform state has been successfully unlocked!
```

---

## Buenas prácticas

### 1. Nunca edites el state manualmente

```bash
# ❌ MAL
vim terraform.tfstate

# ✅ BIEN
terraform state mv ...
terraform state rm ...
```

### 2. Usa backend remoto

```hcl
# ✅ Siempre para entornos compartidos
terraform {
  backend "gcs" {
    bucket = "mi-terraform-state"
    prefix = "proyecto/entorno"
  }
}
```

### 3. Protege el state

El state puede contener datos sensibles (contraseñas, tokens):

```bash
# .gitignore
*.tfstate
*.tfstate.*
```

### 4. Habilita versionado en el bucket

```hcl
# GCP
resource "google_storage_bucket" "terraform_state" {
  name     = "mi-terraform-state"
  location = "EU"

  versioning {
    enabled = true
  }
}

# AWS
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

### 5. Separa states por entorno

```
terraform-states/
├── proyecto-a/
│   ├── dev/
│   │   └── terraform.tfstate
│   ├── staging/
│   │   └── terraform.tfstate
│   └── prod/
│       └── terraform.tfstate
└── proyecto-b/
    └── ...
```

### 6. Usa workspaces o directorios separados

```bash
# Opción 1: Workspaces
terraform workspace new dev
terraform workspace new prod

# Opción 2: Directorios separados
environments/
├── dev/
│   └── main.tf
├── staging/
│   └── main.tf
└── prod/
    └── main.tf
```

---

## Problemas comunes y soluciones

### Problema 1: State corrupto

**Síntomas:**
```bash
$ terraform plan
Error: Failed to load state
```

**Solución:**
```bash
# 1. Recuperar del backup
cp terraform.tfstate.backup terraform.tfstate

# 2. O del versionado del bucket
gsutil cp gs://mi-bucket/terraform/state/default.tfstate terraform.tfstate
```

### Problema 2: Recurso eliminado manualmente

**Síntomas:**
```bash
$ terraform plan
Error: Error reading resource: googleapi: Error 404: Not found
```

**Solución:**
```bash
# Eliminar del state el recurso que ya no existe
terraform state rm google_storage_bucket.eliminado

# O recrear el recurso
terraform apply
```

### Problema 3: Drift detectado

**Síntomas:**
```bash
$ terraform plan
# Muestra cambios que no esperabas
```

**Solución:**
```bash
# Opción 1: Actualizar state con estado real
terraform apply -refresh-only

# Opción 2: Revertir cambios en infraestructura
terraform apply
```

### Problema 4: Lock no liberado

**Síntomas:**
```bash
$ terraform apply
Error: Error acquiring the state lock
Lock Info:
  ID:        abc123...
  Path:      terraform.tfstate
  Operation: OperationTypeApply
```

**Solución:**
```bash
# Solo si estás seguro de que no hay otra operación en curso
terraform force-unlock abc123...
```

### Problema 5: State muy grande

**Síntomas:** Operaciones lentas, timeouts

**Solución:**
```bash
# Dividir en múltiples states
# Antes: Todo en un state

# Después:
# - networking/terraform.tfstate
# - compute/terraform.tfstate
# - storage/terraform.tfstate
```

---

## Ejercicios prácticos

### Ejercicio 1: Explorar el state

1. Crea una configuración simple con un bucket
2. Aplica la configuración
3. Explora el state con los comandos:

```bash
terraform state list
terraform state show google_storage_bucket.main
cat terraform.tfstate | jq .
```

### Ejercicio 2: Renombrar un recurso

1. Crea un recurso con nombre `bucket_old`
2. Aplica la configuración
3. Renombra el recurso a `bucket_new` en el código
4. Usa `terraform state mv` para evitar recreación
5. Verifica con `terraform plan` (no debe haber cambios)

<details>
<summary>Ver solución</summary>

```bash
# 1. Crear y aplicar
cat > main.tf << 'EOF'
resource "google_storage_bucket" "bucket_old" {
  name     = "mi-bucket-ejercicio-12345"
  location = "EU"
}
EOF

terraform init
terraform apply -auto-approve

# 2. Renombrar en código
cat > main.tf << 'EOF'
resource "google_storage_bucket" "bucket_new" {
  name     = "mi-bucket-ejercicio-12345"
  location = "EU"
}
EOF

# 3. Mover en state
terraform state mv google_storage_bucket.bucket_old google_storage_bucket.bucket_new

# 4. Verificar
terraform plan
# No changes. Your infrastructure matches the configuration.

# 5. Limpiar
terraform destroy -auto-approve
```

</details>

### Ejercicio 3: Recuperar de un error

1. Crea un bucket
2. Elimínalo manualmente desde la consola de GCP/AWS
3. Intenta ejecutar `terraform plan` (verás un error)
4. Resuelve el problema

<details>
<summary>Ver solución</summary>

```bash
# Opción A: Eliminar del state
terraform state rm google_storage_bucket.main

# Opción B: Recrear el recurso
terraform apply
```

</details>

### Ejercicio 4: Analizar el state JSON

1. Aplica una configuración
2. Usa `jq` para extraer información del state:
   - Número de recursos
   - Nombres de recursos
   - Versión de Terraform

<details>
<summary>Ver solución</summary>

```bash
# Número de recursos
cat terraform.tfstate | jq '.resources | length'

# Nombres de recursos
cat terraform.tfstate | jq '.resources[].name'

# Versión de Terraform
cat terraform.tfstate | jq '.terraform_version'

# Recursos con tipo y nombre
cat terraform.tfstate | jq '.resources[] | {type: .type, name: .name}'
```

</details>

---

## 📚 Recursos adicionales

- [State - Documentación oficial](https://www.terraform.io/language/state)
- [terraform state command](https://www.terraform.io/cli/commands/state)
- [Backends - Documentación oficial](https://www.terraform.io/language/settings/backends)
- [State Locking](https://www.terraform.io/language/state/locking)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Variables y Outputs](../03-variables-outputs/README.md) | [Módulos →](../05-modulos/README.md) |
