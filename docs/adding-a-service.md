# Add a service

Follow these steps to add a service repo to your merge-bot setup.

1. In the service repo, add `.github/renovate.json` extending `github><your-user>/merge-bot`. Keep only service-specific managers and rules in that file. The worked example is `unfettered-one/Auth-Service`.
2. Add `"<your-user>/<your-service-repo>"` to `repositories` in `config.js`. The worked example line is `"unfettered-one/Auth-Service"`.
3. Confirm `RENOVATE_TOKEN` covers the new repo. The fine-grained PAT repository access must include it. Edit the PAT if needed.
4. Dispatch the Renovate workflow once from the **Actions** tab. Verify that a PR opens in the service repo and changes the intended pins.

## Troubleshooting

- **Preset not found**: the `extends` username is wrong, or your fork was not pushed to GitHub.
- **No PR**: the token repo scope is missing the service repo, or nothing in the repo is outdated.
- **Invalid config**: run `renovate-config-validator` on the Renovate config. Install it with `brew install renovate`, or run it via `npx -p renovate renovate-config-validator`.
