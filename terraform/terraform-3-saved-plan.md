# Terraform: Plan now, apply that plan later

For an automated workflow, save the reviewed plan and apply that exact plan file:

```sh
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Applying a saved plan does not prompt for approval: passing the file is the approval step. Review it first, protect it like sensitive data, add `tfplan` to `.gitignore`, and delete it when it is no longer needed. Plan files may contain sensitive values. Plans can also become stale as infrastructure changes, so regenerate and review when appropriate.

**Sources:** [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan), [Terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply), [Terraform install and release information](https://developer.hashicorp.com/terraform/install). Availability checked 15 December 2026; Terraform 1.17.1.
