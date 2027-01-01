# Walkthrough: Group Dependabot minor/patch and github-actions updates (#449)

## Summary
- Added `other-minor-patch` (`minor` / `patch`) at the end of `npm.groups` in [`.github/dependabot.yml`](../../../.github/dependabot.yml).
- Added `groups.actions` (`patterns: ["*"]`) to `github-actions` in [`.github/dependabot.yml`](../../../.github/dependabot.yml).

## Verification
| Check | Result |
| :--- | :--- |
| YAML syntax (`ruby -ryaml`) | PASS |
| `npm run change-dev:branch -- check` | PASS |
| `npm run change-dev:plan-check` | PASS |
| `npm run fork:verify` | PASS |
| `npm run typecheck` | PASS |
| `npm test` | PASS |
| `npm run secret-scan` | PASS |
| `npm run build` | PASS |
