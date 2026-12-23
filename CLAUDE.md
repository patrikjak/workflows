# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains reusable GitHub Actions workflows for PHP projects with Docker support. The workflows are designed to be called from other repositories using the `workflow_call` event.

## Architecture

### Workflow Structure

The repository contains the following reusable workflows in `.github/workflows/`:

**This repository only** (not reusable): `ci.yml` runs actionlint on workflows and examples, `release.yml` releases this repository and moves the major tag (`v1`).

**Core Workflows:**
1. **lint.yml** - PHP code linting (PHPCodeSniffer + PHPStan)
2. **test.yml** - PHPUnit testing
3. **build-and-push.yml** - Multi-architecture Docker image building and registry pushing
4. **deploy-docker-swarm.yml** - Deploy non-Laravel applications to Docker Swarm via SSH
5. **deploy-laravel-docker-swarm.yml** - Deploy Laravel applications to Docker Swarm via SSH with migrations

**Release Workflows:**
6. **release-images.yml** - Creates a version tag (`release_type`: major, minor, patch) and retags Docker images
7. **release-major.yml**, **release-minor.yml**, **release-patch.yml** - Thin wrappers around release-images.yml, kept for existing callers
8. **release-package.yml** - Creates a version tag and GitHub release for packages without images
9. **retag-images.yml** - Low-level workflow for retagging existing Docker images

All other workflows are **reusable workflows** that use `workflow_call` as their trigger, not standalone workflows.

### Key Design Patterns

**Matrix Strategy for Multi-Image Builds**: The `build-and-push.yml` workflow uses a GitHub Actions matrix strategy to build multiple Docker images from a single JSON input array. Each image object must have `name` and `dockerfile` fields.

**Automatic Tagging**: Docker images are tagged with:
- Branch name (e.g., `main`, `develop`)
- Full Git SHA (e.g., `sha-abc123...`)
- `latest` (only on default branch)

**Multi-Architecture Support**: Docker images are built for `linux/amd64` and `linux/arm64` by default (`platforms` input) using QEMU and Docker Buildx. Layers are cached per image in the GitHub Actions cache (`cache` input).

**Test Database**: test.yml has one job with a MariaDB and a PostgreSQL service. The service that is not needed gets an empty image, which GitHub does not start. `DB_HOST`/`DB_PORT` are only exported when `database` is set, because an empty value would override the caller's `phpunit.xml`. Coverage is only collected with `codecov-slug`.

**Release Workflow Pattern**: release-images.yml follows a three-job pattern:
1. **prepare job** - Calculates the next version (v1.2.3) and checks that all images exist for the commit
2. **retag-images job** - Calls retag-images.yml to add version tags to the existing SHA-tagged images
3. **create-tag job** - Creates and pushes the git tag. Must stay last, so a failed release leaves no tag behind

Callers pass `images` with trailing commas, which `fromJSON()` accepts and `jq` does not. Normalize with `toJSON(fromJSON(inputs.images))` before using `jq`.

**Semantic Versioning**: All release workflows use semantic versioning with `v` prefix:
- Major: Increments first number, resets others (v1.2.3 → v2.0.0)
- Minor: Increments second number, resets patch (v1.2.3 → v1.3.0)
- Patch: Increments third number (v1.2.3 → v1.2.4)

**Image Retagging**: The retag-images.yml workflow:
- Expects images to already exist with SHA tags (sha-abc123...)
- Takes the version from the `version` input
- Copies manifests in the registry with `docker buildx imagetools create`. Do not use docker pull + push, it drops all architectures but the runner's
- Creates four version tags: full version (1.2.3), major (1), minor (1.2), and latest-stable
- Is called by release-images.yml

**Docker Swarm Deployment**: Two workflows for different use cases:

1. **deploy-docker-swarm.yml** (Generic):
   - Deploys non-Laravel applications to Docker Swarm (Caddy, Registry, etc.)
   - Simpler workflow without Laravel-specific features
   - Supports pre-deployment scripts for custom setup
   - Deployment process: SSH setup → pre-deployment script → registry login → pull images → deploy to swarm → verify

2. **deploy-laravel-docker-swarm.yml** (Laravel-specific):
   - Deploys Laravel applications with automatic migrations
   - Requires migration_container_filter and database_service_filter (not optional)
   - Always waits for database to be healthy before running migrations (fails with exit 1 on timeout)
   - Deployment process: SSH setup → pre-deployment script → registry login → pull images → deploy to swarm → wait for DB → run migrations → verify
   - Migrations always run with `--force` flag for production
   - Migrations run only in a container with the newly deployed image, because `start-first` updates keep the old one running

