# Terraform: `validate` checks shape; `plan` checks a run

`terraform validate` is a useful first pass: it checks whether the configuration is syntactically valid and internally consistent. It does not check remote services or provider APIs.

```sh
terraform init -backend=false
terraform validate
```

Then use `terraform plan` to evaluate a particular run with its variables, workspace, state, providers, and remote data. Plan previews proposed changes; it does not apply them. Read the plan before approving any infrastructure change.

**Sources:** [Terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate), [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan), [Terraform install and release information](https://developer.hashicorp.com/terraform/install). Availability checked 15 December 2026; Terraform 1.17.1.
