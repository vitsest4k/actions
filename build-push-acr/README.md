# dronetag/actions/build-push-acr

**build-push-acr** action builds a Docker image using the project's Dockerfile and pushes it to an Azure Container Registry (ACR) repository.

It supports tagging the image, passing build arguments and secrets, and optionally forwarding SSH sockets.

## Inputs

- **`tags`** (optional): Tags for the Docker image. Defaults to `latest`.
- **`repository-name`** (required): Name of the repository in ACR.
- **`acr-login-server`** (optional): ACR login server. Defaults to `dronetag.azurecr.io` — the registry of the environment retired after the 2026-11-23 incident, so pass this explicitly.
- **`acr-username`** (optional): Username for ACR authentication. Not needed with `azure-client-id`.
- **`acr-password`** (optional): Password for ACR authentication. Not needed with `azure-client-id`.
- **`azure-client-id`** (optional): Identity allowed to push. Set it and the action logs in with the workflow's own OIDC token instead of a stored credential.
- **`azure-tenant-id`** (optional): Entra tenant of `azure-client-id`.
- **`azure-subscription-id`** (optional): Subscription the registry lives in.
- **`github-token`** (required): GitHub token for authentication with `ghcr.io`.
- **`build-args`** (optional): Build arguments to pass to the Docker build.
- **`build-secrets`** (optional): Secrets to pass to the Docker build.
- **`actor`** (required): GitHub actor (username) for authentication.
- **`ssh_socket_forward`** (optional): Enables SSH socket forwarding. Defaults to `false`.
- **`context`** (optional): Build context for the Docker build. Defaults to `.`.

## Outputs

- **`tags`**: List of fully qualified image tags pushed to the ACR.

## Usage

```yaml
    - name: Build & push to ACR
      uses: dronetag/actions/build-push-acr@main
      with: 
      tags: "1.2.3"
      repository-name: "funnel"
      github-token: ${{ secrets.github-token }}
      acr-username: ${{ secrets.acr-username }}
      acr-password: ${{ secrets.acr-password }}
      actor: ${{ github.actor }}
      build-secrets: |
          "private_pip_url=https://${{ secrets.private-pypi-host }}"
          "private_pip_username=${{ secrets.private-pypi-user }}"
          "private_pip_password=${{ secrets.private-pypi-pass }}"
      ssh_socket_forward: "true"
```
## Pushing without a stored credential

Pass `azure-client-id` and the job exchanges its own OIDC token for a
registry token that lives minutes and is scoped to one repository and one
ref. Nothing is stored, so there is nothing to leak or rotate. Leave it out
and the username/password path runs unchanged.

The caller has to mint the token — that is the whole change on the service
side:

```yaml
jobs:
  delivery:
    permissions:
      contents: read
      id-token: write          # <- without this azure/login has nothing to present
    steps:
      - uses: dronetag/actions/build-push-acr@main
        with:
          repository-name: "funnel"
          acr-login-server: ${{ vars.ACR_LOGIN_SERVER }}
          azure-client-id: ${{ vars.ACR_PUSH_CLIENT_ID }}
          azure-tenant-id: ${{ vars.AZURE_TENANT_ID }}
          azure-subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          actor: ${{ github.actor }}
```

The identity has to trust this repository *and* this ref. The federated
credentials live in cloud-platform, `terragrunt/<env>/ci-identity`; a token
from a tag, a pull request or a fork is refused.
