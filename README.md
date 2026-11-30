# Renovate runner

This Gitea Actions workflow runs Renovate daily and on manual dispatch. It discovers repositories in the `home` namespace and uses the shared configuration from `home/renovate-config`.

## Required secrets and variables

Set these in the repository's **Settings → Actions → Secrets** or **Variables**:

| Name | Type | Purpose |
| --- | --- | --- |
| `RENOVATE_TOKEN` | Secret | Gitea access token Renovate uses to discover repositories and open/update branches and pull requests. |
| `RENOVATE_GITHUB_COM_TOKEN` | Secret | GitHub token for looking up changelogs and release information on `github.com`; use a token with public repository read access. |
| `RENOVATE_ENDPOINT` | Variable | Base URL of this Gitea instance's API, for example `https://gitea.example.com/api/v1`. |
| `RENOVATE_LOG_LEVEL` | Optional variable | Renovate log verbosity: `trace`, `debug`, `info`, `warn`, `error`, or `fatal`. Defaults to `info` when unset. |

Set `RENOVATE_LOG_LEVEL` under **Settings → Actions → Variables** to change the verbosity for the next run. For troubleshooting, `debug` is usually the most useful level.

## Creating or renewing tokens

Tokens expire or can be revoked. Create replacements in the account that owns each token, then update the corresponding Actions secret above. Keep the existing secret name so the workflow continues to work.

- **Gitea (`RENOVATE_TOKEN`):** sign in as the Renovate bot account, open **Settings → Applications**, and create a new access token. Grant the repository and pull-request permissions Renovate needs (including write access). Replace the secret value, then revoke the old token after a successful run.
- **GitHub (`RENOVATE_GITHUB_COM_TOKEN`):** sign in to the GitHub account used for Renovate, open **Settings → Developer settings → Personal access tokens**, and create a replacement token with public repository read access. Update the Gitea Actions secret and revoke the expired/replaced token.

Run the workflow with **Actions → Renovate → Run workflow** to confirm the new credentials work.
