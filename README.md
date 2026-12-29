# Resource Group Module

<p align="center">
  <a href="https://github.com/">
    <img src="https://img.shields.io/badge/GitHub-View%20Repository-181717?logo=github&logoColor=white" alt="GitHub repository">
  </a>
  <img src="https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Azure-AzureRM-0078D4?logo=microsoftazure&logoColor=white" alt="Azure">
</p>


Reusable Terraform module to create one or more Azure Resource Groups.

## Inputs

| Name | Type | Required | Description |
|---|---|---:|---|
| `resource_groups` | `map(object)` | Yes | Resource Group configurations |
| `name` | `string` | Yes | Azure Resource Group name |
| `location` | `string` | Yes | Azure region |
| `tags` | `map(string)` | No | Resource tags; defaults to `{}` |

## Example input

```hcl
resource_groups = {{
  dev = {{
    name     = "rg-dev"
    location = "East US"
    tags = {{
      Environment = "Dev"
      Project     = "Azure-Terraform"
    }}
  }}

  prod = {{
    name     = "rg-prod"
    location = "East US"
  }}
}}
```

## Root module call

```hcl
module "resource_group" {{
  source          = "../../modules/resource-group" (or)  source = "git::https://github.com/SukhjiwanSinghAulakh/resource-group.git"
  resource_groups = var.resource_groups
}}
```

## What the inputs mean

- `dev` and `prod` are Terraform map keys, not Azure resource names.
- `name` is the actual Azure Resource Group name.
- `location` selects the Azure region.
- `tags` are optional key/value metadata.

> Match this example with the exact variable schema implemented in this module.

## Run

```bash
terraform init (or) terraform init -upgrade
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```
