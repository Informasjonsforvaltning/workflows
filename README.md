# workflows

Repository for reusable workflows.

Supports:

- Maven-specific builds
- Python-specific (w/nox) builds
- Non-specific builds (i.e. node)
- Pre-built image deploys (i.e. mongodb or demo-deploys)

## Usage

### The reusable workflow
In order to make the workflow work properly, you need to provide all required inputs and secrets.

```Code
name: Reusable build, test, publish & deploy

on:
  workflow_call:
    inputs:
      app_name:
        required: true
        type: string
      caller_sha:
        required: true
        type: string
      repo:
        required: true
        type: string
      environment:
        required: true
        type: string
      cluster:
        required: true
        type: string
      actor:
        required: true
        type: string
    secrets:
      GH_TOKEN:
        required: true
      WIF_PROVIDER:
        required: true
      DEPLOY_SA:
        required: true
      SLACK_WEBHOOK_URL:
        required: true
```

### How to call a reusable workflow
The deploy workflows log in to GCP through Workload Identity Federation. The
repository must be on the Workload Identity allow-list in fdk-infra, and the
calling job must grant `id-token: write`. Setting `permissions` replaces the
defaults, so list everything the job needs. Pass the Workload Identity provider
and service account for the cluster from the organization secrets
`DIGDIR_FDK_DEV_WIF_PROVIDER` and `DIGDIR_FDK_DEV_DEPLOY_SA`, or
`DIGDIR_FDK_PROD_WIF_PROVIDER` and `DIGDIR_FDK_PROD_DEPLOY_SA`:
```Code
jobs:
  build-and-deploy-staging:
    uses: Informasjonsforvaltning/workflows/.github/workflows/build-deploy.yaml@main
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      app_name: example-app-name
      environment: 'staging'
      cluster: 'digdir-fdk-dev'
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
      WIF_PROVIDER: ${{ secrets.DIGDIR_FDK_DEV_WIF_PROVIDER }}
      DEPLOY_SA: ${{ secrets.DIGDIR_FDK_DEV_DEPLOY_SA }}
```