Both workflows:
- Use SSH authentication with ED25519 keys, through the `vps` host alias written by the Setup SSH step
- Verify the server with the optional `vps_known_hosts` secret (warning without it)
- Run one deploy per stack at a time (`concurrency`)
- Pass values to remote scripts with `ssh vps "$(printf '%q ' env "KEY=$KEY" bash -l -s)" << 'EOF'`
- Configurable deployment path (defaults to `/opt/infrastructure`)
- Support deploying specific Docker image versions via `image_tag` input
  - Overrides `IMAGE_TAG` from the service's `.env`. Defaults to that value, then to `latest`
  - Set as IMAGE_TAG environment variable for docker-compose files to reference
  - Examples: `latest`, `1.2.3`, `sha-abc123def` (image tags have no `v` prefix)
- Optional `images_to_pull` input to force pull specific images before deployment
  - Comma-separated list with ${IMAGE_TAG} placeholder support
  - Pull step has retry logic: 3 attempts with exponential backoff (2s, 4s)
  - Fails immediately with the image name if all retries are exhausted
  - Example: `registry.example.com/app:${IMAGE_TAG},registry.example.com/nginx:${IMAGE_TAG}`
- Optional private registry login via `registry_url`, `registry_username`, `registry_password` secrets
  - Login step runs on the VPS before pulling, only when registry secrets are provided
  - Required when `images_to_pull` references a private registry
  - Skipped automatically when no registry secrets are passed (public images)
- Optional `pull_compose` boolean input (default: `false`)
  - When `true`, runs `git pull origin main` on the VPS at deployment_path before deploying
  - Use when triggered from the infrastructure repo (compose files changed)
  - Leave as default when triggered from the project repo (images changed, compose already up to date)
- Optional pre-deployment script execution
- Verification step waits (`verify_timeout`, default 300s) until all services are updated and running, and fails on a paused or rolled back update
- Start remote scripts with `set -e`, otherwise only the last command decides whether the step passes. `pre_deployment_script` runs as given, so callers add it themselves

## Common Development Tasks

### Testing Workflow Changes

Lint first: `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 .github/workflows/*.yml examples/*.yml`

When modifying workflows, test them by:

1. Creating a test repository or using the examples
2. Referencing your branch: `uses: yourfork/workflows/.github/workflows/lint.yml@your-branch`
3. Verify workflow runs in the Actions tab of the test repository

### Adding New Workflows

New reusable workflows should:
- Use `on: workflow_call:` as the trigger
- Define all inputs with types and defaults
- Use secrets for sensitive data (never expose in inputs)
- Never write `${{ }}` inside `run`. Pass values through `env` and quote them, so they cannot break or inject into the script
- Set minimal `permissions` and a `timeout-minutes` for every job
- Include clear step names for debugging
- Follow the naming convention: use descriptive, lowercase names with hyphens

### Modifying the Build-and-Push Workflow

The `images` input is a JSON string that gets parsed with `fromJSON()`. The format is:
```json
[{"name":"org/image","dockerfile":"./path/to/Dockerfile"}]
```

Each matrix iteration builds one image. The registry URL is prepended in the metadata step, not in the input.

## Repository Conventions

### Version References

Users can reference workflows by:
- Branch: `@main` (latest changes)
- Tag: `@v1.0.0` (versioned release)
- Commit SHA: `@abc123...` (most secure, immutable)

### Examples Directory

The `examples/` directory contains complete, working examples for users to copy. When updating workflows, ensure examples stay synchronized with workflow changes.

### PHP Version Defaults

All PHP workflows default to version `8.4`. This should be updated as new PHP versions become standard.

## Important Notes

- Workflows expect specific files in consuming repositories (e.g., `ruleset.xml`, `phpstan.neon`, `phpunit.xml`)
- The lint and test workflows run the tools from the project's `vendor/bin`
- Composer install uses flags: `-q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist`
- Docker builds always use the repository root as context (`.`), only the Dockerfile path varies

## Troubleshooting

### Release Workflow Issues

**"Manifest not found" when retagging images:**
- The retag-images workflow expects images to exist with SHA tags matching the current commit
- Verify images were built and pushed with `sha-<commit-sha>` tags using the build-and-push workflow
- The commit SHA must match exactly between the build job and the release workflow
- Check the build-and-push workflow logs to confirm successful push to registry
- Verify you can manually pull the image: `docker pull registry/image:sha-<commit-sha>`

**SHA mismatch between build and retag:**
- Release workflows should be triggered from the same commit where images were built
- The release workflows use `GITHUB_SHA` as the current commit
- If the workflow runs on a different commit than where images were built, retagging will fail
- Solution: Ensure release workflow runs on the same commit as the build workflow

### Registry URL Configuration

- In retag-images.yml, `registry_url` is a secret (not an input)
- Access it with `${{ secrets.registry_url }}` not `${{ inputs.registry_url }}`
- The build-and-push workflow uses metadata-action to prepend registry URL to image names