# workflows

Repository for reusable workflows.

Supports:

- Maven-specific builds
- Python-specific (w/nox) builds
- Non-specific builds (i.e. node)
- Pre-built image deploys (i.e. mongodb or demo-deploys)

## Usage

### Build and deploy
Services are built with `build-push.yaml` (`build-push-nox.yaml` for Python with nox)
and deployed with `kustomize-deploy.yaml`. The deploy workflow runs `kustomize build`
in `deploy/<environment>` in the calling repository (`deploy/<environment>/<app_name>`
when `monorepo_app` is true), and replaces `$(GIT_COMMIT_SHA)` in the manifests with
the commit that was built. Set `image` to deploy a pre-built image. See each workflow
file for its inputs and secrets.

### How to call a reusable workflow
The deploy workflows log in to GCP through Workload Identity Federation. The
repository must be on the Workload Identity allow-list in fdk-infra, and the
calling job must grant `id-token: write`. Setting `permissions` replaces the
defaults, so list everything the job needs. Pass the Workload Identity provider
and service account for the cluster from the organization secrets
`DIGDIR_FDK_DEV_WIF_PROVIDER` and `DIGDIR_FDK_DEV_DEPLOY_SA`, or
`DIGDIR_FDK_PROD_WIF_PROVIDER` and `DIGDIR_FDK_PROD_DEPLOY_SA`:
```yaml
jobs:
  build:
    uses: Informasjonsforvaltning/workflows/.github/workflows/build-push.yaml@main
    permissions:
      contents: read
      packages: write
    with:
      app_name: example-app-name
      environment: staging
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  deploy:
    needs: [build]
    uses: Informasjonsforvaltning/workflows/.github/workflows/kustomize-deploy.yaml@main
    permissions:
      contents: read
      id-token: write
    with:
      app_name: example-app-name
      environment: staging
      cluster: digdir-fdk-dev
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      WIF_PROVIDER: ${{ secrets.DIGDIR_FDK_DEV_WIF_PROVIDER }}
      DEPLOY_SA: ${{ secrets.DIGDIR_FDK_DEV_DEPLOY_SA }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```
