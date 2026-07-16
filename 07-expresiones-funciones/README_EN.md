# 📘 Lesson 07: Expressions and Functions

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [Introduction to expressions](#introduction-to-expressions)
- [String interpolation](#string-interpolation)
- [Operators](#operators)
- [String functions](#string-functions)
- [Numeric functions](#numeric-functions)
- [Collection functions](#collection-functions)
- [Date and time functions](#date-and-time-functions)
- [Filesystem functions](#filesystem-functions)
- [Encoding functions](#encoding-functions)
- [Network functions](#network-functions)
- [Locals](#locals)
- [Practical examples](#practical-examples)
- [Exercises](#exercises)

---

## Introduction to expressions

**Expressions** in Terraform allow you to compute values dynamically. They can be used in:

- Argument values
- Variable default values
- Outputs
- Locals
- Resource conditions

### Types of expressions

```hcl
# Literals
name = "my-resource"
count = 5
enabled = true

# References
name = var.project_name
id = aws_vpc.main.id

# Interpolation
name = "app-${var.environment}"

# Functions
name = upper(var.name)

# Operators
count = var.enabled ? 1 : 0
```

---

## String interpolation

### Basic syntax

```hcl
# Simple interpolation
name = "server-${var.environment}"

# Multiple interpolations
name = "${var.project}-${var.environment}-${var.region}"

# With expressions
name = "server-${var.environment == "prod" ? "production" : "development"}"
```

### Template directives

```hcl
# %{ if CONDITION }...%{ endif }
output "message" {
  value = "The server is %{ if var.enabled }active%{ else }inactive%{ endif }"
}

# %{ for ITEM in COLLECTION }...%{ endfor }
output "servers" {
  value = <<-EOT
    Servers:
    %{ for name in var.server_names ~}
    - ${name}
    %{ endfor ~}
  EOT
}
```

### Heredoc

```hcl
# Standard heredoc
description = <<EOF
This is a multi-line
description for
the resource.
EOF

# Indented heredoc
description = <<-EOF
    This is a multi-line
    description for
    the resource.
  EOF
```

---

## Operators

### Arithmetic operators

```hcl
locals {
  addition       = 5 + 3      # 8
  subtraction    = 10 - 4     # 6
  multiplication = 3 * 4      # 12
  division       = 20 / 4     # 5
  modulo         = 10 % 3     # 1
  negation       = -5         # -5
}
```

### Comparison operators

```hcl
locals {
  equal              = var.env == "prod"    # true/false
  not_equal          = var.env != "dev"     # true/false
  less_than          = var.count < 10       # true/false
  less_or_equal      = var.count <= 10      # true/false
  greater_than       = var.count > 5        # true/false
  greater_or_equal   = var.count >= 5       # true/false
}
```

### Logical operators

```hcl
locals {
  # AND - both must be true
  is_active_production = var.env == "prod" && var.enabled

  # OR - at least one must be true
  needs_backup = var.env == "prod" || var.env == "staging"

  # NOT - negation
  is_not_development = !var.is_dev
}
```

### Ternary (conditional) operator

```hcl
# Syntax: CONDITION ? TRUE_VALUE : FALSE_VALUE

locals {
  instance_type = var.environment == "prod" ? "m5.large" : "t3.micro"
  
  storage_class = var.is_archive ? "NEARLINE" : "STANDARD"
  
  replicas = var.high_availability ? 3 : 1
}

resource "google_compute_instance" "server" {
  machine_type = var.environment == "prod" ? "n2-standard-4" : "e2-medium"
}
```

---

## String functions

### Basic manipulation

```hcl
locals {
  # upper - convert to uppercase
  upper_name = upper("my-server")  # "MY-SERVER"

  # lower - convert to lowercase
  lower_name = lower("MY-SERVER")  # "my-server"

  # title - capitalize words
  title_name = title("my web server")  # "My Web Server"

  # trim - remove whitespace
  trimmed = trim("  hello  ", " ")  # "hello"
  
  # trimprefix - remove prefix
  no_prefix = trimprefix("env-production", "env-")  # "production"
  
  # trimsuffix - remove suffix
  no_suffix = trimsuffix("server.example.com", ".example.com")  # "server"
}
```

### Search and replace

```hcl
locals {
  # replace - replace text
  replaced = replace("hello-world", "-", "_")  # "hello_world"
  
  # regex - extract with regular expression
  domain = regex("https://([^/]+)/.*", "https://example.com/path")[0]  # "example.com"
  
  # regexall - find all matches
  numbers = regexall("[0-9]+", "abc123def456")  # ["123", "456"]
  
  # can - check if expression is valid
  is_valid_email = can(regex("@", var.email))
}
```

### Formatting

```hcl
locals {
  # format - format string (printf style)
  formatted = format("Server: %s, Port: %d", "web", 8080)
  # "Server: web, Port: 8080"
  
  # formatlist - format list
  server_names = formatlist("server-%s", ["a", "b", "c"])
  # ["server-a", "server-b", "server-c"]
  
  # join - join list with separator
  joined = join(", ", ["a", "b", "c"])  # "a, b, c"
  
  # split - split string
  parts = split(",", "a,b,c")  # ["a", "b", "c"]
}
```

### Other string functions

```hcl
locals {
  # length - string length
  len = length("hello")  # 5
  
  # substr - substring
  sub = substr("hello world", 0, 5)  # "hello"
  
  # chomp - remove trailing newline
  clean = chomp("hello\n")  # "hello"
  
  # indent - add indentation
  indented = indent(2, "line1\nline2")
  
  # strrev - reverse string
  reversed = strrev("hello")  # "olleh"
}
```

---

## Numeric functions

```hcl
locals {
  # abs - absolute value
  absolute = abs(-5)  # 5

  # ceil - round up
  ceiling = ceil(4.3)  # 5

  # floor - round down
  floored = floor(4.9)  # 4

  # max - maximum value
  maximum = max(5, 10, 3)  # 10

  # min - minimum value
  minimum = min(5, 10, 3)  # 3

  # log - logarithm
  logarithm = log(100, 10)  # 2

  # pow - power
  power = pow(2, 8)  # 256

  # signum - sign of number
  sign = signum(-5)  # -1

  # parseint - convert string to integer
  parsed = parseint("100", 10)  # 100
}
```

---

## Collection functions

### List functions

```hcl
locals {
  my_list = ["a", "b", "c", "d", "e"]

  # length - length
  len = length(local.my_list)  # 5

  # element - get element by index (with wrap)
  elem = element(local.my_list, 1)  # "b"

  # index - get index of element
  idx = index(local.my_list, "c")  # 2

  # contains - check if contains element
  has_a = contains(local.my_list, "a")  # true

  # concat - concatenate lists
  combined = concat(["x"], local.my_list, ["z"])

  # distinct - unique elements
  unique = distinct(["a", "b", "a", "c"])  # ["a", "b", "c"]

  # flatten - flatten nested lists
  flat = flatten([["a", "b"], ["c", ["d", "e"]]])
  # ["a", "b", "c", "d", "e"]

  # reverse - reverse list
  rev = reverse(local.my_list)  # ["e", "d", "c", "b", "a"]

  # slice - get sublist
  sub = slice(local.my_list, 1, 3)  # ["b", "c"]

  # sort - sort list
  sorted = sort(["c", "a", "b"])  # ["a", "b", "c"]

  # compact - remove empty strings
  compacted = compact(["a", "", "b", ""])  # ["a", "b"]

  # coalesce - first non-empty value
  first_valid = coalesce("", "", "value")  # "value"

  # coalescelist - first non-empty list
  first_list = coalescelist([], [], ["a", "b"])  # ["a", "b"]
}
```

### Map functions

```hcl
locals {
  my_map = {
    name   = "server"
    env    = "prod"
    region = "europe"
  }

  # keys - get keys
  map_keys = keys(local.my_map)  # ["env", "name", "region"]

  # values - get values
  map_values = values(local.my_map)  # ["prod", "server", "europe"]

  # lookup - find value with default
  found = lookup(local.my_map, "name", "default")  # "server"
  not_found = lookup(local.my_map, "missing", "default")  # "default"

  # merge - combine maps
  merged = merge(
    local.my_map,
    { extra = "value" }
  )

  # zipmap - create map from two lists
  zipped = zipmap(
    ["a", "b", "c"],
    [1, 2, 3]
  )  # {a = 1, b = 2, c = 3}
}
```

### Set functions

```hcl
locals {
  set_a = toset(["a", "b", "c"])
  set_b = toset(["b", "c", "d"])

  # setintersection - intersection
  common = setintersection(local.set_a, local.set_b)
  # toset(["b", "c"])

  # setunion - union
  all = setunion(local.set_a, local.set_b)
  # toset(["a", "b", "c", "d"])

  # setsubtract - difference
  only_a = setsubtract(local.set_a, local.set_b)
  # toset(["a"])

  # setproduct - cartesian product
  product = setproduct(["a", "b"], [1, 2])
  # [["a", 1], ["a", 2], ["b", 1], ["b", 2]]
}
```

### Transformations with for

```hcl
locals {
  servers = {
    web = { type = "t3.micro", count = 2 }
    api = { type = "t3.small", count = 3 }
    db  = { type = "m5.large", count = 1 }
  }

  # Transform list
  server_names = [for s in ["web", "api", "db"] : upper(s)]
  # ["WEB", "API", "DB"]

  # Transform map to list
  server_types = [for name, config in local.servers : "${name}: ${config.type}"]
  # ["web: t3.micro", "api: t3.small", "db: m5.large"]

  # Transform map to map
  server_counts = { for name, config in local.servers : name => config.count }
  # {web = 2, api = 3, db = 1}

  # Filter with if
  large_servers = { 
    for name, config in local.servers : name => config 
    if config.count > 1 
  }
  # {web = {...}, api = {...}}
}
```

---

## Date and time functions

```hcl
locals {
  # timestamp - current timestamp
  now = timestamp()  # "2024-01-15T10:30:00Z"

  # formatdate - format date
  formatted_date = formatdate("DD-MM-YYYY", timestamp())
  # "15-01-2024"

  formatted_datetime = formatdate("YYYY-MM-DD hh:mm:ss", timestamp())
  # "2024-01-15 10:30:00"

  # timeadd - add time
  future = timeadd(timestamp(), "24h")   # +24 hours
  past = timeadd(timestamp(), "-720h")   # -30 days

  # timecmp - compare times
  # Returns -1, 0, or 1
  comparison = timecmp("2024-01-01T00:00:00Z", "2024-06-01T00:00:00Z")
  # -1 (first is earlier)
}

# Practical use: unique names
resource "google_storage_bucket" "backup" {
  name = "backup-${formatdate("YYYYMMDD-hhmmss", timestamp())}"
}
```

---

## Filesystem functions

```hcl
locals {
  # file - read file content
  config_content = file("${path.module}/config.json")

  # fileexists - check if exists
  has_config = fileexists("${path.module}/config.json")

  # templatefile - process template
  user_data = templatefile("${path.module}/templates/init.sh", {
    hostname    = var.hostname
    environment = var.environment
  })

  # filebase64 - read file in base64
  encoded_file = filebase64("${path.module}/files/script.sh")

  # fileset - get list of files
  all_tf_files = fileset(path.module, "*.tf")
  all_configs = fileset(path.module, "configs/**/*.json")

  # basename - file base name
  name = basename("/path/to/file.txt")  # "file.txt"

  # dirname - file directory
  dir = dirname("/path/to/file.txt")  # "/path/to"

  # abspath - absolute path
  abs = abspath("relative/path")

  # pathexpand - expand ~
  home_path = pathexpand("~/terraform")
}

# Practical example: load startup script
resource "google_compute_instance" "server" {
  # ...
  metadata_startup_script = templatefile("${path.module}/scripts/startup.sh", {
    db_host = var.db_host
    db_port = var.db_port
  })
}
```

### Using templatefile

**templates/startup.sh**
```bash
#!/bin/bash
echo "Configuring server..."
echo "DB_HOST=${db_host}" >> /etc/environment
echo "DB_PORT=${db_port}" >> /etc/environment
echo "ENVIRONMENT=${environment}" >> /etc/environment
```

**main.tf**
```hcl
resource "aws_instance" "server" {
  # ...
  user_data = templatefile("${path.module}/templates/startup.sh", {
    db_host     = var.db_host
    db_port     = var.db_port
    environment = var.environment
  })
}
```

---

## Encoding functions

```hcl
locals {
  # JSON
  json_encode = jsonencode({
    name = "server"
    port = 8080
  })
  # '{"name":"server","port":8080}'

  json_decode = jsondecode("{\"name\":\"test\"}")
  # { name = "test" }

  # YAML
  yaml_encode = yamlencode({
    name = "server"
    port = 8080
  })

  yaml_decode = yamldecode("name: test\nport: 8080")

  # Base64
  b64_encode = base64encode("Hello World")
  # "SGVsbG8gV29ybGQ="

  b64_decode = base64decode("SGVsbG8gV29ybGQ=")
  # "Hello World"

  # URL encoding
  url_encoded = urlencode("hello world")
  # "hello%20world"

  # Gzip + Base64 (for user_data)
  gzip_b64 = base64gzip("#!/bin/bash\necho hello")
}
```

---

## Network functions

```hcl
locals {
  # cidrhost - get host IP in CIDR
  first_host = cidrhost("10.0.0.0/24", 1)   # "10.0.0.1"
  tenth_host = cidrhost("10.0.0.0/24", 10)  # "10.0.0.10"

  # cidrnetmask - get network mask
  netmask = cidrnetmask("10.0.0.0/24")  # "255.255.255.0"

  # cidrsubnet - create subnets
  # cidrsubnet(prefix, newbits, netnum)
  subnet_0 = cidrsubnet("10.0.0.0/16", 8, 0)   # "10.0.0.0/24"
  subnet_1 = cidrsubnet("10.0.0.0/16", 8, 1)   # "10.0.1.0/24"
  subnet_10 = cidrsubnet("10.0.0.0/16", 8, 10) # "10.0.10.0/24"

  # cidrsubnets - create multiple subnets
  subnets = cidrsubnets("10.0.0.0/16", 8, 8, 8, 4)
  # ["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24", "10.0.0.0/20"]
}

# Practical example: create subnets automatically
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

variable "subnet_count" {
  default = 3
}

resource "aws_subnet" "private" {
  count      = var.subnet_count
  vpc_id     = aws_vpc.main.id
  cidr_block = cidrsubnet(var.vpc_cidr, 8, count.index)

  tags = {
    Name = "private-${count.index}"
  }
}
```

---

## Locals

**Locals** are computed intermediate values that simplify your code:

```hcl
locals {
  # Computed values
  environment = var.env == "production" ? "prod" : var.env
  
  # Common tags
  common_tags = {
    Environment = local.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
    Owner       = var.owner
  }

  # Formatted names
  resource_prefix = "${var.project_name}-${local.environment}"

  # Derived configurations
  instance_type = lookup({
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "m5.large"
  }, local.environment, "t3.micro")

  # Complex calculations
  total_instances = sum([
    for config in var.server_configs : config.count
  ])
}

# Usage in resources
resource "aws_instance" "server" {
  instance_type = local.instance_type
  tags          = merge(local.common_tags, {
    Name = "${local.resource_prefix}-server"
  })
}
```

---

## Practical examples

### Example 1: Dynamic instance configuration

```hcl
variable "environments" {
  default = {
    dev = {
      instance_type = "t3.micro"
      count         = 1
      disk_size     = 20
    }
    staging = {
      instance_type = "t3.small"
      count         = 2
      disk_size     = 50
    }
    prod = {
      instance_type = "m5.large"
      count         = 3
      disk_size     = 100
    }
  }
}

variable "environment" {
  default = "dev"
}

locals {
  env_config = var.environments[var.environment]
  
  instance_names = [
    for i in range(local.env_config.count) :
    format("%s-server-%02d", var.environment, i + 1)
  ]
}

resource "aws_instance" "servers" {
  count         = local.env_config.count
  instance_type = local.env_config.instance_type

  tags = {
    Name = local.instance_names[count.index]
  }
}

output "instance_names" {
  value = local.instance_names
}
```

### Example 2: Subnet generation

```hcl
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

variable "availability_zones" {
  default = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
}

locals {
  # Generate CIDRs for public and private subnets
  public_subnets = {
    for idx, az in var.availability_zones :
    az => cidrsubnet(var.vpc_cidr, 8, idx)
  }

  private_subnets = {
    for idx, az in var.availability_zones :
    az => cidrsubnet(var.vpc_cidr, 8, idx + 100)
  }
}

resource "aws_subnet" "public" {
  for_each          = local.public_subnets
  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.value

  tags = {
    Name = "public-${each.key}"
    Type = "public"
  }
}

resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.value

  tags = {
    Name = "private-${each.key}"
    Type = "private"
  }
}
```

### Example 3: Consistent tagging

```hcl
variable "project" {
  default = "my-application"
}

variable "environment" {
  default = "dev"
}

variable "owner" {
  default = "platform-team"
}

locals {
  # Base tags applied to all resources
  base_tags = {
    Project     = var.project
    Environment = var.environment
    Owner       = var.owner
    ManagedBy   = "terraform"
    CreatedAt   = formatdate("YYYY-MM-DD", timestamp())
  }

  # Reusable name prefix
  name_prefix = "${var.project}-${var.environment}"
}

# Reusable function for tags
resource "aws_s3_bucket" "data" {
  bucket = "${local.name_prefix}-data"

  tags = merge(local.base_tags, {
    Name    = "${local.name_prefix}-data"
    Purpose = "data-storage"
  })
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs"

  tags = merge(local.base_tags, {
    Name    = "${local.name_prefix}-logs"
    Purpose = "logging"
  })
}
```

---

## Exercises

### Exercise 1: String manipulation

Create locals that:
1. Convert a name to lowercase and replace spaces with hyphens
2. Generate a unique bucket name with timestamp
3. Extract the domain from a URL

<details>
<summary>View solution</summary>

```hcl
locals {
  # 1. Normalized name
  raw_name = "My Web Server"
  normalized_name = lower(replace(local.raw_name, " ", "-"))
  # "my-web-server"

  # 2. Unique bucket name
  bucket_name = "backup-${formatdate("YYYYMMDD-hhmmss", timestamp())}"
  # "backup-20240115-103000"

  # 3. Extract domain
  url = "https://api.example.com/v1/users"
  domain = regex("https://([^/]+)/.*", local.url)[0]
  # "api.example.com"
}

output "results" {
  value = {
    normalized_name = local.normalized_name
    bucket_name     = local.bucket_name
    domain          = local.domain
  }
}
```

</details>

### Exercise 2: Collection transformation

Given the following server map, generate:
1. List of server names
2. Map with only production servers
3. Total instance count

```hcl
variable "servers" {
  default = {
    web = { env = "prod", count = 3 }
    api = { env = "prod", count = 2 }
    dev = { env = "dev", count = 1 }
  }
}
```

<details>
<summary>View solution</summary>

```hcl
locals {
  # 1. List of names
  server_names = keys(var.servers)
  # ["api", "dev", "web"]

  # 2. Production only
  prod_servers = {
    for name, config in var.servers :
    name => config if config.env == "prod"
  }
  # {web = {...}, api = {...}}

  # 3. Total instances
  total_instances = sum([for s in var.servers : s.count])
  # 6
}

output "results" {
  value = {
    names    = local.server_names
    prod     = local.prod_servers
    total    = local.total_instances
  }
}
```

</details>

### Exercise 3: Subnet generation

Create a configuration that generates 4 subnets from a base CIDR, showing the range of each one.

<details>
<summary>View solution</summary>

```hcl
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

locals {
  subnet_configs = [
    for i in range(4) : {
      name = "subnet-${i}"
      cidr = cidrsubnet(var.vpc_cidr, 8, i)
      first_ip = cidrhost(cidrsubnet(var.vpc_cidr, 8, i), 1)
      last_ip = cidrhost(cidrsubnet(var.vpc_cidr, 8, i), 254)
    }
  ]
}

output "subnets" {
  value = {
    for subnet in local.subnet_configs :
    subnet.name => {
      cidr     = subnet.cidr
      range    = "${subnet.first_ip} - ${subnet.last_ip}"
    }
  }
}
# subnet-0 = { cidr = "10.0.0.0/24", range = "10.0.0.1 - 10.0.0.254" }
# subnet-1 = { cidr = "10.0.1.0/24", range = "10.0.1.1 - 10.0.1.254" }
# ...
```

</details>

---

## 📚 Additional resources

- [Expressions - Official Documentation](https://www.terraform.io/language/expressions)
- [Built-in Functions](https://www.terraform.io/language/functions)
- [String Functions](https://www.terraform.io/language/functions/join)
- [Collection Functions](https://www.terraform.io/language/functions/flatten)
- [Network Functions](https://www.terraform.io/language/functions/cidrsubnet)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Data Sources](../06-data-sources/README_EN.md) | [Conditionals and Loops →](../08-condicionales-bucles/README_EN.md) |
