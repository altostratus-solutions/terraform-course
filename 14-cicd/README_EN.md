# 📘 Lesson 14: CI/CD with Terraform

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Why CI/CD with Terraform?](#why-cicd-with-terraform)
- [Recommended workflow](#recommended-workflow)
- [GitHub Actions for AWS](#github-actions-for-aws)
- [GitHub Actions for GCP](#github-actions-for-gcp)
- [Multi-environment pipeline](#multi-environment-pipeline)
- [Pipeline security](#pipeline-security)
- [CI/CD best practices](#cicd-best-practices)
- [Exercises](#exercises)

---

## Why CI/CD with Terraform?

Automating infrastructure deployment with CI/CD provides:

- ✅ **Consistency**: Always the same process
- ✅ **Audit**: Who, when, and what was deployed
- ✅ **Review**: Visible plan before applying
- ✅ **Security**: Credentials in pipeline, not local
- ✅ **Speed**: Faster, safer deployments

### Flow diagram

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  Push   │────▶│   CI    │────▶│  Plan   │────▶│ Review  │
│  to PR  │     │ (lint,  │     │ (plan   │     │ (human  │
│         │     │  fmt)   │     │  output)│     │ approves)│
└─────────┘     └─────────┘     └─────────┘     └────┬────┘
                                                      │
                                                      ▼
                                                 ┌─────────┐
                                                 │  Apply  │
                                                 │ (merge  │
                                                 │ to main)│
                                                 └─────────┘
```

---

## Recommended workflow

### GitOps model for Terraform

1. **Developer** creates branch and makes `.tf` changes
2. **Push** to branch triggers CI pipeline
3. **CI pipeline**: `fmt check` → `validate` → `plan`
4. **Plan** is published as PR comment
5. **Reviewer** approves PR after reviewing plan
6. **Merge to main** triggers `terraform apply`

---

## GitHub Actions for AWS

### Workflow: Plan on Pull Requests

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

### Workflow: Apply on merge to main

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
    environment: production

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

      - name: Terraform Apply
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform apply -input=false -auto-approve
```

### Configure OIDC for AWS (no static secrets)

```hcl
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
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:my-org/my-repo:*"
        }
      }
    }]
  })
}
```

---

## GitHub Actions for GCP

### Workflow: Plan on Pull Requests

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
  id-token: write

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

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

      - name: Terraform Init
        working-directory: ${{ env.WORKING_DIR }}
        run: terraform init -input=false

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
            \`\`\``;
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })
```

### Configure Workload Identity Federation (GCP)

```hcl
resource "google_iam_workload_identity_pool" "github" {
  project                   = var.project_id
  workload_identity_pool_id = "github-pool"
  display_name              = "GitHub Actions Pool"
}

resource "google_iam_workload_identity_pool_provider" "github" {
  project                            = var.project_id
  workload_identity_pool_id          = google_iam_workload_identity_pool.github.workload_identity_pool_id
  workload_identity_pool_provider_id = "github-provider"

  attribute_mapping = {
    "google.subject"       = "assertion.sub"
    "attribute.repository" = "assertion.repository"
  }

  oidc {
    issuer_uri = "https://token.actions.githubusercontent.com"
  }
}

resource "google_service_account_iam_member" "github_actions" {
  service_account_id = google_service_account.terraform.name
  role               = "roles/iam.workloadIdentityUser"
  member             = "principalSet://iam.googleapis.com/${google_iam_workload_identity_pool.github.name}/attribute.repository/my-org/my-repo"
}
```

---

## Multi-environment pipeline

```yaml
# .github/workflows/terraform-multi-env.yml
name: Terraform Multi-Environment

on:
  push:
    branches: [main, develop]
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

    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3

      - name: Terraform Init & Workspace
        run: |
          cd terraform
          terraform init -input=false
          terraform workspace select ${{ needs.determine-environment.outputs.environment }} || \
            terraform workspace new ${{ needs.determine-environment.outputs.environment }}

      - name: Terraform Plan
        if: github.event_name == 'pull_request'
        run: cd terraform && terraform plan -no-color -input=false

      - name: Terraform Apply
        if: github.event_name == 'push'
        run: cd terraform && terraform apply -input=false -auto-approve
```

---

## Pipeline security

### 1. Use OIDC instead of static secrets

```yaml
# ✅ Good: OIDC (no long-lived secrets)
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}

# ❌ Bad: Static access keys
- run: export AWS_ACCESS_KEY_ID=${{ secrets.AWS_KEY }}
```

### 2. Environments with protection

Configure GitHub environments with:
- Mandatory **reviewers** for production
- **Branch protection** for main
- **Wait timer** before applying

### 3. Minimum workflow permissions

```yaml
permissions:
  contents: read
  pull-requests: write
  id-token: write
```

### 4. Pin action versions

```yaml
# ✅ Good
- uses: actions/checkout@v4
- uses: hashicorp/setup-terraform@v3

# ❌ Bad
- uses: actions/checkout@main
```

---

## CI/CD best practices

### 1. Separate plan from apply

### 2. Use -out for plans

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

### 3. Cache providers

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.terraform.d/plugin-cache
    key: terraform-${{ hashFiles('**/.terraform.lock.hcl') }}
```

### 4. Scheduled drift detection

```yaml
on:
  schedule:
    - cron: '0 8 * * 1-5'  # Weekdays at 8:00

jobs:
  detect-drift:
    steps:
      - run: terraform plan -detailed-exitcode
        # Exit code 2 = drift detected
```

### 5. Notifications

```yaml
- name: Notify Slack
  if: always()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: "Terraform ${{ job.status }} in ${{ env.ENVIRONMENT }}"
```

---

## Exercises

### Exercise 1: Basic AWS pipeline

Create a GitHub Actions workflow that:
1. Runs `fmt`, `validate`, and `plan` on PRs
2. Runs `apply` on merge to main

### Exercise 2: GCP pipeline with Workload Identity

Configure a pipeline using Workload Identity Federation instead of service account keys.

### Exercise 3: Multi-environment pipeline

Create a pipeline that:
- On PRs: runs plan for the corresponding environment
- On merge to `develop`: applies to staging
- On merge to `main`: applies to production (with approval)

---

## 📚 Additional resources

- [GitHub Actions for Terraform](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions)
- [AWS OIDC with GitHub Actions](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [GCP Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [Terraform Cloud](https://www.terraform.io/cloud)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Best Practices](../13-mejores-practicas/README_EN.md) | [Back to index →](../README_EN.md) |
