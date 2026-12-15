# Terraform: Give repeated resources stable names

Use `count` when instances are interchangeable. Use `for_each` when each one has a meaningful key you want to keep attached to it.

```hcl
resource "terraform_data" "worker" {
  for_each = toset(["api", "reports"])
  input    = each.key
}
```

Terraform addresses these as `terraform_data.worker["api"]` and `...["reports"]`. With a numbered `count`, inserting or removing an item can shift later indexes. Terraform may then update or destroy and recreate instances whose meaning did not change. Keys must be known before Terraform performs remote actions, and must not be sensitive.

**Sources:** [Terraform `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each), [Terraform `terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data), [Terraform install and release information](https://developer.hashicorp.com/terraform/install). Availability checked 15 December 2026; Terraform 1.17.1.
