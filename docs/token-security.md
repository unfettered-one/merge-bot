# Token security

Renovate needs a GitHub token to scan your repos and open PRs. This guide covers creating, storing, and protecting that token.

## Create the token

1. Open [github.com/settings/tokens?type=beta](https://github.com/settings/tokens?type=beta) to create a fine-grained personal access token.
2. Set the description to `merge-bot`.
3. Set an expiration date and renew the token before it expires.
4. Set the resource owner to your account.
5. Under repository access, choose **Only select repositories** and pick each service repo.
6. Grant these permissions:
   - **Contents**: read and write.
   - **Pull requests**: read and write.
   - **Issues**: read and write. This lets Renovate use the Dependency Dashboard issue.
   - **Metadata**: read-only. GitHub selects this automatically.

## Store the token

Store the token as the `RENOVATE_TOKEN` secret in your copy of this repo:

```bash
gh secret set RENOVATE_TOKEN --repo <your-user>/merge-bot
```

The command prompts for the token value. Never paste the token into code, issues, chat, or commits.

## Why a public repo is safe

Visitors cannot read Actions secrets. Forks do not inherit secrets. This workflow triggers only on schedule and manual dispatch, so a PR from a fork cannot run it. Fork users must create their own token.

## Risks and duties

- Anyone with write access to `merge-bot` can dispatch the workflow. The token acts with its scopes on the selected repos.
- Protect the `main` branch and limit collaborators on `merge-bot`.
- The Renovate action is pinned by full commit SHA.
- Rotate the token before its expiration date.
- Revoke the token immediately at its token settings if it leaks.
- The token cannot access repos you did not select, admin settings, or other users' repositories.
