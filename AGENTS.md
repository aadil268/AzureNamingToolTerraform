# AGENTS.md

## Cursor Cloud specific instructions

This is a **Terraform IaC project** for provisioning Azure infrastructure (Resource Group, App Service Plan, Windows Web App) for the Azure Naming Tool. There is no application source code in this repository — only Terraform configuration and documentation.

### Key files

- `main.tf` — Provider config + resource definitions (azurerm)
- `variables.tf` — Input variables (resource group name, location, SKU, subscription ID)
- `outputs.tf` — Output values (resource names, URLs)
- `Guide/` — Deployment, configuration, and implementation documentation

### Development commands

| Command | Purpose |
|---|---|
| `terraform init` | Download provider plugins (azurerm, random) |
| `terraform validate` | Validate configuration syntax and structure |
| `terraform fmt -check -diff` | Lint: check formatting (canonical HCL style) |
| `terraform plan -var="subscription_id=<ID>"` | Preview infrastructure changes (requires Azure auth) |

### Caveats

- `terraform plan` and `terraform apply` require Azure CLI (`az`) to be installed and authenticated (`az login`). Without Azure credentials, these commands will fail at the authorization step.
- `terraform fmt -check` currently reports a pre-existing trailing-whitespace issue in `variables.tf` (exit code 3). This is cosmetic and does not affect validation.
- The `subscription_id` variable has no default value and must be provided via `-var`, a `.tfvars` file, or `TF_VAR_subscription_id` environment variable.
- The `.gitignore` excludes `.terraform/`, `*.tfvars`, state files, and lock files — `.terraform.lock.hcl` is ignored, so providers are re-resolved on each `terraform init`.
