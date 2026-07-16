# 🏗️ Terraform Course for Beginners

[![Terraform](https://img.shields.io/badge/Terraform-1.0+-623CE4?style=flat&logo=terraform)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-Examples-FF9900?style=flat&logo=amazon-aws)](https://aws.amazon.com/)
[![GCP](https://img.shields.io/badge/GCP-Examples-4285F4?style=flat&logo=google-cloud)](https://cloud.google.com/)
[![Idioma](https://img.shields.io/badge/Idioma-Español-red?style=flat)](README.md)
[![Language](https://img.shields.io/badge/Language-English-blue?style=flat)](README_EN.md)

> **Learn Terraform from scratch to advanced level with hands-on examples in AWS and GCP**

---

## 📖 About this Course

This course is designed to take you from the basics of Infrastructure as Code (IaC) to advanced Terraform techniques, following industry best practices.

### What will you learn?

- ✅ Infrastructure as Code (IaC) fundamentals
- ✅ Terraform syntax and structure (HCL)
- ✅ Resource management in AWS and GCP
- ✅ Variables, outputs, and state management
- ✅ Reusable modules
- ✅ Expressions, functions, and loops
- ✅ Remote backends and workspaces
- ✅ CI/CD integration with GitHub Actions
- ✅ Best practices and design patterns

### Prerequisites

- Basic command line (terminal) knowledge
- An AWS and/or GCP account (free tier is sufficient)
- Code editor (recommended: VS Code with Terraform extension)

---

## 📚 Course Index

| # | Lesson | Description |
|---|--------|-------------|
| 01 | [Introduction to Terraform](./01-introduccion/) | What is IaC? Why Terraform? Core concepts |
| 02 | [Installation and First Steps](./02-instalacion-primeros-pasos/) | Installation, provider setup, and your first resource |
| 03 | [Variables and Outputs](./03-variables-outputs/) | Configuration parameterization and data exposure |
| 04 | [Terraform State](./04-estado/) | State management, commands, and best practices |
| 05 | [Modules](./05-modulos/) | Creating and using reusable modules |
| 06 | [Data Sources](./06-data-sources/) | Querying existing infrastructure data |
| 07 | [Expressions and Functions](./07-expresiones-funciones/) | Built-in functions, expressions, and interpolation |
| 08 | [Conditionals and Loops](./08-condicionales-bucles/) | count, for_each, for, and conditional expressions |
| 09 | [Remote Backends](./09-backends-remotos/) | S3 and GCS backend configuration |
| 10 | [Workspaces](./10-workspaces/) | Multi-environment management |
| 11 | [Provisioners](./11-provisioners/) | local-exec, remote-exec, and file provisioner |
| 12 | [Resource Import](./12-import/) | Importing existing infrastructure |
| 13 | [Best Practices](./13-mejores-practicas/) | Project structure, naming, and security |
| 14 | [CI/CD with Terraform](./14-cicd/) | GitHub Actions pipelines for AWS and GCP |

---

## 🚀 How to Use This Course

### 1. Clone the repository

```bash
git clone https://github.com/your-username/terraform-course.git
cd terraform-course
```

### 2. Follow the lessons in order

Each lesson is designed to build upon the knowledge from previous ones. We recommend following them in order, especially if you're a beginner.

### 3. Practice with the exercises

Each lesson includes hands-on exercises. Use a sandbox/test environment to experiment safely.

### 4. Check the official documentation

- [Terraform Documentation](https://www.terraform.io/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Google Cloud Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)

---

## ⚠️ Important

> **Cost notice**: While most examples use resources within the AWS and GCP free tiers, some resources may incur costs. Make sure to destroy resources after each practice session with `terraform destroy`.

---

## 🤝 Contributing

Contributions are welcome. If you find errors or want to improve the content:

1. Fork the repository
2. Create a branch for your improvement (`git checkout -b feature/description`)
3. Commit your changes (`git commit -m 'Add feature X'`)
4. Push to the branch (`git push origin feature/description`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <b>Found this course useful? Give the repository a ⭐!</b>
</p>
