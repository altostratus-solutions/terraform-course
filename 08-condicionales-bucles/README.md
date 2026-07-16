# 📘 Lección 08: Condicionales y Bucles

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [Introducción](#introducción)
- [Expresiones condicionales](#expresiones-condicionales)
- [count](#count)
- [for_each](#for_each)
- [Expresiones for](#expresiones-for)
- [dynamic blocks](#dynamic-blocks)
- [Comparación count vs for_each](#comparación-count-vs-for_each)
- [Patrones comunes](#patrones-comunes)
- [Ejemplos prácticos](#ejemplos-prácticos)
- [Ejercicios](#ejercicios)

---

## Introducción

Terraform no tiene estructuras de control tradicionales como `if/else` o bucles `while/for` de programación imperativa. En su lugar, utiliza:

- **Expresiones condicionales**: Para elegir entre valores
- **count**: Para crear múltiples instancias de un recurso
- **for_each**: Para crear recursos basados en un mapa o conjunto
- **Expresiones for**: Para transformar colecciones
- **dynamic blocks**: Para crear bloques anidados dinámicamente

---

## Expresiones condicionales

### Operador ternario

```hcl
# Sintaxis: CONDITION ? TRUE_VALUE : FALSE_VALUE

# Ejemplo básico
locals {
  instance_type = var.environment == "prod" ? "m5.large" : "t3.micro"
}

# Múltiples condiciones anidadas
locals {
  instance_type = (
    var.environment == "prod" ? "m5.large" :
    var.environment == "staging" ? "t3.medium" :
    "t3.micro"
  )
}
```

### Condicional con count

```hcl
# Crear recurso solo si la condición es verdadera
resource "aws_eip" "nat" {
  count = var.enable_nat_gateway ? 1 : 0
  
  domain = "vpc"
  
  tags = {
    Name = "nat-eip"
  }
}

# Referenciar recurso condicional
resource "aws_nat_gateway" "main" {
  count = var.enable_nat_gateway ? 1 : 0
  
  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public[0].id
}
```

### Condicional con valores null

```hcl
variable "custom_ami" {
  description = "AMI personalizada (null para usar default)"
  type        = string
  default     = null
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "server" {
  # Usar custom_ami si existe, sino usar data source
  ami           = var.custom_ami != null ? var.custom_ami : data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

---

## count

### Uso básico

```hcl
variable "instance_count" {
  default = 3
}

resource "aws_instance" "server" {
  count = var.instance_count
  
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  
  tags = {
    Name = "server-${count.index}"
  }
}

# Acceder a instancias específicas
output "first_instance_id" {
  value = aws_instance.server[0].id
}

output "all_instance_ids" {
  value = aws_instance.server[*].id
}
```

### count condicional

```hcl
variable "create_database" {
  type    = bool
  default = true
}

resource "aws_db_instance" "main" {
  count = var.create_database ? 1 : 0
  
  identifier        = "my-database"
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  # ...
}

# Referencia condicional
output "database_endpoint" {
  value = var.create_database ? aws_db_instance.main[0].endpoint : null
}
```

### count con length

```hcl
variable "availability_zones" {
  default = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
}

resource "aws_subnet" "private" {
  count = length(var.availability_zones)
  
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone = var.availability_zones[count.index]
  
  tags = {
    Name = "private-${var.availability_zones[count.index]}"
  }
}
```

---

## for_each

### Con set (conjunto)

```hcl
variable "bucket_names" {
  type    = set(string)
  default = ["datos", "logs", "backup"]
}

resource "aws_s3_bucket" "buckets" {
  for_each = var.bucket_names
  
  bucket = "mi-empresa-${each.value}-${var.environment}"
  
  tags = {
    Name = each.value
  }
}

# Acceder a un bucket específico
output "logs_bucket_arn" {
  value = aws_s3_bucket.buckets["logs"].arn
}

# Todos los ARNs
output "all_bucket_arns" {
  value = { for k, v in aws_s3_bucket.buckets : k => v.arn }
}
```

### Con map (mapa)

```hcl
variable "instances" {
  type = map(object({
    instance_type = string
    ami           = string
    subnet_id     = string
  }))
  default = {
    web = {
      instance_type = "t3.micro"
      ami           = "ami-12345678"
      subnet_id     = "subnet-web"
    }
    api = {
      instance_type = "t3.small"
      ami           = "ami-12345678"
      subnet_id     = "subnet-api"
    }
    worker = {
      instance_type = "t3.medium"
      ami           = "ami-12345678"
      subnet_id     = "subnet-worker"
    }
  }
}

resource "aws_instance" "servers" {
  for_each = var.instances
  
  ami           = each.value.ami
  instance_type = each.value.instance_type
  subnet_id     = each.value.subnet_id
  
  tags = {
    Name = each.key  # "web", "api", "worker"
    Role = each.key
  }
}
```

### for_each condicional

```hcl
variable "environments" {
  type = map(object({
    enabled       = bool
    instance_type = string
    replicas      = number
  }))
  default = {
    dev = {
      enabled       = true
      instance_type = "t3.micro"
      replicas      = 1
    }
    staging = {
      enabled       = true
      instance_type = "t3.small"
      replicas      = 2
    }
    prod = {
      enabled       = false  # Deshabilitado
      instance_type = "m5.large"
      replicas      = 3
    }
  }
}

# Solo crear recursos para entornos habilitados
resource "aws_instance" "servers" {
  for_each = {
    for name, config in var.environments : name => config
    if config.enabled
  }
  
  ami           = data.aws_ami.amazon_linux.id
  instance_type = each.value.instance_type
  
  tags = {
    Name        = "server-${each.key}"
    Environment = each.key
  }
}
```

### toset para convertir lista a conjunto

```hcl
variable "users" {
  type    = list(string)
  default = ["alice", "bob", "charlie"]
}

resource "aws_iam_user" "users" {
  for_each = toset(var.users)
  
  name = each.value
  
  tags = {
    Name = each.value
  }
}
```

---

## Expresiones for

### Transformar listas

```hcl
variable "names" {
  default = ["alice", "bob", "charlie"]
}

locals {
  # Lista a lista (transformar)
  upper_names = [for name in var.names : upper(name)]
  # ["ALICE", "BOB", "CHARLIE"]
  
  # Lista a lista (con índice)
  indexed_names = [for i, name in var.names : "${i}: ${name}"]
  # ["0: alice", "1: bob", "2: charlie"]
  
  # Lista a lista (filtrar)
  long_names = [for name in var.names : name if length(name) > 3]
  # ["alice", "charlie"]
}
```

### Transformar mapas

```hcl
variable "users" {
  default = {
    alice   = { role = "admin", active = true }
    bob     = { role = "user", active = true }
    charlie = { role = "user", active = false }
  }
}

locals {
  # Mapa a lista
  user_roles = [for name, user in var.users : "${name} is ${user.role}"]
  # ["alice is admin", "bob is user", "charlie is user"]
  
  # Mapa a mapa (transformar valores)
  user_status = { for name, user in var.users : name => user.active ? "active" : "inactive" }
  # {alice = "active", bob = "active", charlie = "inactive"}
  
  # Mapa a mapa (filtrar)
  active_users = { for name, user in var.users : name => user if user.active }
  # {alice = {...}, bob = {...}}
  
  # Mapa a mapa (cambiar claves)
  users_by_role = { for name, user in var.users : user.role => name... }
  # {admin = ["alice"], user = ["bob", "charlie"]}
}
```

### Agrupar con ...

```hcl
variable "servers" {
  default = [
    { name = "web-1", type = "web" },
    { name = "web-2", type = "web" },
    { name = "api-1", type = "api" },
    { name = "db-1", type = "database" },
  ]
}

locals {
  # Agrupar por tipo
  servers_by_type = {
    for server in var.servers : server.type => server.name...
  }
  # {
  #   web      = ["web-1", "web-2"]
  #   api      = ["api-1"]
  #   database = ["db-1"]
  # }
}
```

---

## dynamic blocks

Los **dynamic blocks** permiten generar bloques de configuración repetitivos dinámicamente.

### Sintaxis básica

```hcl
dynamic "BLOCK_NAME" {
  for_each = COLLECTION
  
  content {
    # Configuración del bloque
    # Acceder a valores con: BLOCK_NAME.value o BLOCK_NAME.key
  }
}
```

### Ejemplo: Security Group con reglas dinámicas

```hcl
variable "ingress_rules" {
  type = list(object({
    port        = number
    protocol    = string
    cidr_blocks = list(string)
    description = string
  }))
  default = [
    {
      port        = 80
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
      description = "HTTP"
    },
    {
      port        = 443
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
      description = "HTTPS"
    },
    {
      port        = 22
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/8"]
      description = "SSH interno"
    }
  ]
}

resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group para servidores web"
  vpc_id      = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.ingress_rules
    
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
      description = ingress.value.description
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Ejemplo GCP: Firewall rules dinámicas

```hcl
variable "firewall_rules" {
  type = map(object({
    protocol = string
    ports    = list(string)
  }))
  default = {
    http = {
      protocol = "tcp"
      ports    = ["80"]
    }
    https = {
      protocol = "tcp"
      ports    = ["443"]
    }
    ssh = {
      protocol = "tcp"
      ports    = ["22"]
    }
  }
}

resource "google_compute_firewall" "rules" {
  name    = "allow-web-traffic"
  network = google_compute_network.vpc.name

  dynamic "allow" {
    for_each = var.firewall_rules
    
    content {
      protocol = allow.value.protocol
      ports    = allow.value.ports
    }
  }

  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["web-server"]
}
```

### Ejemplo: Discos adicionales en instancia

```hcl
variable "additional_disks" {
  type = list(object({
    name = string
    size = number
    type = string
  }))
  default = [
    { name = "data", size = 100, type = "pd-ssd" },
    { name = "logs", size = 50, type = "pd-standard" }
  ]
}

resource "google_compute_instance" "server" {
  name         = "web-server"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  dynamic "attached_disk" {
    for_each = var.additional_disks
    
    content {
      source      = google_compute_disk.additional[attached_disk.key].self_link
      device_name = attached_disk.value.name
    }
  }

  network_interface {
    network = "default"
  }
}

resource "google_compute_disk" "additional" {
  count = length(var.additional_disks)
  
  name = "disk-${var.additional_disks[count.index].name}"
  size = var.additional_disks[count.index].size
  type = var.additional_disks[count.index].type
  zone = "europe-west1-b"
}
```

### iterator personalizado

```hcl
dynamic "ingress" {
  for_each = var.ingress_rules
  iterator = rule  # Nombre personalizado en lugar de "ingress"
  
  content {
    from_port   = rule.value.port
    to_port     = rule.value.port
    protocol    = rule.value.protocol
    cidr_blocks = rule.value.cidr_blocks
  }
}
```

---

## Comparación count vs for_each

| Aspecto | count | for_each |
|---------|-------|----------|
| **Input** | Número | Map o Set |
| **Índice** | `count.index` (número) | `each.key` (string) |
| **Referencia** | `resource[0]`, `resource[1]` | `resource["key"]` |
| **Eliminación** | Reordena índices | Mantiene claves |
| **Uso** | Cantidad fija | Recursos únicos |

### Problema con count

```hcl
# ❌ Problema: Si eliminas "bob", "charlie" se reindexará
variable "users" {
  default = ["alice", "bob", "charlie"]
}

resource "aws_iam_user" "users" {
  count = length(var.users)
  name  = var.users[count.index]
}

# users[0] = alice
# users[1] = bob     ← Si lo eliminas
# users[2] = charlie ← Se convierte en users[1] (¡se recrea!)
```

### Solución con for_each

```hcl
# ✅ Solución: Las claves son estables
variable "users" {
  default = ["alice", "bob", "charlie"]
}

resource "aws_iam_user" "users" {
  for_each = toset(var.users)
  name     = each.value
}

# users["alice"]
# users["bob"]     ← Si lo eliminas, solo se elimina este
# users["charlie"] ← Sin cambios
```

### Cuándo usar cada uno

**Usa count cuando:**
- Necesitas un número específico de recursos idénticos
- Los recursos son intercambiables
- Quieres crear/destruir condicionalmente (`count = var.enabled ? 1 : 0`)

**Usa for_each cuando:**
- Los recursos tienen identidad única
- Quieres poder eliminar recursos específicos sin afectar otros
- Trabajas con mapas de configuración

---

## Patrones comunes

### Patrón 1: Crear recurso opcional

```hcl
variable "create_dns_record" {
  type    = bool
  default = true
}

resource "aws_route53_record" "main" {
  count = var.create_dns_record ? 1 : 0
  
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "app.example.com"
  type    = "A"
  
  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}
```

### Patrón 2: Configuración por entorno

```hcl
variable "environment" {
  default = "dev"
}

locals {
  env_config = {
    dev = {
      instance_type = "t3.micro"
      min_size      = 1
      max_size      = 2
    }
    staging = {
      instance_type = "t3.small"
      min_size      = 2
      max_size      = 4
    }
    prod = {
      instance_type = "m5.large"
      min_size      = 3
      max_size      = 10
    }
  }
  
  config = local.env_config[var.environment]
}

resource "aws_autoscaling_group" "app" {
  min_size         = local.config.min_size
  max_size         = local.config.max_size
  desired_capacity = local.config.min_size
  
  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }
}
```

### Patrón 3: Módulo con múltiples instancias

```hcl
variable "applications" {
  type = map(object({
    replicas  = number
    cpu       = string
    memory    = string
    port      = number
  }))
  default = {
    frontend = {
      replicas = 2
      cpu      = "256"
      memory   = "512"
      port     = 80
    }
    backend = {
      replicas = 3
      cpu      = "512"
      memory   = "1024"
      port     = 8080
    }
  }
}

module "ecs_services" {
  for_each = var.applications
  source   = "./modules/ecs-service"
  
  name     = each.key
  replicas = each.value.replicas
  cpu      = each.value.cpu
  memory   = each.value.memory
  port     = each.value.port
}
```

---

## Ejemplos prácticos

### Ejemplo 1: Multi-AZ Infrastructure

```hcl
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 3)
  
  public_subnets = {
    for idx, az in local.azs :
    az => cidrsubnet(var.vpc_cidr, 8, idx)
  }
  
  private_subnets = {
    for idx, az in local.azs :
    az => cidrsubnet(var.vpc_cidr, 8, idx + 100)
  }
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  
  tags = { Name = "main-vpc" }
}

resource "aws_subnet" "public" {
  for_each = local.public_subnets
  
  vpc_id                  = aws_vpc.main.id
  cidr_block              = each.value
  availability_zone       = each.key
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-${each.key}"
    Type = "public"
  }
}

resource "aws_subnet" "private" {
  for_each = local.private_subnets
  
  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value
  availability_zone = each.key
  
  tags = {
    Name = "private-${each.key}"
    Type = "private"
  }
}

output "public_subnets" {
  value = { for k, v in aws_subnet.public : k => v.id }
}
```

### Ejemplo 2: IAM Users con políticas

```hcl
variable "users" {
  type = map(object({
    groups   = list(string)
    policies = list(string)
  }))
  default = {
    alice = {
      groups   = ["admins"]
      policies = ["arn:aws:iam::aws:policy/AdministratorAccess"]
    }
    bob = {
      groups   = ["developers"]
      policies = ["arn:aws:iam::aws:policy/PowerUserAccess"]
    }
    charlie = {
      groups   = ["developers", "readonly"]
      policies = ["arn:aws:iam::aws:policy/ReadOnlyAccess"]
    }
  }
}

# Crear usuarios
resource "aws_iam_user" "users" {
  for_each = var.users
  name     = each.key
}

# Crear membresías de grupos (flatten necesario)
locals {
  user_group_memberships = flatten([
    for user, config in var.users : [
      for group in config.groups : {
        user  = user
        group = group
      }
    ]
  ])
}

resource "aws_iam_user_group_membership" "memberships" {
  for_each = {
    for membership in local.user_group_memberships :
    "${membership.user}-${membership.group}" => membership
  }
  
  user   = aws_iam_user.users[each.value.user].name
  groups = [each.value.group]
}
```

---

## Ejercicios

### Ejercicio 1: Recursos condicionales

Crea una configuración que:
1. Cree un bucket S3 solo si `var.create_bucket = true`
2. Cree un registro DNS solo si el bucket existe
3. Muestre un output con la URL del bucket o "N/A"

<details>
<summary>Ver solución</summary>

```hcl
variable "create_bucket" {
  type    = bool
  default = true
}

variable "bucket_name" {
  default = "mi-bucket-ejercicio-12345"
}

resource "aws_s3_bucket" "main" {
  count  = var.create_bucket ? 1 : 0
  bucket = var.bucket_name
}

resource "aws_route53_record" "bucket" {
  count = var.create_bucket ? 1 : 0
  
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "bucket.example.com"
  type    = "CNAME"
  ttl     = 300
  records = ["${var.bucket_name}.s3.amazonaws.com"]
}

output "bucket_url" {
  value = var.create_bucket ? "https://${aws_s3_bucket.main[0].bucket_domain_name}" : "N/A"
}
```

</details>

### Ejercicio 2: for_each con mapa

Crea instancias EC2 basadas en el siguiente mapa, donde cada instancia tiene su propio tipo y tags.

```hcl
variable "servers" {
  default = {
    web    = { type = "t3.micro", role = "frontend" }
    api    = { type = "t3.small", role = "backend" }
    worker = { type = "t3.medium", role = "processing" }
  }
}
```

<details>
<summary>Ver solución</summary>

```hcl
variable "servers" {
  default = {
    web    = { type = "t3.micro", role = "frontend" }
    api    = { type = "t3.small", role = "backend" }
    worker = { type = "t3.medium", role = "processing" }
  }
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "servers" {
  for_each = var.servers
  
  ami           = data.aws_ami.amazon_linux.id
  instance_type = each.value.type
  
  tags = {
    Name = each.key
    Role = each.value.role
  }
}

output "server_ips" {
  value = { for k, v in aws_instance.servers : k => v.private_ip }
}
```

</details>

### Ejercicio 3: Dynamic blocks

Crea un Security Group con reglas de ingreso dinámicas basadas en una lista de puertos.

<details>
<summary>Ver solución</summary>

```hcl
variable "allowed_ports" {
  default = [
    { port = 22, description = "SSH" },
    { port = 80, description = "HTTP" },
    { port = 443, description = "HTTPS" },
    { port = 8080, description = "App" }
  ]
}

resource "aws_security_group" "dynamic" {
  name        = "dynamic-sg"
  description = "SG con reglas dinámicas"
  vpc_id      = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.allowed_ports
    
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
      description = ingress.value.description
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "dynamic-sg"
  }
}
```

</details>

---

## 📚 Recursos adicionales

- [Conditional Expressions](https://www.terraform.io/language/expressions/conditionals)
- [count Meta-Argument](https://www.terraform.io/language/meta-arguments/count)
- [for_each Meta-Argument](https://www.terraform.io/language/meta-arguments/for_each)
- [for Expressions](https://www.terraform.io/language/expressions/for)
- [Dynamic Blocks](https://www.terraform.io/language/expressions/dynamic-blocks)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Expresiones y Funciones](../07-expresiones-funciones/README.md) | [Backends Remotos →](../09-backends-remotos/README.md) |
