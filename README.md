# Terraform Provider for OpenAI

[![Release](https://img.shields.io/github/v/release/mkdev-me/terraform-provider-openai)](https://github.com/mkdev-me/terraform-provider-openai/releases)
[![Go Report Card](https://goreportcard.com/badge/github.com/mkdev-me/terraform-provider-openai)](https://goreportcard.com/report/github.com/mkdev-me/terraform-provider-openai)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)

## Maintenance status

`mkdev-me/openai` is in maintenance mode. We prioritize critical fixes for existing deployments, including problems with credentials, state, and resource lifecycle. For new organization and project administration, use [OpenAI's official Terraform provider](https://registry.terraform.io/providers/openai/openai/latest/docs).

Existing deployments can move administration resources individually and keep files, vector stores, file attachments, and Batch API jobs with mkdev. The [migration guide](docs/guides/migrate-to-official.md) walks through a project handoff and explains how to preserve role assignments, rate limits, and service-account credentials.

If you depend on a mkdev-only resource or would like to help maintain it, describe your workflow in a [GitHub issue](https://github.com/mkdev-me/terraform-provider-openai/issues).

## Resource management

- **Files** – Upload files for retrieval and batch input.
- **Vector stores** – Manage a store, attach files, and track file batches.
- **Batch jobs** – Submit batches against an uploaded input file.

The [resource catalog](docs/resources/) also documents the existing administration and model API resources.

## Requirements

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- [Go](https://golang.org/doc/install) >= 1.21 (for development)
- OpenAI API Key

## Installation

### Installing the mkdev provider

```hcl
terraform {
  required_providers {
    openai = {
      source  = "mkdev-me/openai"
      version = "~> 2.3.0"
    }
  }
}

provider "openai" {
  api_key = var.openai_api_key
}
```

### Manual Installation

For development or if you need the latest unreleased version:

```bash
# Clone the repository
git clone https://github.com/mkdev-me/terraform-provider-openai.git
cd terraform-provider-openai

# Build and install in one command
make install
```

## Development

For provider developers, this repository includes a comprehensive Makefile with targets for building, testing, and managing the provider.

### Quick Start for Developers

```bash
# Clone and setup
git clone https://github.com/mkdev-me/terraform-provider-openai.git
cd terraform-provider-openai

# Install dependencies and build
make install

# or make install-dev, to avoid conflicts with published version

# Run tests
make test
```

### Available Make Targets

#### Building and Installing
```bash
# Build the provider binary
make build

# Build and install the provider locally for testing
make install

# Build for multiple platforms (creates ./bin/ directory with cross-compiled binaries)
make release

# Clean up built binaries and temporary files
make clean
```

#### Code Quality
```bash
# Format Go code
make fmt

# Run linting checks
make lint

# Run unit tests with coverage
make test

# Run acceptance tests (requires valid OpenAI API keys)
make testacc
```

#### Testing with Examples

To test the provider with specific examples, navigate to the example directories:

```bash
# Test a specific example
cd examples/chat_completion
terraform init
terraform plan
terraform apply
```

#### Development Workflow

```bash
# 1. Make your changes to the provider code
# 2. Format and test your code
make fmt lint test

# 3. Run acceptance tests (optional, requires API keys)
make testacc

# 4. Clean up when done
make clean
```

#### Environment Variables for Testing

Set these environment variables for testing:

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_ADMIN_KEY="your-admin-key"  # For admin operations
export OPENAI_ORGANIZATION="your-org-id"  # Optional
```

#### Documentation

Make sure to run `tfplugindocs` if resources are updated.

## Releasing

The release process is automated using [Release Drafter](https://github.com/release-drafter/release-drafter) and GitHub Actions.

### Automated Release Notes
A draft release is automatically created and updated as Pull Requests are merged. The changelog is categorized based on PR labels:
- `feature`, `feat` -> 🚀 Features
- `fix`, `bug` -> 🐛 Bug Fixes
- `chore`, `docs`, `refactor`, `style`, `test` -> 🧰 Maintenance

### Cutting a New Release
To publish a new release:

1. Go to **Actions** -> **Bump Version**.
2. Click **Run workflow**.
3. This will:
    - Calculate the next semantic version based on the labels of merged PRs since the last release.
    - Create and push a new git tag.
    - Trigger the official Release workflow which builds binaries and publishes them.

## Testing

### Environment Setup

Set the required environment variables:

```bash
# Option 1: Export directly
export OPENAI_API_KEY="sk-proj-..."
export OPENAI_ADMIN_KEY="sk-admin-..."  # Required for organization resources

# Option 2: Use a .env file
cat > .env << EOF
OPENAI_API_KEY=sk-proj-...
OPENAI_ADMIN_KEY=sk-admin-...
EOF
source .env
```

### Testing Examples

Use the test script in `testing/`:

```bash
# Quick verification test
./testing/test_examples.sh quick

# Test all examples (plan only)
./testing/test_examples.sh plan

# Test a specific example (plan only)
./testing/test_examples.sh plan image

# Test with real resources (apply + destroy)
./testing/test_examples.sh apply chat_completion

# Test all examples with apply (WARNING: creates resources!)
./testing/test_examples.sh apply

# Clean up all terraform files
./testing/test_examples.sh cleanup
```

### Manual Testing

You can also test examples directly:

```bash
cd examples/chat_completion
terraform init
terraform plan
terraform apply
terraform destroy
```

## Basic Usage

```hcl
terraform {
  required_providers {
    openai = {
      source  = "mkdev-me/openai"
      version = "~> 2.3.0"
    }
  }
}

provider "openai" {
  # Reads the project API key from OPENAI_API_KEY.
}

resource "openai_file" "batch_input" {
  file    = "${path.module}/requests.jsonl"
  purpose = "batch"
}
```

Supply a Batch API input file at `requests.jsonl` before applying. See the [resource catalog](docs/resources/) and [data source catalog](docs/data-sources/) for the full mkdev schemas.

## Authentication and API Key Requirements

The OpenAI Terraform Provider requires different types of API keys depending on the resources you're managing. Here's a breakdown of which resources require which types of keys:

### Admin API Key vs. Project API Key

| Key Type | Description | Environment Variable | Provider Configuration |
|----------|-------------|----------------------|------------------------|
| **Admin API Key** | Organization-level key with administrative permissions | `OPENAI_ADMIN_KEY` | `admin_key = var.openai_admin_key` |
| **Project API Key** | Limited to specific project operations | `OPENAI_API_KEY` | `api_key = var.openai_api_key` |

### Resources Requiring Admin API Key

These resources and data sources require organization admin permissions:

| Resource/Data Source | Description | 
|----------------------|-------------|
| `openai_project` | Create and manage OpenAI projects |
| `openai_projects` | List all projects in an organization |
| `openai_organization_user` | Retrieve organization user information |
| `openai_organization_users` | List all organization users |
| `openai_project_user` | Manage user access to projects |
| `openai_project_users` | List users in a project |
| `openai_invite` | Create and manage organization invites |
| `openai_invites` | List all organization invites |
| `openai_rate_limit` | Manage rate limits for models in projects |

### Resources That Work with Project API Key

These resources and data sources can be used with project-scoped API keys:

| Resource/Data Source | Description |
|----------------------|-------------|
| `openai_chat_completion` | Generate chat completions |
| `openai_file` | Upload and manage files |
| `openai_image_generation` | Generate images with DALL-E |
| `openai_embedding` | Create text embeddings |
| `openai_model_response` | Generate text with models |
| `openai_fine_tuning_job` | Create fine-tuning jobs |

### Using the Correct Keys

For proper operation:

1. **Provider Configuration**: Set both keys in the provider block when working with mixed resources:
   ```hcl
   provider "openai" {
     api_key   = var.openai_project_api_key
     admin_key = var.openai_admin_key
   }
   ```

2. **Resource-Specific Keys**: Override the key for specific resources:
   ```hcl
   resource "openai_rate_limit" "example" {
     project_id = "proj_abc123"
     model      = "gpt-4"
     # Rate limits always require an admin key with appropriate permissions
     api_key    = var.openai_admin_key
   }
   ```

3. **Data Source Configuration**: Similar to resources, you can specify which key to use:
   ```hcl
   data "openai_projects" "all" {
     api_key = var.openai_admin_key
   }
   ```

4. **Priority Rules**: When both keys are provided, the provider uses:
   - Admin key for administrative operations (projects, users, etc.)
   - Project key for model usage operations (completions, embeddings, etc.)
   - Resource-specific `api_key` parameter overrides the provider defaults

By using the correct key for each operation, you ensure proper permissions while maintaining security best practices.

## Modules

Reusable modules are available for common patterns:

- [upload](modules/upload/): Upload and import files
- [files](modules/files/): Comprehensive file management
- [fine_tuning](modules/fine_tuning/): Create fine-tuning jobs
- [chat_completion](modules/chat_completion/): Generate chat completions
- [model_response](modules/model_response/): Generate text with comprehensive token usage statistics
- [audio](modules/audio/): Process audio files
- [and many more](modules/)

## Examples

The [examples](examples/) directory contains working examples for all features.

## Initial Setup Recommendations

For initial setup, it's recommended to:

1. Create a `.env` file to store your keys:
   ```
   OPENAI_API_KEY=sk-proj-xxxx
   OPENAI_ADMIN_KEY=sk-xxxx
   OPENAI_ORGANIZATION=org-xxxx
   ```

2. Source the file before running Terraform:
   ```bash
   source .env
   terraform apply
   ```

3. Or use a terraform.tfvars file and explicitly configure the provider:
   ```hcl
   # In provider block
   provider "openai" {
     api_key         = var.openai_api_key
     admin_key       = var.openai_admin_key  # For admin operations
     organization = var.openai_org_id     # Optional
   }
   ```

## API Key Troubleshooting

If you encounter API key issues:
- Check that the Terraform runner receives the required environment variables
- Explicitly set keys in provider configuration instead of using environment variables
- For resource-specific keys, use the `api_key` parameter on supported resources
- See [Troubleshooting Guide](docs/TROUBLESHOOTING.md#api-key-configuration-and-troubleshooting) for more details

## Documentation

### Getting Started
- [Installation](#installation): Setup instructions
- [Basic Usage](#basic-usage): Quick start guide
- [Examples](examples/): Complete working examples for all features

### Reference Documentation
- [Terraform Registry Documentation](https://registry.terraform.io/providers/mkdev-me/openai/latest/docs): Official provider documentation
- [Resources](docs/resources/): Comprehensive resource documentation
- [Data Sources](docs/data-sources/): Data source documentation
- [Modules](modules/): Reusable Terraform modules

### Guides and Support
- [Authentication Guide](#authentication-and-api-key-requirements): API key setup and requirements
- [Testing Guide](#testing): How to test the provider
- [Development Guide](#development): For contributors
- [Troubleshooting](docs/TROUBLESHOOTING.md): Common issues and solutions

## Contributing

For critical fixes, include the affected provider version, a minimal configuration, and the expected behavior. See [Development](#development) for local setup.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For bug reports, maintenance questions, and existing usage examples:
- [GitHub Issues](https://github.com/mkdev-me/terraform-provider-openai/issues)
- [Documentation](docs/)
- [Examples](examples/)

