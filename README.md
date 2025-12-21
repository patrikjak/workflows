# GitHub Workflows

Reusable GitHub Actions workflows for PHP projects with Docker support.

## Available Workflows

- **[Lint](#lint-workflow)** - Code quality checks with PHPCodeSniffer and PHPStan
- **[Test](#test-workflow)** - Run PHPUnit tests
- **[Build and Push](#build-and-push-workflow)** - Build and push Docker images to any registry

## Quick Start

To use these workflows in your repository, reference them in your `.github/workflows/` directory:

```yaml
jobs:
  lint:
    uses: patrikjakab/workflows/.github/workflows/lint.yml@main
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
    uses: patrikjakab/workflows/.github/workflows/lint.yml@main
    with:
      php-version: '8.4'  # Optional, defaults to 8.4
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `php-version` | No | `8.4` | PHP version to use for linting |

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
    uses: patrikjakab/workflows/.github/workflows/test.yml@main
    with:
      php-version: '8.4'  # Optional, defaults to 8.4
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `php-version` | No | `8.4` | PHP version to use for testing |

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
    uses: patrikjakab/workflows/.github/workflows/build-and-push.yml@main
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

### Example

See [examples/build-and-push-example.yml](./examples/build-and-push-example.yml)

---

## Complete CI/CD Pipeline Example

Combine all workflows for a full pipeline:

```yaml
name: CI/CD Pipeline
on: [push, pull_request]

jobs:
  lint:
    uses: patrikjakab/workflows/.github/workflows/lint.yml@main

  test:
    uses: patrikjakab/workflows/.github/workflows/test.yml@main
    needs: lint

  docker:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: patrikjakab/workflows/.github/workflows/build-and-push.yml@main
    with:
      images: '[{"name":"myorg/myapp","dockerfile":"./Dockerfile"}]'
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
    needs: test
```

See [examples/complete-ci-pipeline-example.yml](./examples/complete-ci-pipeline-example.yml) for a complete example.

---

## Version Pinning

### Using a specific version

```yaml
uses: patrikjakab/workflows/.github/workflows/lint.yml@v1.0.0
```

### Using a branch

```yaml
uses: patrikjakab/workflows/.github/workflows/lint.yml@main
```

### Using a commit SHA (most secure)

```yaml
uses: patrikjakab/workflows/.github/workflows/lint.yml@abc123...
```