# 📘 Lesson 08: Conditionals and Loops

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Introduction](#introduction)
- [Conditional expressions](#conditional-expressions)
- [count](#count)
- [for_each](#for_each)
- [for expressions](#for-expressions)
- [dynamic blocks](#dynamic-blocks)
- [count vs for_each comparison](#count-vs-for_each-comparison)
- [Common patterns](#common-patterns)
- [Practical examples](#practical-examples)
- [Exercises](#exercises)

---

## Introduction

Terraform doesn't have traditional control structures like `if/else` or `while/for` loops from imperative programming. Instead, it uses:

- **Conditional expressions**: To choose between values
- **count**: To create multiple instances of a resource
- **for_each**: To create resources based on a map or set
- **for expressions**: To transform collections
- **dynamic blocks**: To dynamically create nested blocks

---

## Conditional expressions

### Ternary operator

```hcl
# Syntax: CONDITION ? TRUE_VALUE : FALSE_VALUE

# Basic example
locals {
  instance_type = var.environment == "prod" ? "m5.large" : "t3.micro"
}

# Multiple nested conditions
locals {
  instance_type = (
    var.environment == "prod" ? "m5.large" :
    var.environment == "staging" ? "t3.medium" :
    "t3.micro"
  )
}
```

### Conditional with count

```hcl
# Create resource only if condition is true
resource "aws_eip" "nat" {
  count = var.enable_nat_gateway ? 1 : 0
  
  domain = "vpc"
  
  tags = {
    Name = "nat-eip"
  }
}

# Reference conditional resource
resource "aws_nat_gateway" "main" {
  count = var.enable_nat_gateway ? 1 : 0
  
  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public[0].id
}
```

### Conditional with null values

```hcl
variable "custom_ami" {
  description = "Custom AMI (null to use default)"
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
  # Use custom_ami if exists, otherwise use data source
  ami           = var.custom_ami != null ? var.custom_ami : data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

---

## count

### Basic usage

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

# Access specific instances
output "first_instance_id" {
  value = aws_instance.server[0].id
}

output "all_instance_ids" {
  value = aws_instance.server[*].id
}
```

### Conditional count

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

# Conditional reference
output "database_endpoint" {
  value = var.create_database ? aws_db_instance.main[0].endpoint : null
}
```

### count with length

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

### With set

```hcl
variable "bucket_names" {
  type    = set(string)
  default = ["data", "logs", "backup"]
}

resource "aws_s3_bucket" "buckets" {
  for_each = var.bucket_names
  
  bucket = "my-company-${each.value}-${var.environment}"
  
  tags = {
    Name = each.value
  }
}

# Access a specific bucket
output "logs_bucket_arn" {
  value = aws_s3_bucket.buckets["logs"].arn
}

# All ARNs
output "all_bucket_arns" {
  value = { for k, v in aws_s3_bucket.buckets : k => v.arn }
}
```

### With map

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

### Conditional for_each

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
      enabled       = false  # Disabled
      instance_type = "m5.large"
      replicas      = 3
    }
  }
}

# Only create resources for enabled environments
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

### toset to convert list to set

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

## for expressions

### Transform lists

```hcl
variable "names" {
  default = ["alice", "bob", "charlie"]
}

locals {
  # List to list (transform)
  upper_names = [for name in var.names : upper(name)]
  # ["ALICE", "BOB", "CHARLIE"]
  
  # List to list (with index)
  indexed_names = [for i, name in var.names : "${i}: ${name}"]
  # ["0: alice", "1: bob", "2: charlie"]
  
  # List to list (filter)
  long_names = [for name in var.names : name if length(name) > 3]
  # ["alice", "charlie"]
}
```

### Transform maps

```hcl
variable "users" {
  default = {
    alice   = { role = "admin", active = true }
    bob     = { role = "user", active = true }
    charlie = { role = "user", active = false }
  }
}

locals {
  # Map to list
  user_roles = [for name, user in var.users : "${name} is ${user.role}"]
  # ["alice is admin", "bob is user", "charlie is user"]
  
  # Map to map (transform values)
  user_status = { for name, user in var.users : name => user.active ? "active" : "inactive" }
  # {alice = "active", bob = "active", charlie = "inactive"}
  
  # Map to map (filter)
  active_users = { for name, user in var.users : name => user if user.active }
  # {alice = {...}, bob = {...}}
  
  # Map to map (change keys)
  users_by_role = { for name, user in var.users : user.role => name... }
  # {admin = ["alice"], user = ["bob", "charlie"]}
}
```

### Grouping with ...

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
  # Group by type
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

**Dynamic blocks** allow you to dynamically generate repetitive configuration blocks.

### Basic syntax

```hcl
dynamic "BLOCK_NAME" {
  for_each = COLLECTION
  
  content {
    # Block configuration
    # Access values with: BLOCK_NAME.value or BLOCK_NAME.key
  }
}
```

### Example: Security Group with dynamic rules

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
      description = "Internal SSH"
    }
  ]
}

resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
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

### Example GCP: Dynamic firewall rules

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

### Example: Additional disks on instance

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

### Custom iterator

```hcl
dynamic "ingress" {
  for_each = var.ingress_rules
  iterator = rule  # Custom name instead of "ingress"
  
  content {
    from_port   = rule.value.port
    to_port     = rule.value.port
    protocol    = rule.value.protocol
    cidr_blocks = rule.value.cidr_blocks
  }
}
```

---

## count vs for_each comparison

| Aspect | count | for_each |
|--------|-------|----------|
| **Input** | Number | Map or Set |
| **Index** | `count.index` (number) | `each.key` (string) |
| **Reference** | `resource[0]`, `resource[1]` | `resource["key"]` |
| **Deletion** | Reorders indices | Keeps keys |
| **Use case** | Fixed quantity | Unique resources |

### Problem with count

```hcl
# ❌ Problem: If you delete "bob", "charlie" gets reindexed
variable "users" {
  default = ["alice", "bob", "charlie"]
}

resource "aws_iam_user" "users" {
  count = length(var.users)
  name  = var.users[count.index]
}

# users[0] = alice
# users[1] = bob     ← If you delete this
# users[2] = charlie ← Becomes users[1] (gets recreated!)
```

### Solution with for_each

```hcl
# ✅ Solution: Keys are stable
variable "users" {
  default = ["alice", "bob", "charlie"]
}

resource "aws_iam_user" "users" {
  for_each = toset(var.users)
  name     = each.value
}

# users["alice"]
# users["bob"]     ← If you delete this, only this is deleted
# users["charlie"] ← No changes
```

### When to use each

**Use count when:**
- You need a specific number of identical resources
- Resources are interchangeable
- You want to conditionally create/destroy (`count = var.enabled ? 1 : 0`)

**Use for_each when:**
- Resources have unique identity
- You want to delete specific resources without affecting others
- You're working with configuration maps

---

## Common patterns

### Pattern 1: Optional resource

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

### Pattern 2: Per-environment configuration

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

### Pattern 3: Module with multiple instances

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

## Practical examples

### Example 1: Multi-AZ Infrastructure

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

### Example 2: IAM Users with policies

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

# Create users
resource "aws_iam_user" "users" {
  for_each = var.users
  name     = each.key
}

# Create group memberships (flatten needed)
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

## Exercises

### Exercise 1: Conditional resources

Create a configuration that:
1. Creates an S3 bucket only if `var.create_bucket = true`
2. Creates a DNS record only if the bucket exists
3. Shows an output with the bucket URL or "N/A"

<details>
<summary>View solution</summary>

```hcl
variable "create_bucket" {
  type    = bool
  default = true
}

variable "bucket_name" {
  default = "my-exercise-bucket-12345"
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

### Exercise 2: for_each with map

Create EC2 instances based on the following map, where each instance has its own type and tags.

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
<summary>View solution</summary>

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

### Exercise 3: Dynamic blocks

Create a Security Group with dynamic ingress rules based on a list of ports.

<details>
<summary>View solution</summary>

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
  description = "SG with dynamic rules"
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

## 📚 Additional resources

- [Conditional Expressions](https://www.terraform.io/language/expressions/conditionals)
- [count Meta-Argument](https://www.terraform.io/language/meta-arguments/count)
- [for_each Meta-Argument](https://www.terraform.io/language/meta-arguments/for_each)
- [for Expressions](https://www.terraform.io/language/expressions/for)
- [Dynamic Blocks](https://www.terraform.io/language/expressions/dynamic-blocks)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Expressions and Functions](../07-expresiones-funciones/README_EN.md) | [Remote Backends →](../09-backends-remotos/README_EN.md) |
