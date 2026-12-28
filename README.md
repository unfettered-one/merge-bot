# merge-bot

A configuration that creates auto PRs as per configured and can be extended as needed.

Shared Renovate setup for all services.

- `default.json` is the shared preset. Service repos extend `github>unfettered-one/merge-bot`.
- `config.js` is the runner config. It lists the repos Renovate scans.
- `.github/workflows/renovate.yml` runs Renovate on a weekly schedule or on manual dispatch.

## Add a service

1. In the service repo, create `.github/renovate.json` that extends `github>unfettered-one/merge-bot`. Keep only service-specific managers and rules in that file.
2. Add the repo slug to `repositories` in `config.js`.
3. Make sure `RENOVATE_TOKEN` covers the new repo.
4. Dispatch the Renovate workflow once to prove the repo is scanned.

## Token setup

Create a fine-grained PAT scoped to the service repos. Give it read and write access to Contents and Pull requests. Store it as the `RENOVATE_TOKEN` secret:

```bash
gh secret set RENOVATE_TOKEN --repo unfettered-one/merge-bot
```
