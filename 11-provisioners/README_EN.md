# 📘 Lesson 11: Provisioners

[![Back to Index](https://img.shields.io/badge/Back-Index-blue?style=flat)](../README_EN.md)
[![Español](https://img.shields.io/badge/Español-Versión-green?style=flat)](README.md)

## 📋 Contents

- [What are Provisioners?](#what-are-provisioners)
- [When to use (and NOT use) provisioners](#when-to-use-and-not-use-provisioners)
- [local-exec](#local-exec)
- [remote-exec](#remote-exec)
- [file provisioner](#file-provisioner)
- [Creation and destruction provisioners](#creation-and-destruction-provisioners)
- [Error handling](#error-handling)
- [Alternatives to provisioners](#alternatives-to-provisioners)
- [Exercises](#exercises)

---

## What are Provisioners?

**Provisioners** allow executing actions on the local machine or on a remote resource after creation or before destruction.

| Provisioner | Description |
|-------------|-------------|
| `local-exec` | Executes a command on the local machine (where Terraform runs) |
| `remote-exec` | Executes a command on the remote machine (created resource) |
| `file` | Copies files or directories to the remote machine |

---

## When to use (and NOT use) provisioners

### ⚠️ Important notice from HashiCorp

> Provisioners are a **last resort**. HashiCorp recommends using native alternatives whenever possible.

### ✅ Legitimate use cases

- Run a bootstrap script that can't be done with `user_data`
- Register an instance in an external configuration system
- Run smoke tests after creation
- Trigger local processes (like updating Ansible inventories)

### ❌ Don't use provisioners for

- Installing software (use `user_data` / `metadata_startup_script`)
- Configuration management (use Ansible, Chef, Puppet, Packer)
- Tasks that should be declarative
- Tasks that can be done with `null_resource` + triggers

### Recommended alternatives

| Instead of... | Use... |
|---------------|--------|
| `remote-exec` to install software | `user_data` (AWS) or `metadata_startup_script` (GCP) |
| `remote-exec` to configure | Packer to create pre-configured images |
| `file` + `remote-exec` | Cloud-init |
| `local-exec` to call API | Native provider or `http` data source |

---

## local-exec

Executes a command on the **local** machine where Terraform runs.

### Basic syntax

```hcl
resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo 'Instance created with IP: ${self.public_ip}'"
  }
}
```

### Available attributes

```hcl
provisioner "local-exec" {
  command     = "echo hello"          # Command to execute (required)
  working_dir = "/tmp"                # Working directory
  interpreter = ["/bin/bash", "-c"]   # Command interpreter
  environment = {                     # Environment variables
    FOO = "bar"
    IP  = self.public_ip
  }
  when        = create                # create (default) or destroy
  on_failure  = continue              # continue or fail (default)
}
```

### Practical examples

#### Save IP to file

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo '${self.public_ip}' >> ip_addresses.txt"
  }
}
```

#### Update Ansible inventory

```hcl
resource "aws_instance" "servers" {
  count         = 3
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = <<-EOT
      echo "[web_servers]" > ansible_inventory.ini
      echo "${self.public_ip} ansible_user=ec2-user" >> ansible_inventory.ini
    EOT
  }
}
```

#### Call external API

```hcl
resource "aws_instance" "server" {
  # ...

  provisioner "local-exec" {
    command = <<-EOT
      curl -X POST https://api.monitoring.example.com/register \
        -H "Authorization: Bearer ${var.api_token}" \
        -H "Content-Type: application/json" \
        -d '{"hostname": "${self.tags["Name"]}", "ip": "${self.public_ip}"}'
    EOT
    interpreter = ["/bin/bash", "-c"]
    on_failure  = continue
  }
}
```

---

## remote-exec

Executes a command on the **remote** machine (the created resource).

### Requirements

- Remote machine must be accessible (public IP or VPN)
- A `connection` block with SSH or WinRM credentials is needed

### Basic syntax

```hcl
resource "aws_instance" "server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  key_name      = aws_key_pair.deployer.key_name

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "sudo systemctl start nginx"
    ]
  }
}
```

### Execution types

```hcl
# inline - List of commands
provisioner "remote-exec" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y docker.io"
  ]
}

# script - A local script to execute remotely
provisioner "remote-exec" {
  script = "scripts/setup.sh"
}

# scripts - Multiple local scripts
provisioner "remote-exec" {
  scripts = [
    "scripts/01-base.sh",
    "scripts/02-docker.sh",
    "scripts/03-app.sh"
  ]
}
```

### Connection block

```hcl
# SSH (Linux)
connection {
  type        = "ssh"
  user        = "ubuntu"
  private_key = file("~/.ssh/id_rsa")
  host        = self.public_ip
  port        = 22
  timeout     = "5m"
}

# WinRM (Windows)
connection {
  type     = "winrm"
  user     = "Administrator"
  password = var.admin_password
  host     = self.public_ip
  port     = 5986
  https    = true
  insecure = true
}
```

### GCP example

```hcl
resource "google_compute_instance" "server" {
  name         = "web-server"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2204-lts"
    }
  }

  network_interface {
    network = "default"
    access_config {}
  }

  metadata = {
    ssh-keys = "ubuntu:${file("~/.ssh/id_rsa.pub")}"
  }

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("~/.ssh/id_rsa")
    host        = self.network_interface[0].access_config[0].nat_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y docker.io",
      "sudo systemctl enable docker",
      "sudo systemctl start docker"
    ]
  }
}
```

---

## file provisioner

Copies files or directories from local to remote machine.

### Copy a file

```hcl
provisioner "file" {
  source      = "config/app.conf"
  destination = "/tmp/app.conf"
}
```

### Copy a directory

```hcl
provisioner "file" {
  source      = "config/"          # Copies directory contents
  destination = "/tmp/config"
}
```

### Copy dynamic content

```hcl
provisioner "file" {
  content = templatefile("${path.module}/templates/config.tpl", {
    db_host = var.db_host
    db_port = var.db_port
  })
  destination = "/tmp/config.yml"
}
```

---

## Creation and destruction provisioners

### Creation provisioner (default)

```hcl
provisioner "local-exec" {
  command = "echo 'Server created: ${self.public_ip}'"
  # when = create  # (implicit)
}
```

### Destruction provisioner

```hcl
provisioner "local-exec" {
  when    = destroy
  command = "echo 'Server destroyed: ${self.public_ip}'"
}
```

### Example: Register/deregister from load balancer

```hcl
resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  # Register on create
  provisioner "local-exec" {
    command = "aws elbv2 register-targets --target-group-arn ${var.tg_arn} --targets Id=${self.id}"
  }

  # Deregister on destroy
  provisioner "local-exec" {
    when    = destroy
    command = "aws elbv2 deregister-targets --target-group-arn ${var.tg_arn} --targets Id=${self.id}"
  }
}
```

---

## Error handling

### on_failure = fail (default)

If provisioner fails, resource is marked as "tainted" and will be recreated on next apply.

```hcl
provisioner "remote-exec" {
  on_failure = fail  # (default)
  inline = ["sudo apt-get install -y something"]
}
```

### on_failure = continue

If provisioner fails, Terraform continues without marking resource as tainted.

```hcl
provisioner "local-exec" {
  on_failure = continue
  command = "curl -f https://webhook.example.com/notify || true"
}
```

---

## Alternatives to provisioners

### 1. user_data (AWS) / metadata_startup_script (GCP)

```hcl
# AWS
resource "aws_instance" "server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  user_data = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    systemctl start nginx
  EOF
}

