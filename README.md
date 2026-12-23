# GitHub Workflows

Reusable GitHub Actions workflows for PHP projects with Docker and package release support.

## Available Workflows

- **[Lint](#lint-workflow)** - Code quality checks with PHPCodeSniffer and PHPStan
- **[Test](#test-workflow)** - Run PHPUnit tests
- **[Build and Push](#build-and-push-workflow)** - Build and push Docker images to any registry
- **[Deploy to Docker Swarm](#deploy-to-docker-swarm-workflow)** - Deploy applications to Docker Swarm via SSH
- **[Deploy Laravel to Docker Swarm](#deploy-laravel-to-docker-swarm-workflow)** - Deploy Laravel applications with migrations to Docker Swarm
- **[Release](#release-workflows)** - Automated versioning and Docker image retagging
- **[Release Package](#release-package-workflow)** - Automated versioning for Composer packages (no Docker)
- **[Retag Images](#retag-images-workflow)** - Retag existing Docker images with version numbers

## Quick Start

To use these workflows in your repository, reference them in your `.github/workflows/` directory:

```yaml
jobs:
  lint:
    uses: patrikjak/workflows/.github/workflows/lint.yml@main
```

See the [examples/](./examples) directory for complete usage examples.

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

Runs PHPUnit tests. Optionally provisions a database service container for tests that need a
real database instead of sqlite.

### Usage

```yaml
name: Run Tests
on: [push, pull_request]

jobs:
  test:
    uses: patrikjak/workflows/.github/workflows/test.yml@main
    with:
      php-version: '8.4'      # Optional, defaults to 8.4
      database: 'postgres'    # Optional; 'mariadb', 'postgres' or '' (default, no database service)
    secrets:
      composer_auth_token: ${{ secrets.COMPOSER_AUTH_TOKEN }}  # Optional
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `php-version` | No | `8.4` | PHP version to use for testing |
| `codecov-slug` | No | `''` | `owner/repo` slug. When set, collects coverage and uploads it to Codecov. Without it tests run without coverage, which is faster |
| `database` | No | `''` | Database service to provision: `''` (none), `mariadb` or `postgres` |
| `database-version` | No | `11` (MariaDB), `17` (PostgreSQL) | Image tag for the database service, e.g. `17-alpine` |
| `database-name` | No | `testing` | Name, user and password of the test database |
| `database-host` | No | `127.0.0.1` | Host your tests connect to. Any other name is mapped to the database service |

With `database` set, the workflow starts the service on its default port (3306 or 5432), installs
the matching PHP extensions and exports `DB_HOST` and `DB_PORT` to the tests. Set the rest of the
`DB_*` values (connection, database, username, password) in your `phpunit.xml` to match.

If your `phpunit.xml` forces its own host or database name, pass the same values:

```yaml
with:
  database: 'postgres'
  database-name: 'myapp_test'
  database-host: 'myapp-test-db'
```

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `composer_auth_token` | No | GitHub personal access token for private Composer packages. Configures `github-oauth.github.com` authentication |
| `codecov-token` | No | Codecov upload token, used when `codecov-slug` is set |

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

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `images` | Yes | - | JSON array of image configurations. Each object must have `name` and `dockerfile` fields |
| `platforms` | No | `linux/amd64,linux/arm64` | Comma-separated platforms to build |
| `cache` | No | `true` | Reuse unchanged layers from earlier builds |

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

By default, images are built for `linux/amd64` and `linux/arm64`. The runner is amd64, so arm64 is emulated and slow. If your servers are amd64 only, set `platforms: 'linux/amd64'`.

When you need both, build assets that do not depend on the architecture (e.g., `npm run build`) without emulation:

```dockerfile
FROM --platform=$BUILDPLATFORM node:24-alpine AS node-builder
```

### Layer Caching

Layers are cached in the GitHub Actions cache, separately for each image. Base images are still checked for updates on every build, but a cached `RUN apt-get update` or `apk add` is not repeated until something above it changes. Set `cache: false` for a completely fresh build.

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

## Deploy to Docker Swarm Workflow

Deploys applications to a remote VPS running Docker Swarm via SSH. Use this for non-Laravel applications like Caddy, Registry, or other Docker services.

### Usage

```yaml
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: patrikjak/workflows/.github/workflows/deploy-docker-swarm.yml@main
    with:
      service_directory: 'caddy'
      stack_name: 'caddy'
    secrets:
      vps_ssh_key: ${{ secrets.VPS_SSH_KEY }}
      vps_host: ${{ secrets.VPS_HOST }}
      vps_user: ${{ secrets.VPS_USER }}
      vps_known_hosts: ${{ secrets.VPS_KNOWN_HOSTS }}
```

### With Pre-Deployment Script

```yaml
jobs:
  deploy:
    uses: patrikjak/workflows/.github/workflows/deploy-docker-swarm.yml@main
    with:
      service_directory: 'registry'
      stack_name: 'registry'
      pre_deployment_script: |
        mkdir -p /opt/infrastructure/registry/auth
        docker network inspect web > /dev/null 2>&1 || docker network create --driver overlay web
    secrets:
      vps_ssh_key: ${{ secrets.VPS_SSH_KEY }}
      vps_host: ${{ secrets.VPS_HOST }}
      vps_user: ${{ secrets.VPS_USER }}
      vps_known_hosts: ${{ secrets.VPS_KNOWN_HOSTS }}
```

`secrets` cannot be used in `pre_deployment_script`: GitHub does not allow the `secrets` context in `with`.

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `service_directory` | Yes | - | Directory name of the service to deploy |
| `stack_name` | Yes | - | Docker stack name used in `docker stack deploy` |
| `deployment_path` | No | `/opt/infrastructure` | Path on VPS where the project is located |
| `docker_compose_file` | No | `docker-compose.yml` | Docker compose file name |
| `pre_deployment_script` | No | - | Optional bash script to run before deployment |
| `verify_service_filter` | No | All services in the stack | Service name filter for deployment verification |
| `verify_timeout` | No | `300` | Seconds to wait for the verified services to be up to date and running |
| `image_tag` | No | `IMAGE_TAG` from `.env`, then `latest` | Image tag to deploy, available as `${IMAGE_TAG}` in the compose file. Overrides `.env` |
| `images_to_pull` | No | - | Comma-separated images to pull before deploying, `${IMAGE_TAG}` is replaced |
| `pull_compose` | No | `false` | Run `git pull origin main` in `deployment_path` before deploying |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `vps_ssh_key` | Yes | SSH private key for VPS authentication (ED25519 format recommended) |
| `vps_host` | Yes | VPS hostname or IP address |
| `vps_user` | Yes | SSH username for VPS connection |
| `vps_known_hosts` | No, but recommended | `known_hosts` entry of the VPS, see [Verifying the VPS identity](#verifying-the-vps-identity) |
| `registry_url` | No | Registry to log in to on the VPS, needed when `images_to_pull` uses a private registry |
| `registry_username` | No | Registry username |
| `registry_password` | No | Registry password or token |

### Verifying the VPS Identity

Without `vps_known_hosts`, the deploy trusts whatever server answers at `vps_host` and prints a warning. To verify the server instead, get its host key from a computer that already connects to it safely:

```bash
ssh-keygen -F your-vps-host
```

Save the key line (without the `#` comment) as a secret, for example `VPS_KNOWN_HOSTS`, and pass it as `vps_known_hosts`. The host in that line must match `vps_host`. If the server's key changes, deploys fail until you update the secret.

### Example

See [examples/deploy-docker-swarm-example.yml](./examples/deploy-docker-swarm-example.yml)

---

## Deploy Laravel to Docker Swarm Workflow

Deploys Laravel applications to a remote VPS running Docker Swarm via SSH with automatic database migrations and health checks.

### Usage

```yaml
name: Deploy Laravel App
on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: patrikjak/workflows/.github/workflows/deploy-laravel-docker-swarm.yml@main
    with:
      service_directory: 'my-laravel-app'
      stack_name: 'my-app'
      migration_container_filter: 'my-app_web'
      database_service_filter: 'my-app_db'
    secrets:
      vps_ssh_key: ${{ secrets.VPS_SSH_KEY }}
      vps_host: ${{ secrets.VPS_HOST }}
      vps_user: ${{ secrets.VPS_USER }}
      vps_known_hosts: ${{ secrets.VPS_KNOWN_HOSTS }}
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `service_directory` | Yes | - | Directory name of the Laravel service to deploy |
| `stack_name` | Yes | - | Docker stack name used in `docker stack deploy` |
| `migration_container_filter` | Yes | - | Container name filter for running migrations (e.g., `my-app_web`) |
| `database_service_filter` | Yes | - | Database service filter for health check (e.g., `my-app_db`) |
| `deployment_path` | No | `/opt/infrastructure` | Path on VPS where the project is located |
| `docker_compose_file` | No | `docker-compose.yml` | Docker compose file name |
| `pre_deployment_script` | No | - | Optional bash script to run before deployment |
| `verify_service_filter` | No | All services in the stack | Service name filter for deployment verification |
| `verify_timeout` | No | `300` | Seconds to wait for the verified services to be up to date and running |
| `image_tag` | No | `IMAGE_TAG` from `.env`, then `latest` | Image tag to deploy, available as `${IMAGE_TAG}` in the compose file. Overrides `.env` |
| `images_to_pull` | No | - | Comma-separated images to pull before deploying, `${IMAGE_TAG}` is replaced |
| `pull_compose` | No | `false` | Run `git pull origin main` in `deployment_path` before deploying |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `vps_ssh_key` | Yes | SSH private key for VPS authentication (ED25519 format recommended) |
| `vps_host` | Yes | VPS hostname or IP address |
| `vps_user` | Yes | SSH username for VPS connection |
| `vps_known_hosts` | No, but recommended | `known_hosts` entry of the VPS, see [Verifying the VPS identity](#verifying-the-vps-identity) |
| `registry_url` | No | Registry to log in to on the VPS, needed when `images_to_pull` uses a private registry |
| `registry_username` | No | Registry username |
| `registry_password` | No | Registry password or token |

Deploys of the same stack run one at a time. GitHub keeps only the newest waiting deploy and cancels older waiting ones.

### Deployment Process

The workflow performs the following steps:

1. **Setup SSH** - Configures SSH authentication with the VPS
2. **Pre-deployment Script** (optional) - Runs custom bash commands before deployment
3. **Pull Images** (optional) - Logs in to the registry and pulls `images_to_pull`
4. **Deploy** - Deploys the stack to Docker Swarm, after a `git pull` when `pull_compose` is set
5. **Wait for Database** - Waits for the database service to be running
6. **Run Laravel Migrations** - Runs `migrate --force` in a container with the newly deployed image. A failed migration fails the job
7. **Verify** - Waits until all services are updated and running. Fails when an update is paused, rolled back or does not finish within `verify_timeout`

One-shot services that exit on purpose never count as running. Deploy them as Swarm jobs (`mode: replicated-job`), or leave them out with `verify_service_filter`.

### Prerequisites

**On Your VPS:**
- Docker Swarm must be initialized
- Repository must be cloned at the deployment path (default: `/opt/infrastructure`)
- SSH access configured for the specified user
- `.env` file present in the service directory

**In Your Repository:**
- Configure repository secrets for SSH authentication
- Service must have a `docker-compose.yml` file

### Example

See [examples/deploy-laravel-docker-swarm-example.yml](./examples/deploy-laravel-docker-swarm-example.yml)

---

## Release Workflows

Automated semantic versioning workflows that create git tags and automatically retag Docker images with version numbers.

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
          - patch
          - minor
          - major

jobs:
  release:
    uses: patrikjak/workflows/.github/workflows/release-images.yml@main
    with:
      release_type: ${{ inputs.release_type }}
      images: '[{"name":"myorg/myapp"},{"name":"myorg/myapp-worker"}]'
    permissions:
      contents: write
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

`release-major.yml`, `release-minor.yml` and `release-patch.yml` still work. They call `release-images.yml` with a fixed `release_type` and take the same `images` and secrets.

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `release_type` | Yes | `major` (v1.2.3 → v2.0.0), `minor` (v1.2.3 → v1.3.0) or `patch` (v1.2.3 → v1.2.4) |
| `images` | Yes | JSON array of image configurations. Each object must have a `name` field |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `registry_url` | No | Docker registry URL (can be optional if using default) |
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or token |

### What It Does

The workflow runs three jobs:

1. **Prepare** - Calculates the next version from the latest tag (or `v0.0.0`) and checks that every image exists with the tag of the released commit (`sha-<full-commit-sha>`)
2. **Retag Images** - Adds the version tags to those images in the registry, for all architectures:
   - Full version: `1.2.3`
   - Major version: `1`
   - Minor version: `1.2`
   - Latest stable: `latest-stable`
3. **Create Tag** - Creates and pushes the git tag

The git tag comes last, so a failed release can simply be run again and gets the same version.

### Prerequisites

- Docker images must already be built and pushed with SHA tags before running the release workflow
- Images should be tagged in format: `sha-<full-commit-sha>`
- The build-and-push workflow automatically creates these SHA tags

### Outputs

| Output | Description |
|--------|-------------|
| `version` | New version tag (e.g., `v1.2.3`) |
| `previous_version` | Previous version tag |

### Example

See [examples/release-images-example.yml](./examples/release-images-example.yml)

### Version Tag Format

All release workflows use semantic versioning with a `v` prefix:
- Major: `v2.0.0`
- Minor: `v1.3.0`
- Patch: `v1.2.4`

---

## Release Package Workflow

Automated semantic versioning for Composer packages and other non-Docker projects. Creates git tags and publishes GitHub Releases with auto-generated release notes.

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
          - patch
          - minor
          - major

jobs:
  release:
    uses: patrikjak/workflows/.github/workflows/release-package.yml@main
    with:
      release_type: ${{ inputs.release_type }}
    permissions:
      contents: write
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `release_type` | Yes | - | Release type: `major`, `minor`, or `patch` |

### Outputs

| Output | Description |
|--------|-------------|
| `version` | New version tag (e.g., `v1.2.3`) |
| `previous_version` | Previous version tag |

### Permissions

The calling workflow must grant `contents: write` permission for creating tags and releases.

### What It Does

1. **Get Latest Tag** - Finds the most recent git tag (or starts at `v0.0.0`)
2. **Calculate Version** - Increments major, minor, or patch based on input
3. **Create Tag** - Creates and pushes the new version tag
4. **GitHub Release** - Creates a release with auto-generated release notes from commits

### Version Tag Format

All releases use semantic versioning with a `v` prefix:
- Major: `v2.0.0`
- Minor: `v1.3.0`
- Patch: `v1.2.4`

### Prerequisites

- The repository must have `contents: write` permission granted to the workflow

### Example

See [examples/release-package-example.yml](./examples/release-package-example.yml)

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
      version: '1.2.3'
    secrets:
      registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
      registry_username: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      registry_password: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

### Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `images` | Yes | JSON array of image configurations. Each object must have a `name` field |
| `version` | Yes | Version without the `v` prefix (e.g., `1.2.3`) |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `registry_url` | Yes | Docker registry URL |
| `registry_username` | Yes | Registry username |
| `registry_password` | Yes | Registry password or token |

### How It Works

1. Finds each image by the SHA tag of the current commit
2. Adds the full, major, minor and `latest-stable` tags to it directly in the registry, keeping all architectures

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

### Using a major version (recommended)

`v1` always points to the latest `v1.x.x` release, so you get fixes but no breaking changes.

```yaml
uses: patrikjak/workflows/.github/workflows/lint.yml@v1
```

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

## Releasing This Repository

Run the **Release** workflow from the Actions tab on `main` and choose `patch`, `minor` or `major`. It creates the version tag and the GitHub release, then moves the major tag (e.g., `v1`) to it. The first release should be `major`, which creates `v1.0.0`.
