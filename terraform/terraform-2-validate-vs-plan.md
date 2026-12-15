# Terraform: `validate` checks shape; `plan` checks a run

`terraform validate` is a useful configuration check: it checks whether the configuration is syntactically valid and internally consistent. It does not check remote services or provider APIs.

```sh
# Config-only validation; do not initialize the backend
terraform init -backend=false
terraform validate
```

Use `-backend=false` for a validation-only setup, such as CI that does not have backend credentials. For an actual plan in the configured workspace, run a normal `terraform init` to initialize its backend first, then run `terraform plan`. Plan evaluates that run's variables, workspace, state, providers, and remote data; it previews proposed changes but does not apply them. Read the plan before approving any infrastructure change.

```sh
# In the workspace configured for the real backend
terraform init
terraform plan
```

**Sources:** [Terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate), [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan), [Terraform install and release information](https://developer.hashicorp.com/terraform/install). Availability checked 15 December 2026; Terraform 1.17.1.
