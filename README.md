# 🏗️ Curso de Terraform para Principiantes

[![Terraform](https://img.shields.io/badge/Terraform-1.0+-623CE4?style=flat&logo=terraform)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-Ejemplos-FF9900?style=flat&logo=amazon-aws)](https://aws.amazon.com/)
[![GCP](https://img.shields.io/badge/GCP-Ejemplos-4285F4?style=flat&logo=google-cloud)](https://cloud.google.com/)
[![Idioma](https://img.shields.io/badge/Idioma-Español-red?style=flat)](README.md)
[![Language](https://img.shields.io/badge/Language-English-blue?style=flat)](README_EN.md)

> **Aprende Terraform desde cero hasta nivel avanzado con ejemplos prácticos en AWS y GCP**

---

## 📖 Acerca de este curso

Este curso está diseñado para llevarte desde los conceptos básicos de Infraestructura como Código (IaC) hasta técnicas avanzadas de Terraform, siguiendo las mejores prácticas de la industria.

### ¿Qué aprenderás?

- ✅ Fundamentos de Infraestructura como Código (IaC)
- ✅ Sintaxis y estructura de Terraform (HCL)
- ✅ Gestión de recursos en AWS y GCP
- ✅ Variables, outputs y gestión del estado
- ✅ Módulos reutilizables
- ✅ Expresiones, funciones y bucles
- ✅ Backends remotos y workspaces
- ✅ Integración CI/CD con GitHub Actions
- ✅ Mejores prácticas y patrones de diseño

### Requisitos previos

- Conocimientos básicos de línea de comandos (terminal)
- Una cuenta en AWS y/o GCP (nivel gratuito suficiente)
- Editor de código (recomendado: VS Code con extensión de Terraform)

---

## 📚 Índice del Curso

| # | Lección | Descripción |
|---|---------|-------------|
| 01 | [Introducción a Terraform](./01-introduccion/) | ¿Qué es IaC? ¿Por qué Terraform? Conceptos fundamentales |
| 02 | [Instalación y Primeros Pasos](./02-instalacion-primeros-pasos/) | Instalación, configuración de providers y tu primer recurso |
| 03 | [Variables y Outputs](./03-variables-outputs/) | Parametrización de configuraciones y exposición de datos |
| 04 | [Estado de Terraform](./04-estado/) | Gestión del state, comandos y mejores prácticas |
| 05 | [Módulos](./05-modulos/) | Creación y uso de módulos reutilizables |
| 06 | [Data Sources](./06-data-sources/) | Consulta de datos existentes en tu infraestructura |
| 07 | [Expresiones y Funciones](./07-expresiones-funciones/) | Funciones built-in, expresiones e interpolación |
| 08 | [Condicionales y Bucles](./08-condicionales-bucles/) | count, for_each, for y expresiones condicionales |
| 09 | [Backends Remotos](./09-backends-remotos/) | Configuración de S3 y GCS como backends |
| 10 | [Workspaces](./10-workspaces/) | Gestión de múltiples entornos |
| 11 | [Provisioners](./11-provisioners/) | local-exec, remote-exec y file provisioner |
| 12 | [Import de Recursos](./12-import/) | Importación de infraestructura existente |
| 13 | [Mejores Prácticas](./13-mejores-practicas/) | Estructura de proyectos, naming y seguridad |
| 14 | [CI/CD con Terraform](./14-cicd/) | Pipelines con GitHub Actions para AWS y GCP |

---

## 🚀 Cómo usar este curso

### 1. Clona el repositorio

```bash
git clone https://github.com/tu-usuario/terraform-course.git
cd terraform-course
```

### 2. Sigue las lecciones en orden

Cada lección está diseñada para construir sobre los conocimientos de las anteriores. Te recomendamos seguirlas en orden, especialmente si eres principiante.

### 3. Practica con los ejercicios

Cada lección incluye ejercicios prácticos. Utiliza un entorno de sandbox/test para experimentar sin riesgos.

### 4. Consulta la documentación oficial

- [Documentación de Terraform](https://www.terraform.io/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Google Cloud Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)

---

## ⚠️ Importante

> **Nota sobre costes**: Aunque la mayoría de ejemplos utilizan recursos dentro del nivel gratuito de AWS y GCP, algunos recursos pueden generar costes. Asegúrate de destruir los recursos después de cada práctica con `terraform destroy`.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si encuentras errores o quieres mejorar el contenido:

1. Haz un fork del repositorio
2. Crea una rama con tu mejora (`git checkout -b mejora/descripcion`)
3. Haz commit de tus cambios (`git commit -m 'Añade mejora X'`)
4. Haz push a la rama (`git push origin mejora/descripcion`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

<p align="center">
  <b>¿Te ha sido útil este curso? ¡Dale una ⭐ al repositorio!</b>
</p>
