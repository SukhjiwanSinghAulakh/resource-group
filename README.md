# Resource Group Module

\<p align="center">   \<a href="[https://github.com/SukhjiwanSinghAulakh/resource-group](https://github.com/SukhjiwanSinghAulakh/resource-group)">     \<img src="[https://img.shields.io/badge/GitHub-View%20Repository-181717?logo=github&logoColor=white](https://img.shields.io/badge/GitHub-View%20Repository-181717?logo=github\&logoColor=white)" alt="GitHub Repository">   \</a>   \<img src="[https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform&logoColor=white](https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform\&logoColor=white)" alt="Terraform">   \<img src="[https://img.shields.io/badge/Azure-AzureRM-0078D4?logo=microsoftazure&logoColor=white](https://img.shields.io/badge/Azure-AzureRM-0078D4?logo=microsoftazure\&logoColor=white)" alt="Azure"> \</p>

A reusable Terraform module to create one or multiple Azure Resource Groups using an environment-based naming convention.

## Features

- Create multiple Azure Resource Groups using `for_each`.
- Environment-based resource naming.
- Supports Dev, UAT, and Prod environments.
- Configurable Azure region.
- Optional resource tags.
- Configurable Terraform resource timeouts.
- Reusable module for local and GitHub-based deployments.

## Naming Convention

All Resource Groups follow this naming pattern:

```text
<environment>-rg-<resource-name>
```

| Environment | Resource Name | Generated Azure Name |
| ----------- | ------------- | -------------------- |
| Dev         | frontend      | dev-rg-frontend      |
| Dev         | backend       | dev-rg-backend       |
| UAT         | frontend      | uat-rg-frontend      |
| UAT         | backend       | uat-rg-backend       |
| Prod        | frontend      | prod-rg-frontend     |
| Prod        | backend       | prod-rg-backend      |

Change only the `environment` variable to deploy resources for a different environment.

## Requirements

- Terraform >= 1.5.0
- AzureRM Provider >= 4.0
- An authenticated Azure account or service principal.

## Inputs

| Name              | Type          | Required | Description                                     |
| ----------------- | ------------- | -------: | ----------------------------------------------- |
| `environment`     | `string`      |      Yes | Deployment environment: `dev`, `uat`, or `prod` |
| `resource_groups` | `map(object)` |      Yes | Resource Group configurations                   |
| `name`            | `string`      |      Yes | Resource name suffix, e.g. `frontend`           |
| `location`        | `string`      |      Yes | Azure region                                    |
| `tags`            | `map(string)` |       No | Resource tags; defaults to `{}`                 |
| `timeouts`        | `object`      |       No | Resource operation timeouts                     |

## Example Input

### variables.tf

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "uat", "prod"], lower(var.environment))
    error_message = "Environment must be dev, uat, or prod."
  }
}
```

### terraform.tfvars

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

    tags = {
      Project     = "Azure-Terraform"
      Environment = "Dev"
    }
  }
}
```

**Generated Resource Groups:**

```text
dev-rg-frontend
dev-rg-backend
```

## Root Module Call

### Local Module

```hcl
module "resource_group" {
  source = "../../modules/resource-group"

  environment     = var.environment
  resource_groups = var.resource_groups
}
```

### GitHub Module

```hcl
module "resource_group" {
  source = "git::https://github.com/SukhjiwanSinghAulakh/resource-group.git?ref=main"

  environment     = var.environment
  resource_groups = var.resource_groups
}
```

## Deploy Different Environments

Only update the environment value in your environment-specific `.tfvars` file.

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

Run Terraform using the relevant file:

```bash
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

Use separate Terraform state files or backend keys for Dev, UAT, and Prod.

## Terraform Commands

```bash
terraform init
terraform init -upgrade

terraform fmt -recursive
terraform validate

terraform plan
terraform apply
```

## Important Notes

- The module automatically generates Resource Group names using the selected environment.
- Do not include the environment prefix or `rg` prefix in the input `name`; provide only the resource name suffix.
- Changing the environment or generated Resource Group name can cause Terraform to replace an existing Resource Group.
- Always review `terraform plan` before applying changes.
- Use separate state files for each environment.
- Keep production resource tags and access permissions aligned with your organization's standards.

## Author

**GitHub:** [Sukhjiwan Singh](https://github.com/SukhjiwanSinghAulakh)

**Repository:** [Resource Group Terraform Module](https://github.com/SukhjiwanSinghAulakh/resource-group)
