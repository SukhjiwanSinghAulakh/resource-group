# Resource Group Module

<p align="center">
  <a href="https://github.com/SukhjiwanSinghAulakh/resource-group">
    <img src="https://img.shields.io/badge/GitHub-View%20Repository-181717?logo=github&logoColor=white" alt="GitHub repository">
  </a>
  <img src="https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Azure-AzureRM-0078D4?logo=microsoftazure&logoColor=white" alt="Azure">
</p>

Reusable Terraform module to create multiple Azure Resource Groups using `for_each` and environment-based naming conventions.

## Features

- Reusable Terraform module.
- Supports multiple Resource Groups.
- Environment-based resource naming.
- Supports Dev, UAT and Prod environments.
- Configurable Azure regions.
- Supports resource tags.
- Configurable Terraform operation timeouts.
- GitHub module source support.

## Naming Convention

The module automatically generates Resource Group names using this pattern:

```text
<environment>-rg-<resource-name>
```

### Generated Resource Names

| Environment | Input Name | Generated Azure Name |
|---|---|---|
| Dev | frontend | dev-rg-frontend |
| Dev | backend | dev-rg-backend |
| UAT | frontend | uat-rg-frontend |
| UAT | backend | uat-rg-backend |
| Prod | frontend | prod-rg-frontend |
| Prod | backend | prod-rg-backend |

Change the `environment` variable to generate names for different environments.

## Inputs

| Name | Type | Required | Description |
|---|---|---|---|
| `environment` | `string` | Yes | Deployment environment: dev, uat or prod |
| `resource_groups` | `map(object)` | Yes | Resource Group configurations |
| `name` | `string` | Yes | Resource name suffix, e.g. frontend or backend |
| `location` | `string` | Yes | Azure region |
| `tags` | `map(string)` | No | Resource tags; defaults to `{}` |
| `timeouts` | `object` | No | Create, read, update and delete timeouts |

## Example Input

### Dev Environment

```hcl
environment = "dev"

resource_groups = {
  frontend = {
    name     = "frontend"
    location = "East US"

    tags = {
      Project     = "Azure-Terraform"
      Environment = "Dev"
    }
  }

  backend = {
    name     = "backend"
    location = "East US"
  }
}
```

Generated names:

```text
dev-rg-frontend
dev-rg-backend
```

### UAT Environment

```hcl
environment = "uat"

resource_groups = {
  frontend = {
    name     = "frontend"
    location = "East US"
  }

  backend = {
    name     = "backend"
    location = "East US"
  }
}
```

Generated names:

```text
uat-rg-frontend
uat-rg-backend
```

### Production Environment

```hcl
environment = "prod"

resource_groups = {
  frontend = {
    name     = "frontend"
    location = "East US"
  }

  backend = {
    name     = "backend"
    location = "East US"
  }
}
```

Generated names:

```text
prod-rg-frontend
prod-rg-backend
```

## Root Module Usage

### Option 1: Local Module

```hcl
module "resource_group" {
  source = "../../modules/resource-group"

  environment     = var.environment
  resource_groups = var.resource_groups
}
```

### Option 2: GitHub Module

```hcl
module "resource_group" {
  source          = "git::https://github.com/SukhjiwanSinghAulakh/resource-group.git"

  environment     = var.environment
  resource_groups = var.resource_groups
}

```

## Environment Variables

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "resource_groups" {
  description = "Resource Group configurations"

  type = map(object({
    name     = string
    location = string
    tags     = optional(map(string), {})

    timeouts = optional(object({
      create = optional(string, "90m")
      read   = optional(string, "5m")
      update = optional(string, "90m")
      delete = optional(string, "90m")
    }), {})
  }))
}
```

## Environment-specific tfvars

Use separate variable files for each environment.

**dev.tfvars**

```hcl
environment = "dev"
```

**uat.tfvars**

```hcl
environment = "uat"
```

**prod.tfvars**

```hcl
environment = "prod"
```

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Upgrade module and provider dependencies:

```bash
terraform init -upgrade
```

Format Terraform files:

```bash
terraform fmt -recursive
```

Validate configuration:

```bash
terraform validate
```

Review infrastructure changes:

```bash
terraform plan -var-file="dev.tfvars"
```

Deploy infrastructure:

```bash
terraform apply -var-file="dev.tfvars"
```

## Outputs

| Output | Description |
|---|---|
| `resource_group_ids` | Map of Resource Group IDs |
| `resource_group_names` | Map of generated Resource Group names |
| `resource_group_locations` | Map of Resource Group locations |

## Important Notes

- The Resource Group name is generated automatically using `environment`, `rg` and the supplied resource name.
- Azure Resource Group names must follow Azure naming restrictions.
- The selected Resource Group name must be unique within the Azure subscription.
- Changing an existing Resource Group name can cause Terraform to replace the resource.
- Always review `terraform plan` before applying changes.
- Use separate Terraform state files or backend keys for Dev, UAT and Production.

## Author

**Sukhjiwan Singh**

[GitHub Profile](https://github.com/SukhjiwanSinghAulakh)  
[Resource Group Module Repository](https://github.com/SukhjiwanSinghAulakh/resource-group)
