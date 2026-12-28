# merge-bot

A configuration that creates auto PRs as per configured and can be extended as needed.

This repo holds a shared Renovate preset and a GitHub Actions runner. Fork or clone it to run Renovate on your own service repos.

## Quick start

1. Fork this repo, or clone it and push the copy to `<your-user>/merge-bot`.
2. Create a fine-grained personal access token for your service repos. Follow [docs/token-security.md](docs/token-security.md).
3. Store the token as the `RENOVATE_TOKEN` secret in your copy:

   ```bash
   gh secret set RENOVATE_TOKEN --repo <your-user>/merge-bot
   ```

4. Add each service repo slug to `repositories` in `config.js`:

   ```js
   repositories: ["<your-user>/<your-service-repo>"]
   ```

5. In each service repo, add `.github/renovate.json` extending `github><your-user>/merge-bot`. Keep only service-specific managers and rules there.

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github><your-user>/merge-bot"]
   }
   ```

6. Open the **Actions** tab in `<your-user>/merge-bot`, select **Renovate**, and click **Run workflow**.

The next run creates PRs in your service repos. See [docs/adding-a-service.md](docs/adding-a-service.md) for the full checklist.

## Files

- `default.json` is the shared Renovate preset. Service repos extend `github><your-user>/merge-bot` and inherit these settings.
- `config.js` is the runner config. It lists the repos Renovate scans in `repositories`.
- `.github/workflows/renovate.yml` runs Renovate on a weekly schedule and on manual dispatch. It authenticates with the `RENOVATE_TOKEN` secret.

## Guides

- [Token security](docs/token-security.md) covers creating, storing, and rotating the token.
- [Add a service](docs/adding-a-service.md) lists the steps to add a repo and fixes common failures.

## Worked example: Auth-Service

The `Auth-Service` repo uses this setup:

- Its `.github/renovate.json` extends `github>unfettered-one/merge-bot`.
- `unfettered-one/Auth-Service` is listed in `repositories` in `config.js`.
- The `unfettered-one/merge-bot` repo stores `RENOVATE_TOKEN` as an Actions secret.
