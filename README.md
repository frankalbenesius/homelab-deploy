# homelab-deploy

Reusable GitHub Actions workflows for deploying to Frank's homelab VPS.

Consumer usage:

```yaml
jobs:
  deploy:
    uses: frankalbenesius/homelab-deploy/.github/workflows/static-site.yml@main
    with:
      build: true
    secrets:
      SSH_KEY: ${{ secrets.HOMELAB_DEPLOY_SSH_KEY }}
      KNOWN_HOSTS: ${{ secrets.HOMELAB_KNOWN_HOSTS }}
```
