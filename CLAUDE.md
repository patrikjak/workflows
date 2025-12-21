# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains reusable GitHub Actions workflows for PHP projects with Docker support. The workflows are designed to be called from other repositories using the `workflow_call` event.

## Architecture

### Workflow Structure

The repository contains three main reusable workflows in `.github/workflows/`:

1. **lint.yml** - PHP code linting (PHPCodeSniffer + PHPStan)
2. **test.yml** - PHPUnit testing
3. **build-and-push.yml** - Multi-architecture Docker image building and registry pushing

All workflows are **reusable workflows** that use `workflow_call` as their trigger, not standalone workflows.

### Key Design Patterns

**Matrix Strategy for Multi-Image Builds**: The `build-and-push.yml` workflow uses a GitHub Actions matrix strategy to build multiple Docker images from a single JSON input array. Each image object must have `name` and `dockerfile` fields.

**Automatic Tagging**: Docker images are tagged with:
- Branch name (e.g., `main`, `develop`)
- Full Git SHA (e.g., `sha-abc123...`)
- `latest` (only on default branch)

**Multi-Architecture Support**: All Docker images are built for `linux/amd64` and `linux/arm64` platforms using QEMU and Docker Buildx.

## Common Development Tasks

### Testing Workflow Changes

When modifying workflows, test them by:

1. Creating a test repository or using the examples
2. Referencing your branch: `uses: yourfork/workflows/.github/workflows/lint.yml@your-branch`
3. Verify workflow runs in the Actions tab of the test repository

### Adding New Workflows

New reusable workflows should:
- Use `on: workflow_call:` as the trigger
- Define all inputs with types and defaults
- Use secrets for sensitive data (never expose in inputs)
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
- The lint workflow installs both PHPCodeSniffer and PHPStan as tools AND via composer
- Composer install uses flags: `-q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist`
- Docker builds always use the repository root as context (`.`), only the Dockerfile path varies