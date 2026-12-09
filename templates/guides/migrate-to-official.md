---
page_title: "Migrate to the official OpenAI provider"
description: |-
  Transfer management of existing OpenAI resources from mkdev-me/openai to openai/openai.
---

# Migrate to the official OpenAI provider

For new organization and project administration, use [OpenAI's official provider](https://registry.terraform.io/providers/openai/openai/latest/docs). Existing configurations can use both providers in one workspace. This guide covers mkdev `2.3.0` and OpenAI `2.1.0`. It uses Terraform 1.7 or later for declarative removal and import.

## Decide what to move

Projects, groups, invites, role assignments, service accounts, and project rate limits have official counterparts. Files, vector stores and their file attachments, Batch API jobs, and model calls can stay with mkdev. Admin API keys and standalone lookups of project keys and service accounts also lack direct equivalents in OpenAI 2.1.0. Keep mkdev configured while any resource, data source, or child module still uses it.

Start with a project. Record its Terraform address, remote ID, and current settings. Check which outputs, modules, and downstream workspaces consume its attributes. Run a baseline plan in the correct workspace, pause concurrent applies, and keep a recoverable state snapshot in your secured backend. State and saved plans can contain credentials. A bulk `terraform state replace-provider` changes the provider address for every matching object and does not translate schemas or import IDs.

## Move one existing project

1. Keep the existing mkdev local name and provider configuration. Add the official provider under a second local name in the existing `required_providers` block, then run `terraform init`. Supply `OPENAI_ADMIN_KEY` to the process running the official provider. In a child module, declare the matching provider source and pass the configuration through the module's `providers` map when necessary.

   ```hcl
   terraform {
     required_version = ">= 1.7"
     required_providers {
       openai = {
         source  = "mkdev-me/openai"
         version = "2.3.0"
       }
       official = {
         source  = "openai/openai"
         version = "2.1.0"
       }
     }
   }

   provider "official" {}
   ```

2. Suppose mkdev currently owns `openai_project.app`. Replace that resource block with the three blocks below. Substitute the actual project ID and name, preserve any configured geography or external encryption key, and update references to `openai_project.app_official`. The two addresses must be distinct for this handoff. The `removed` block covers every instance of the old resource, so inventory every `count` or `for_each` instance and prepare an import for each before using this pattern on a collection.

   ```hcl
   removed {
     from = openai_project.app
     lifecycle {
       destroy = false
     }
   }

   resource "openai_project" "app_official" {
     provider = official
     name     = "Application"
   }

   import {
     to       = openai_project.app_official
     provider = official
     id       = "proj_123"
   }
   ```

3. Run `terraform plan -out=migration.tfplan` and inspect the plan. For this single-project example, expect Terraform to forget the old address, import the same ID at the new address, and report zero resources to add, change, or destroy. Resolve any updates, replacements, or destroys before applying. Run `terraform apply migration.tfplan`, inspect `terraform state show openai_project.app_official`, then run `terraform plan` again and expect no changes. Repeat for the next resource.

If a handoff is interrupted, inspect the current state before retrying. If the old address has already been forgotten and the new address is missing, keep the import block and plan again against the same remote ID. Resume other applies after the follow-up plan is clean.

## Translate the remaining resources

All type names below use the `openai_` prefix. Substitute the real IDs from the existing object or the API. An import ID combines the components shown in the last column.

| mkdev type | Official type | Official import ID |
| --- | --- | --- |
| `project`, `group`, `invite`, `organization_user` | Same type | Project, group, invite, or user ID respectively |
| `organization_role` | `role` | Role ID |
| `organization_group_role` | `group_role` | `group_id/role_id` |
| `organization_user_role` | `user_role` | `user_id/role_id` |
| `group_user` | `group_user` | `group_id/user_id` |
| `project_role` | `project_role` | `project_id/role_id` |
| `project_user` | `project_user` | `project_id/user_id` |
| `project_group` | `project_group` | `project_id/group_id/role` |
| `project_service_account` | `project_service_account` | `project_id/service_account_id` |
| `rate_limit` | `project_rate_limit` | `project_id/rate_limit_id` |

- **Memberships and roles.** mkdev's project user and group resources own a set of `role_ids`. The official membership resources take one `role`. Read the existing membership and its grants before choosing that value. A user membership can report `member`, while a group import takes a role ID such as `role-api-project-member`. The official group import records the role you supply, so verify it against the group’s actual grants. Represent additional grants with `project_user_role` or `project_group_role`, one per grant. Their import IDs are `project_id/user_id/role_id` and `project_id/group_id/role_id`. Account for every grant before handing over the membership and give each grant a single owner. Official custom role definitions use `role_name` where mkdev uses `name`.
- **Lookups and outputs.** Rewrite mkdev group and project-role lookups by name to use IDs or filter the official plural data sources. Check all downstream references. For example, the official project timestamps are numbers while mkdev's are strings.
- **Service-account credentials.** mkdev can expose the one-time `api_key_value` at account creation. The official resource manages only the account. Before forgetting the mkdev address, verify that the existing key is available to its consumers through their secret store and remove dependencies on that Terraform output. Import the existing account by ID. Import cannot recover the key. If a replacement key is needed, provision and roll it out separately before retiring the old one.
- **Rate limits.** mkdev selects a limit by model name. Read the existing `rate_limit_id` from mkdev state or match the model in the official `openai_project_rate_limits` data source. Use that ID and the existing limit values in the official resource. Check renamed arguments such as `max_requests_per_minute` → `max_requests_per_1_minute`. Use the forget-and-import procedure above to preserve the limits during the handoff.

Check the versioned schemas for each resource before applying. [mkdev 2.3.0 resources](https://github.com/mkdev-me/terraform-provider-openai/tree/v2.3.0/docs/resources) · [OpenAI 2.1.0 resources](https://github.com/openai/terraform-provider-openai/tree/v2.1.0/docs/resources) · [Terraform resource removal](https://developer.hashicorp.com/terraform/language/block/removed) · [Terraform import](https://developer.hashicorp.com/terraform/language/block/import)
