# GitHub Workflows

Reusable GitHub Actions workflows for PHP projects with Docker support.

## Available Workflows

- **[Lint](#lint-workflow)** - Code quality checks with PHPCodeSniffer and PHPStan
- **[Test](#test-workflow)** - Run PHPUnit tests
- **[Build and Push](#build-and-push-workflow)** - Build and push Docker images to any registry
- **[Release](#release-workflows)** - Automated versioning and Docker image retagging
- **[Retag Images](#retag-images-workflow)** - Retag existing Docker images with version numbers

## Quick Start

To use these workflows in your repository, reference them in your `.github/workflows/` directory:

```yaml
jobs:
  lint:
    uses: patrikjak/workflows/.github/workflows/lint.yml@main
```

See the [examples/](./examples/) directory for complete usage examples.

---

## Lint Workflow

Runs PHP code linting using PHPCodeSniffer and PHPStan.

### Usage

```yaml
name: Lint Code
on: [push, pull_request]

jobs:
  lint:
    uses: patrikjak/workflows/.github/workflows/lint.yml@main
    with:
      php-version: '8.4'  # Optional, defaults to 8.4
    secrets:
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}  # Optional
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `php-version` | No | `8.4` | PHP version to use for linting |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `composer_auth_token` | No | GitHub personal access token for private Composer packages. Configures `github-oauth.github.com` authentication |

### Prerequisites

Your repository must have:
- `composer.json` with `phpcs` and `phpstan` dependencies
- `ruleset.xml` in the root for PHPCodeSniffer rules
- `phpstan.neon` (if using PHPStan custom configuration)

### Example

See [examples/lint-example.yml](./examples/lint-example.yml)

---

## Test Workflow

Runs PHPUnit tests.

### Usage

```yaml
name: Run Tests
on: [push, pull_request]

jobs:
  test:
    uses: patrikjak/workflows/.github/workflows/test.yml@main
    with:
      php-version: '8.4'  # Optional, defaults to 8.4
    secrets:
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}  # Optional
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `php-version` | No | `8.4` | PHP version to use for testing |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `composer_auth_token` | No | GitHub personal access token for private Composer packages. Configures `github-oauth.github.com` authentication |

### Prerequisites

Your repository must have:
- `composer.json` with PHPUnit dependency
- `phpunit.xml` configuration file in the root

### Example

See [examples/test-example.yml](./examples/test-example.yml)

---

## Build and Push Workflow

Builds and pushes Docker images to a container registry with multi-architecture support.

### Usage

```yaml
name: Build Docker Images
on:
  push:
    branches: [main]

jobs:
  docker:
    uses: patrikjak/workflows/.github/workflows/build-and-push.yml@main
    with:
      images: |
        [
          {
            "name": "myorg/myapp",
            "dockerfile": "./Dockerfile"
          },
          {
            "name": "myorg/myapp-worker",
            "dockerfile": "./docker/Dockerfile.worker"
          }
        ]
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `images` | Yes | JSON array of image configurations. Each object must have `name` and `dockerfile` fields |

### Secrets

| Secret | Required | Description | Example |
|--------|----------|-------------|---------|
| `registry_url` | Yes | Docker registry URL | `docker.io`, `ghcr.io` |
| `registry_username` | Yes | Registry username | `myusername` |
| `registry_password` | Yes | Registry password or token | `***` |
| `composer_auth_token` | No | GitHub personal access token for private Composer packages during build | `***` |

### Image Configuration

Each image in the `images` array must include:
- `name`: Image name without registry URL (e.g., `myorg/myapp`)
- `dockerfile`: Path to Dockerfile relative to repository root (e.g., `./Dockerfile`)

### Automatic Tagging

Images are automatically tagged with:
- **Branch name**: `main`, `develop`, etc.
- **Git SHA**: Full commit SHA (e.g., `sha-abc123...`)
- **Latest**: Only applied to the default branch

### Multi-Architecture Support

Images are built for:
- `linux/amd64`
- `linux/arm64`

### Prerequisites

- Dockerfiles must exist at the specified paths
- Configure repository secrets for registry authentication

### Using Composer Authentication in Dockerfiles

If your application requires private Composer packages, you need to:

1. **Pass the secret when calling the workflow:**
```yaml
secrets:
  composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}
```

2. **Add to your Dockerfile:**
```dockerfile
# Use Docker secrets to securely access the token during composer install
RUN --mount=type=secret,id=COMPOSER_AUTH_TOKEN \
    composer config --auth github-oauth.github.com "$(cat /run/secrets/COMPOSER_AUTH_TOKEN)"; \
    composer install --no-dev --optimize-autoloader
```

The secret `COMPOSER_AUTH_TOKEN` is automatically mounted to all Docker builds when you provide the secret. This approach is more secure than build args as the token is not exposed in build logs or image history.

### Example

See [examples/build-and-push-example.yml](./examples/build-and-push-example.yml)

---

## Release Workflows

Automated semantic versioning workflows that create git tags and automatically retag Docker images with version numbers.

Available release types:
- **release-major.yml** - Bump major version (e.g., v1.2.3 → v2.0.0)
- **release-minor.yml** - Bump minor version (e.g., v1.2.3 → v1.3.0)
- **release-patch.yml** - Bump patch version (e.g., v1.2.3 → v1.2.4)

### Usage

```yaml
name: Release
on:
  workflow_dispatch:
    inputs:
      release_type:
        description: 'Release type'
        required: true
        type: choice
        options:
          - major
          - minor
          - patch

jobs:
  release:
    uses: patrikjak/workflows/.github/workflows/release-${{ inputs.release_type }}.yml@main
    with:
      images: '[{"name":"myorg/myapp"},{"name":"myorg/myapp-worker"}]'
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `images` | Yes | JSON array of image configurations. Each object must have a `name` field |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `registry_url` | No | Docker registry URL (can be optional if using default) |
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or token |

### What It Does

Each release workflow performs two jobs automatically:

1. **Create Tag** - Calculates the next version and creates a git tag
   - Gets the latest tag (or starts at v0.0.0)
   - Increments the appropriate version number
   - Creates and pushes the new tag to the repository

2. **Retag Images** - Pulls existing Docker images by SHA and retags them with version numbers
   - Pulls images tagged with the commit SHA (e.g., `sha-abc123...`)
   - Retags with version numbers:
     - Full version: `1.2.3`
     - Major version: `1`
     - Minor version: `1.2`
     - Latest stable: `latest-stable`
   - Pushes all version tags to the registry

### Prerequisites

- Docker images must already be built and pushed with SHA tags before running the release workflow
- Images should be tagged in format: `sha-<full-commit-sha>`
- The build-and-push workflow automatically creates these SHA tags

### Version Tag Format

All release workflows use semantic versioning with a `v` prefix:
- Major: `v2.0.0`
- Minor: `v1.3.0`
- Patch: `v1.2.4`

---

## Retag Images Workflow

Low-level workflow for retagging existing Docker images with version numbers. This is automatically called by the release workflows, but can also be used independently.

### Usage

```yaml
jobs:
  retag:
    uses: patrikjak/workflows/.github/workflows/retag-images.yml@main
    with:
      images: '[{"name":"myorg/myapp"}]'
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `images` | Yes | JSON array of image configurations. Each object must have a `name` field |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `registry_url` | Yes | Docker registry URL |
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or token |

### How It Works

1. Pulls existing images by their SHA tag from the current commit
2. Extracts version from the git tag (expects workflow to be triggered from a tag event)
3. Creates multiple version tags and pushes them to the registry

---

## Complete CI/CD Pipeline Example

Combine all workflows for a full pipeline:

```yaml
name: CI/CD Pipeline
on: [push, pull_request]

jobs:
  lint:
    uses: patrikjak/workflows/.github/workflows/lint.yml@main
    secrets:
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}

  test:
    uses: patrikjak/workflows/.github/workflows/test.yml@main
    secrets:
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}
    needs: lint

  docker:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: patrikjak/workflows/.github/workflows/build-and-push.yml@main
    with:
      images: '[{"name":"myorg/myapp","dockerfile":"./Dockerfile"}]'
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}
    needs: test
```

See [examples/complete-ci-pipeline-example.yml](./examples/complete-ci-pipeline-example.yml) for a complete example.

---

## Version Pinning

### Using a specific version

```yaml
uses: patrikjak/workflows/.github/workflows/lint.yml@v1.0.0
```

### Using a branch

```yaml
uses: patrikjak/workflows/.github/workflows/lint.yml@main
```

### Using a commit SHA (most secure)

```yaml
uses: patrikjak/workflows/.github/workflows/lint.yml@abc123...
```