# GCP
resource "google_compute_instance" "server" {
  # ...
  metadata_startup_script = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    systemctl start nginx
  EOF
}
```

### 2. null_resource with triggers

```hcl
resource "null_resource" "deploy" {
  triggers = {
    app_version = var.app_version
  }

  provisioner "local-exec" {
    command = "./scripts/deploy.sh ${var.app_version}"
  }

  depends_on = [aws_instance.server]
}
```

### 3. terraform_data (Terraform 1.4+)

```hcl
resource "terraform_data" "deploy" {
  triggers_replace = [var.app_version]

  provisioner "local-exec" {
    command = "./scripts/deploy.sh"
  }

  depends_on = [aws_instance.server]
}
```

---

## Exercises

### Exercise 1: Basic local-exec

Create a resource that saves its IP to a local file when created.

<details>
<summary>View solution</summary>

```hcl
resource "aws_instance" "server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = <<-EOT
      echo "$(date): Instance ${self.id} - IP ${self.public_ip}" >> deploy.log
    EOT
  }

  tags = { Name = "provisioner-exercise" }
}
```

</details>

### Exercise 2: remote-exec with Nginx

Create an instance that installs and starts Nginx remotely.

<details>
<summary>View solution</summary>

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  key_name      = aws_key_pair.deploy.key_name

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "echo '<h1>Hello from Terraform!</h1>' | sudo tee /var/www/html/index.html",
      "sudo systemctl start nginx"
    ]
  }

  tags = { Name = "web-nginx" }
}
```

</details>

### Exercise 3: Creation and destruction provisioners

Create a resource that logs registration on create and deregistration on destroy.

<details>
<summary>View solution</summary>

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo 'REGISTER: ${self.id} (${self.public_ip})' >> registry.log"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "echo 'DEREGISTER: ${self.id}' >> registry.log"
  }

  tags = { Name = "app-server" }
}
```

</details>

---

## 📚 Additional resources

- [Provisioners - Official Documentation](https://www.terraform.io/language/resources/provisioners/syntax)
- [local-exec](https://www.terraform.io/language/resources/provisioners/local-exec)
- [remote-exec](https://www.terraform.io/language/resources/provisioners/remote-exec)
- [file](https://www.terraform.io/language/resources/provisioners/file)

---

## Navigation

| Previous | Next |
|----------|------|
| [← Workspaces](../10-workspaces/README_EN.md) | [Resource Import →](../12-import/README_EN.md) |
