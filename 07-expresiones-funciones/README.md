# 📘 Lección 07: Expresiones y Funciones

[![Volver al índice](https://img.shields.io/badge/Volver-Índice-blue?style=flat)](../README.md)
[![English](https://img.shields.io/badge/English-Version-green?style=flat)](README_EN.md)

## 📋 Contenido

- [Introducción a las expresiones](#introducción-a-las-expresiones)
- [Interpolación de strings](#interpolación-de-strings)
- [Operadores](#operadores)
- [Funciones de strings](#funciones-de-strings)
- [Funciones numéricas](#funciones-numéricas)
- [Funciones de colecciones](#funciones-de-colecciones)
- [Funciones de fecha y hora](#funciones-de-fecha-y-hora)
- [Funciones de sistema de archivos](#funciones-de-sistema-de-archivos)
- [Funciones de codificación](#funciones-de-codificación)
- [Funciones de red](#funciones-de-red)
- [Locals](#locals)
- [Ejemplos prácticos](#ejemplos-prácticos)
- [Ejercicios](#ejercicios)

---

## Introducción a las expresiones

Las **expresiones** en Terraform permiten calcular valores dinámicamente. Pueden usarse en:

- Valores de argumentos
- Valores por defecto de variables
- Outputs
- Locals
- Condiciones de recursos

### Tipos de expresiones

```hcl
# Literales
name = "mi-recurso"
count = 5
enabled = true

# Referencias
name = var.project_name
id = aws_vpc.main.id

# Interpolación
name = "app-${var.environment}"

# Funciones
name = upper(var.name)

# Operadores
count = var.enabled ? 1 : 0
```

---

## Interpolación de strings

### Sintaxis básica

```hcl
# Interpolación simple
name = "servidor-${var.environment}"

# Múltiples interpolaciones
name = "${var.project}-${var.environment}-${var.region}"

# Con expresiones
name = "servidor-${var.environment == "prod" ? "produccion" : "desarrollo"}"
```

### Directivas de plantilla

```hcl
# %{ if CONDITION }...%{ endif }
output "message" {
  value = "El servidor está %{ if var.enabled }activo%{ else }inactivo%{ endif }"
}

# %{ for ITEM in COLLECTION }...%{ endfor }
output "servers" {
  value = <<-EOT
    Servidores:
    %{ for name in var.server_names ~}
    - ${name}
    %{ endfor ~}
  EOT
}
```

### Heredoc

```hcl
# Heredoc estándar
description = <<EOF
Esta es una descripción
de múltiples líneas
para el recurso.
EOF

# Heredoc con sangría (indented)
description = <<-EOF
    Esta es una descripción
    de múltiples líneas
    para el recurso.
  EOF
```

---

## Operadores

### Operadores aritméticos

```hcl
locals {
  suma       = 5 + 3      # 8
  resta      = 10 - 4     # 6
  multiplicacion = 3 * 4  # 12
  division   = 20 / 4     # 5
  modulo     = 10 % 3     # 1
  negacion   = -5         # -5
}
```

### Operadores de comparación

```hcl
locals {
  igual          = var.env == "prod"    # true/false
  diferente      = var.env != "dev"     # true/false
  menor          = var.count < 10       # true/false
  menor_igual    = var.count <= 10      # true/false
  mayor          = var.count > 5        # true/false
  mayor_igual    = var.count >= 5       # true/false
}
```

### Operadores lógicos

```hcl
locals {
  # AND - ambos deben ser true
  es_produccion_activa = var.env == "prod" && var.enabled

  # OR - al menos uno debe ser true
  necesita_backup = var.env == "prod" || var.env == "staging"

  # NOT - negación
  no_es_desarrollo = !var.is_dev
}
```

### Operador ternario (condicional)

```hcl
# Sintaxis: CONDITION ? TRUE_VALUE : FALSE_VALUE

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

## Funciones de strings

### Manipulación básica

```hcl
locals {
  # upper - convertir a mayúsculas
  upper_name = upper("mi-servidor")  # "MI-SERVIDOR"

  # lower - convertir a minúsculas
  lower_name = lower("MI-SERVIDOR")  # "mi-servidor"

  # title - capitalizar palabras
  title_name = title("mi servidor web")  # "Mi Servidor Web"

  # trim - eliminar espacios
  trimmed = trim("  hola  ", " ")  # "hola"
  
  # trimprefix - eliminar prefijo
  no_prefix = trimprefix("env-production", "env-")  # "production"
  
  # trimsuffix - eliminar sufijo
  no_suffix = trimsuffix("server.example.com", ".example.com")  # "server"
}
```

### Búsqueda y reemplazo

```hcl
locals {
  # replace - reemplazar texto
  replaced = replace("hello-world", "-", "_")  # "hello_world"
  
  # regex - extraer con expresión regular
  domain = regex("https://([^/]+)/.*", "https://example.com/path")[0]  # "example.com"
  
  # regexall - encontrar todas las coincidencias
  numbers = regexall("[0-9]+", "abc123def456")  # ["123", "456"]
  
  # can - verificar si expresión es válida
  is_valid_email = can(regex("@", var.email))
}
```

### Formateo

```hcl
locals {
  # format - formatear string (estilo printf)
  formatted = format("Servidor: %s, Puerto: %d", "web", 8080)
  # "Servidor: web, Puerto: 8080"
  
  # formatlist - formatear lista
  server_names = formatlist("server-%s", ["a", "b", "c"])
  # ["server-a", "server-b", "server-c"]
  
  # join - unir lista con separador
  joined = join(", ", ["a", "b", "c"])  # "a, b, c"
  
  # split - dividir string
  parts = split(",", "a,b,c")  # ["a", "b", "c"]
}
```

### Otras funciones de strings

```hcl
locals {
  # length - longitud del string
  len = length("hola")  # 4
  
  # substr - subcadena
  sub = substr("hello world", 0, 5)  # "hello"
  
  # chomp - eliminar salto de línea final
  clean = chomp("hello\n")  # "hello"
  
  # indent - añadir sangría
  indented = indent(2, "line1\nline2")
  
  # strrev - invertir string
  reversed = strrev("hola")  # "aloh"
}
```

---

## Funciones numéricas

```hcl
locals {
  # abs - valor absoluto
  absolute = abs(-5)  # 5

  # ceil - redondear hacia arriba
  ceiling = ceil(4.3)  # 5

  # floor - redondear hacia abajo
  floored = floor(4.9)  # 4

  # max - valor máximo
  maximum = max(5, 10, 3)  # 10

  # min - valor mínimo
  minimum = min(5, 10, 3)  # 3

  # log - logaritmo
  logarithm = log(100, 10)  # 2

  # pow - potencia
  power = pow(2, 8)  # 256

  # signum - signo del número
  sign = signum(-5)  # -1

  # parseint - convertir string a entero
  parsed = parseint("100", 10)  # 100
}
```

---

## Funciones de colecciones

### Funciones de listas

```hcl
locals {
  mi_lista = ["a", "b", "c", "d", "e"]

  # length - longitud
  len = length(local.mi_lista)  # 5

  # element - obtener elemento por índice (con wrap)
  elem = element(local.mi_lista, 1)  # "b"

  # index - obtener índice de elemento
  idx = index(local.mi_lista, "c")  # 2

  # contains - verificar si contiene elemento
  has_a = contains(local.mi_lista, "a")  # true

  # concat - concatenar listas
  combined = concat(["x"], local.mi_lista, ["z"])

  # distinct - elementos únicos
  unique = distinct(["a", "b", "a", "c"])  # ["a", "b", "c"]

  # flatten - aplanar listas anidadas
  flat = flatten([["a", "b"], ["c", ["d", "e"]]])
  # ["a", "b", "c", "d", "e"]

  # reverse - invertir lista
  rev = reverse(local.mi_lista)  # ["e", "d", "c", "b", "a"]

  # slice - obtener sublista
  sub = slice(local.mi_lista, 1, 3)  # ["b", "c"]

  # sort - ordenar lista
  sorted = sort(["c", "a", "b"])  # ["a", "b", "c"]

  # compact - eliminar strings vacíos
  compacted = compact(["a", "", "b", ""])  # ["a", "b"]

  # coalesce - primer valor no vacío
  first_valid = coalesce("", "", "valor")  # "valor"

  # coalescelist - primera lista no vacía
  first_list = coalescelist([], [], ["a", "b"])  # ["a", "b"]
}
```

### Funciones de mapas

```hcl
locals {
  mi_mapa = {
    name    = "servidor"
    env     = "prod"
    region  = "europe"
  }

  # keys - obtener claves
  map_keys = keys(local.mi_mapa)  # ["env", "name", "region"]

  # values - obtener valores
  map_values = values(local.mi_mapa)  # ["prod", "servidor", "europe"]

  # lookup - buscar valor con default
  found = lookup(local.mi_mapa, "name", "default")  # "servidor"
  not_found = lookup(local.mi_mapa, "missing", "default")  # "default"

  # merge - combinar mapas
  merged = merge(
    local.mi_mapa,
    { extra = "valor" }
  )

  # zipmap - crear mapa desde dos listas
  zipped = zipmap(
    ["a", "b", "c"],
    [1, 2, 3]
  )  # {a = 1, b = 2, c = 3}
}
```

### Funciones de conjuntos

```hcl
locals {
  set_a = toset(["a", "b", "c"])
  set_b = toset(["b", "c", "d"])

  # setintersection - intersección
  common = setintersection(local.set_a, local.set_b)
  # toset(["b", "c"])

  # setunion - unión
  all = setunion(local.set_a, local.set_b)
  # toset(["a", "b", "c", "d"])

  # setsubtract - diferencia
  only_a = setsubtract(local.set_a, local.set_b)
  # toset(["a"])

  # setproduct - producto cartesiano
  product = setproduct(["a", "b"], [1, 2])
  # [["a", 1], ["a", 2], ["b", 1], ["b", 2]]
}
```

### Transformaciones con for

```hcl
locals {
  servers = {
    web = { type = "t3.micro", count = 2 }
    api = { type = "t3.small", count = 3 }
    db  = { type = "m5.large", count = 1 }
  }

  # Transformar lista
  server_names = [for s in ["web", "api", "db"] : upper(s)]
  # ["WEB", "API", "DB"]

  # Transformar mapa a lista
  server_types = [for name, config in local.servers : "${name}: ${config.type}"]
  # ["web: t3.micro", "api: t3.small", "db: m5.large"]

  # Transformar mapa a mapa
  server_counts = { for name, config in local.servers : name => config.count }
  # {web = 2, api = 3, db = 1}

  # Filtrar con if
  large_servers = { 
    for name, config in local.servers : name => config 
    if config.count > 1 
  }
  # {web = {...}, api = {...}}
}
```

---

## Funciones de fecha y hora

```hcl
locals {
  # timestamp - marca de tiempo actual
  now = timestamp()  # "2024-01-15T10:30:00Z"

  # formatdate - formatear fecha
  formatted_date = formatdate("DD-MM-YYYY", timestamp())
  # "15-01-2024"

  formatted_datetime = formatdate("YYYY-MM-DD hh:mm:ss", timestamp())
  # "2024-01-15 10:30:00"

  # timeadd - añadir tiempo
  future = timeadd(timestamp(), "24h")   # +24 horas
  past = timeadd(timestamp(), "-720h")   # -30 días

  # timecmp - comparar tiempos
  # Devuelve -1, 0, o 1
  comparison = timecmp("2024-01-01T00:00:00Z", "2024-06-01T00:00:00Z")
  # -1 (el primero es anterior)
}

# Uso práctico: nombres únicos
resource "google_storage_bucket" "backup" {
  name = "backup-${formatdate("YYYYMMDD-hhmmss", timestamp())}"
}
```

---

## Funciones de sistema de archivos

```hcl
locals {
  # file - leer contenido de archivo
  config_content = file("${path.module}/config.json")

  # fileexists - verificar si existe
  has_config = fileexists("${path.module}/config.json")

  # templatefile - procesar plantilla
  user_data = templatefile("${path.module}/templates/init.sh", {
    hostname    = var.hostname
    environment = var.environment
  })

  # filebase64 - leer archivo en base64
  encoded_file = filebase64("${path.module}/files/script.sh")

  # fileset - obtener lista de archivos
  all_tf_files = fileset(path.module, "*.tf")
  all_configs = fileset(path.module, "configs/**/*.json")

  # basename - nombre base del archivo
  name = basename("/path/to/file.txt")  # "file.txt"

  # dirname - directorio del archivo
  dir = dirname("/path/to/file.txt")  # "/path/to"

  # abspath - ruta absoluta
  abs = abspath("relative/path")

  # pathexpand - expandir ~
  home_path = pathexpand("~/terraform")
}

# Ejemplo práctico: cargar script de inicio
resource "google_compute_instance" "server" {
  # ...
  metadata_startup_script = templatefile("${path.module}/scripts/startup.sh", {
    db_host = var.db_host
    db_port = var.db_port
  })
}
```

### Uso de templatefile

**templates/startup.sh**
```bash
#!/bin/bash
echo "Configurando servidor..."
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

## Funciones de codificación

```hcl
locals {
  # JSON
  json_encode = jsonencode({
    name = "servidor"
    port = 8080
  })
  # '{"name":"servidor","port":8080}'

  json_decode = jsondecode("{\"name\":\"test\"}")
  # { name = "test" }

  # YAML
  yaml_encode = yamlencode({
    name = "servidor"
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

  # Gzip + Base64 (para user_data)
  gzip_b64 = base64gzip("#!/bin/bash\necho hello")
}
```

---

## Funciones de red

```hcl
locals {
  # cidrhost - obtener IP de host en CIDR
  first_host = cidrhost("10.0.0.0/24", 1)   # "10.0.0.1"
  tenth_host = cidrhost("10.0.0.0/24", 10)  # "10.0.0.10"

  # cidrnetmask - obtener máscara de red
  netmask = cidrnetmask("10.0.0.0/24")  # "255.255.255.0"

  # cidrsubnet - crear subredes
  # cidrsubnet(prefix, newbits, netnum)
  subnet_0 = cidrsubnet("10.0.0.0/16", 8, 0)   # "10.0.0.0/24"
  subnet_1 = cidrsubnet("10.0.0.0/16", 8, 1)   # "10.0.1.0/24"
  subnet_10 = cidrsubnet("10.0.0.0/16", 8, 10) # "10.0.10.0/24"

  # cidrsubnets - crear múltiples subredes
  subnets = cidrsubnets("10.0.0.0/16", 8, 8, 8, 4)
  # ["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24", "10.0.0.0/20"]
}

# Ejemplo práctico: crear subredes automáticamente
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

Los **locals** son valores intermedios calculados que simplifican tu código:

```hcl
locals {
  # Valores calculados
  environment = var.env == "production" ? "prod" : var.env
  
  # Tags comunes
  common_tags = {
    Environment = local.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
    Owner       = var.owner
  }

  # Nombres formateados
  resource_prefix = "${var.project_name}-${local.environment}"

  # Configuraciones derivadas
  instance_type = lookup({
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "m5.large"
  }, local.environment, "t3.micro")

  # Cálculos complejos
  total_instances = sum([
    for config in var.server_configs : config.count
  ])
}

# Uso en recursos
resource "aws_instance" "server" {
  instance_type = local.instance_type
  tags          = merge(local.common_tags, {
    Name = "${local.resource_prefix}-server"
  })
}
```

---

## Ejemplos prácticos

### Ejemplo 1: Configuración dinámica de instancias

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

### Ejemplo 2: Generación de subredes

```hcl
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

variable "availability_zones" {
  default = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
}

locals {
  # Generar CIDRs para subredes públicas y privadas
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

### Ejemplo 3: Etiquetas consistentes

```hcl
variable "project" {
  default = "mi-aplicacion"
}

variable "environment" {
  default = "dev"
}

variable "owner" {
  default = "equipo-plataforma"
}

locals {
  # Tags base que se aplican a todos los recursos
  base_tags = {
    Project     = var.project
    Environment = var.environment
    Owner       = var.owner
    ManagedBy   = "terraform"
    CreatedAt   = formatdate("YYYY-MM-DD", timestamp())
  }

  # Función para crear tags con nombre
  name_prefix = "${var.project}-${var.environment}"
}

# Función reutilizable para tags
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

## Ejercicios

### Ejercicio 1: Manipulación de strings

Crea locals que:
1. Conviertan un nombre a minúsculas y reemplacen espacios por guiones
2. Generen un nombre de bucket único con timestamp
3. Extraigan el dominio de una URL

<details>
<summary>Ver solución</summary>

```hcl
locals {
  # 1. Nombre normalizado
  raw_name = "Mi Servidor Web"
  normalized_name = lower(replace(local.raw_name, " ", "-"))
  # "mi-servidor-web"

  # 2. Nombre de bucket único
  bucket_name = "backup-${formatdate("YYYYMMDD-hhmmss", timestamp())}"
  # "backup-20240115-103000"

  # 3. Extraer dominio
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

### Ejercicio 2: Transformación de colecciones

Dado el siguiente mapa de servidores, genera:
1. Lista de nombres de servidores
2. Mapa con solo los servidores de producción
3. Total de instancias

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
<summary>Ver solución</summary>

```hcl
locals {
  # 1. Lista de nombres
  server_names = keys(var.servers)
  # ["api", "dev", "web"]

  # 2. Solo producción
  prod_servers = {
    for name, config in var.servers :
    name => config if config.env == "prod"
  }
  # {web = {...}, api = {...}}

  # 3. Total de instancias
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

### Ejercicio 3: Generación de subredes

Crea una configuración que genere 4 subredes a partir de un CIDR base, mostrando el rango de cada una.

<details>
<summary>Ver solución</summary>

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

## 📚 Recursos adicionales

- [Expresiones - Documentación oficial](https://www.terraform.io/language/expressions)
- [Funciones Built-in](https://www.terraform.io/language/functions)
- [Funciones de strings](https://www.terraform.io/language/functions/join)
- [Funciones de colecciones](https://www.terraform.io/language/functions/flatten)
- [Funciones de red](https://www.terraform.io/language/functions/cidrsubnet)

---

## Navegación

| Anterior | Siguiente |
|----------|-----------|
| [← Data Sources](../06-data-sources/README.md) | [Condicionales y Bucles →](../08-condicionales-bucles/README.md) |
