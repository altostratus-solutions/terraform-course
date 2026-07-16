# 📘 Lección 14: CI/CD con Terraform

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [¿Por qué CI/CD con Terraform?](#por-qué-cicd-con-terraform)
- [Flujo de trabajo recomendado](#flujo-de-trabajo-recomendado)
- [GitHub Actions para AWS](#github-actions-para-aws)
- [GitHub Actions para GCP](#github-actions-para-gcp)
- [Pipeline multi-entorno](#pipeline-multi-entorno)
- [Seguridad en pipelines](#seguridad-en-pipelines)
- [Mejores prácticas CI/CD](#mejores-prácticas-cicd)
- [Ejercicios](#ejercicios)

---

## ¿Por qué CI/CD con Terraform?

Automatizar el despliegue de infraestructura con CI/CD proporciona:

- ✅ **Consistencia**: Siempre el mismo proceso
- ✅ **Auditoría**: Quién, cuándo y qué se desplegó
- ✅ **Revisión**: Plan visible antes de aplicar
- ✅ **Seguridad**: Credenciales en el pipeline, no locales
- ✅ **Velocidad**: Despliegues más rápidos y seguros

### Diagrama del flujo

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  Push   │────▶│   CI    │────▶│  Plan   │────▶│ Review  │
│  to PR  │     │ (lint,  │     │ (plan   │     │ (humano │
│         │     │  fmt)   │     │  output)│     │  aprueba)│
└─────────┘     └─────────┘     └─────────┘     └────┬────┘
                                                      │
                                                      ▼
                                                 ┌─────────┐
                                                 │  Apply  │
                                                 │ (merge  │
                                                 │  a main)│
                                                 └─────────┘
```

---

## Flujo de trabajo recomendado

### Modelo GitOps para Terraform

1. **Desarrollador** crea una rama y hace cambios en `.tf`
2. **Push** a la rama dispara el pipeline CI
3. **Pipeline CI**: `fmt check` → `validate` → `plan`
4. **Plan** se publica como comentario en el PR
5. **Reviewer** aprueba el PR tras revisar el plan
6. **Merge a main** dispara el `terraform apply`

### Ramas recomendadas

```
main (producción)
├── develop (staging - opcional)
└── feature/* (desarrollo)
```

---

## GitHub Actions para AWS

### Estructura del proyecto

```
.github/
└── workflows/
    ├── terraform-plan.yml    # Se ejecuta en PRs
    └── terraform-apply.yml   # Se ejecuta al mergear a main
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
└── backend.tf
```

### Workflow: Plan en Pull Requests

```yaml
# .github/workflows/terraform-plan.yml
name: Terraform Plan

on:
  pull_request:
    branches: [main]
    paths:
      - 'terraform/**'

permissions:
  contents: read
  pull-requests: write

env:
  TF_VERSION: '1.6.0'
  WORKING_DIR: './terraform'

jobs:
  terraform-plan:
    name: Terraform Plan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: eu-west-1

      - name: Terraform Format Check
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform fmt -check -recursive

      - name: Terraform Init
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform init -input=false

      - name: Terraform Validate
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform validate

      - name: Terraform Plan
        id: plan
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform plan -no-color -input=false -out=tfplan
        continue-on-error: true

      - name: Comment Plan on PR
        uses: actions/github-script@v7
        with:
          script: |
            const output = `#### Terraform Plan 📋
            \`\`\`
            ${{ steps.plan.outputs.stdout }}
            \`\`\`
            *Pushed by: @${{ github.actor }}, Action: \`${{ github.event_name }}\`*`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })

      - name: Plan Status
        if: steps.plan.outcome == 'failure'
        run: exit 1
```

### Workflow: Apply en merge a main

```yaml
# .github/workflows/terraform-apply.yml
name: Terraform Apply

on:
  push:
    branches: [main]
    paths:
      - 'terraform/**'

permissions:
  contents: read

env:
  TF_VERSION: '1.6.0'
  WORKING_DIR: './terraform'

jobs:
  terraform-apply:
    name: Terraform Apply
    runs-on: ubuntu-latest
    environment: production  # Requiere aprobación manual

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: eu-west-1

      - name: Terraform Init
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform init -input=false

      - name: Terraform Plan
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform plan -no-color -input=false -out=tfplan

      - name: Terraform Apply
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform apply -input=false -auto-approve tfplan
```

### Configurar OIDC para AWS (sin secrets estáticos)

```hcl
# En AWS: crear el identity provider y role
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "github_actions" {
  name = "github-actions-terraform"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
        }
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:mi-org/mi-repo:*"
        }
      }
    }]
  })
}
```

---

## GitHub Actions para GCP

### Workflow: Plan en Pull Requests

```yaml
# .github/workflows/terraform-plan-gcp.yml
name: Terraform Plan (GCP)

on:
  pull_request:
    branches: [main]
    paths:
      - 'terraform/**'

permissions:
  contents: read
  pull-requests: write
  id-token: write  # Necesario para Workload Identity

env:
  TF_VERSION: '1.6.0'
  WORKING_DIR: './terraform'
  GCP_PROJECT_ID: 'mi-proyecto-id'
  GCP_REGION: 'europe-west1'

jobs:
  terraform-plan:
    name: Terraform Plan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

      - name: Setup Google Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Terraform Format Check
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform fmt -check -recursive

      - name: Terraform Init
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform init -input=false

      - name: Terraform Validate
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform validate

      - name: Terraform Plan
        id: plan
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform plan -no-color -input=false
        continue-on-error: true

      - name: Comment Plan on PR
        uses: actions/github-script@v7
        with:
          script: |
            const output = `#### Terraform Plan (GCP) 📋
            \`\`\`
            ${{ steps.plan.outputs.stdout }}
            \`\`\`
            *Pushed by: @${{ github.actor }}*`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })

      - name: Plan Status
        if: steps.plan.outcome == 'failure'
        run: exit 1
```

### Workflow: Apply en merge a main

```yaml
# .github/workflows/terraform-apply-gcp.yml
name: Terraform Apply (GCP)

on:
  push:
    branches: [main]
    paths:
      - 'terraform/**'

permissions:
  contents: read
  id-token: write

env:
  TF_VERSION: '1.6.0'
  WORKING_DIR: './terraform'

jobs:
  terraform-apply:
    name: Terraform Apply
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

      - name: Terraform Init
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform init -input=false

      - name: Terraform Apply
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform apply -input=false -auto-approve
```

### Configurar Workload Identity Federation (GCP)

```hcl
# Configurar WIF para GitHub Actions (sin service account keys)
resource "google_iam_workload_identity_pool" "github" {
  project                   = var.project_id
  workload_identity_pool_id = "github-pool"
  display_name              = "GitHub Actions Pool"
}

resource "google_iam_workload_identity_pool_provider" "github" {
  project                            = var.project_id
  workload_identity_pool_id          = google_iam_workload_identity_pool.github.workload_identity_pool_id
  workload_identity_pool_provider_id = "github-provider"
  display_name                       = "GitHub Provider"

  attribute_mapping = {
    "google.subject"       = "assertion.sub"
    "attribute.actor"      = "assertion.actor"
    "attribute.repository" = "assertion.repository"
  }

  oidc {
    issuer_uri = "https://token.actions.githubusercontent.com"
  }
}

resource "google_service_account_iam_member" "github_actions" {
  service_account_id = google_service_account.terraform.name
  role               = "roles/iam.workloadIdentityUser"
  member             = "principalSet://iam.googleapis.com/${google_iam_workload_identity_pool.github.name}/attribute.repository/mi-org/mi-repo"
}
```

---

## Pipeline multi-entorno

```yaml
# .github/workflows/terraform-multi-env.yml
name: Terraform Multi-Environment

on:
  push:
    branches: [main, develop]
    paths:
      - 'terraform/**'
  pull_request:
    branches: [main, develop]

jobs:
  determine-environment:
    runs-on: ubuntu-latest
    outputs:
      environment: ${{ steps.set-env.outputs.environment }}
    steps:
      - id: set-env
        run: |
          if [[ "${{ github.ref }}" == "refs/heads/main" ]]; then
            echo "environment=prod" >> $GITHUB_OUTPUT
          elif [[ "${{ github.ref }}" == "refs/heads/develop" ]]; then
            echo "environment=staging" >> $GITHUB_OUTPUT
          else
            echo "environment=dev" >> $GITHUB_OUTPUT
          fi

  terraform:
    needs: determine-environment
    runs-on: ubuntu-latest
    environment: ${{ needs.determine-environment.outputs.environment }}
    
    env:
      TF_WORKSPACE: ${{ needs.determine-environment.outputs.environment }}

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: '1.6.0'

      - name: Configure Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: eu-west-1

      - name: Terraform Init
        run: |
          cd terraform
          terraform init -input=false
          terraform workspace select ${{ env.TF_WORKSPACE }} || terraform workspace new ${{ env.TF_WORKSPACE }}

      - name: Terraform Plan
        if: github.event_name == 'pull_request'
        run: cd terraform && terraform plan -no-color -input=false

      - name: Terraform Apply
        if: github.event_name == 'push'
        run: cd terraform && terraform apply -input=false -auto-approve
```

---

## Seguridad en pipelines

### 1. Usa OIDC en lugar de secrets estáticos

```yaml
# ✅ Bien: OIDC (sin secrets de larga duración)
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
    aws-region: eu-west-1

# ❌ Mal: Access keys estáticas
- run: |
    export AWS_ACCESS_KEY_ID=${{ secrets.AWS_ACCESS_KEY }}
    export AWS_SECRET_ACCESS_KEY=${{ secrets.AWS_SECRET_KEY }}
```

### 2. Environments con protección

Configura environments en GitHub con:
- **Reviewers** obligatorios para producción
- **Branch protection** para main
- **Wait timer** antes de aplicar

### 3. Permisos mínimos en el workflow

```yaml
permissions:
  contents: read       # Leer código
  pull-requests: write # Comentar en PRs
  id-token: write      # OIDC
  # NO dar más permisos de los necesarios
```

### 4. Pinear versiones de actions

```yaml
# ✅ Bien: versión específica o hash
- uses: actions/checkout@v4
- uses: hashicorp/setup-terraform@v3

# ❌ Mal: branch o latest
- uses: actions/checkout@main
```

### 5. No mostrar secretos en logs

```yaml
- name: Terraform Plan
  run: terraform plan -no-color -input=false
  env:
    TF_VAR_db_password: ${{ secrets.DB_PASSWORD }}
```

---

## Mejores prácticas CI/CD

### 1. Separar plan de apply

```yaml
# Plan en PR → Revisión humana → Apply en merge
```

### 2. Usar -out para plans

```bash
# Guardar el plan exacto que se revisó
terraform plan -out=tfplan
terraform apply tfplan
```

### 3. Notificar en Slack/Teams

```yaml
- name: Notify Slack
  if: always()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: "Terraform ${{ job.status }} en ${{ env.ENVIRONMENT }}"
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### 4. Cache de providers

```yaml
- name: Cache Terraform providers
  uses: actions/cache@v4
  with:
    path: ~/.terraform.d/plugin-cache
    key: terraform-${{ hashFiles('**/.terraform.lock.hcl') }}
```

### 5. Drift detection programada

```yaml
name: Drift Detection
on:
  schedule:
    - cron: '0 8 * * 1-5'  # Lunes a viernes a las 8:00

jobs:
  detect-drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Terraform Plan
        run: |
          terraform init
          terraform plan -detailed-exitcode
        # Exit code 2 = hay drift
```

---

## Ejercicios

### Ejercicio 1: Pipeline básico para AWS

Crea un workflow de GitHub Actions que:
1. Ejecute `fmt`, `validate` y `plan` en PRs
2. Ejecute `apply` al mergear a main

### Ejercicio 2: Pipeline para GCP con Workload Identity

Configura un pipeline que use Workload Identity Federation en lugar de service account keys.

### Ejercicio 3: Pipeline multi-entorno

Crea un pipeline que:
- En PRs: ejecute plan para el entorno correspondiente
- En merge a `develop`: aplique en staging
- En merge a `main`: aplique en producción (con aprobación)

---

## 📚 Recursos adicionales

- [GitHub Actions para Terraform](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)
- [AWS OIDC con GitHub Actions](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [GCP Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [Terraform Cloud](https://www.terraform.io/cloud)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Mejores Prácticas](../13-mejores-practicas/README.md) | [Volver al índice →](../README.md) |
