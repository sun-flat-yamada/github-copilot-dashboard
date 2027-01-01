# Group Dependabot minor/patch and github-actions updates (#449)

Group remaining npm minor/patch updates and GitHub Actions updates in `.github/dependabot.yml` to prevent PR bursts and repeated lockfile conflicts (Issue #449).

## User Review Required
> [!IMPORTANT]
> Major npm updates outside existing groups remain individual PRs so breaking changes are reviewed separately.

## Proposed Changes
### CI / Dependencies
#### [MODIFY] [.github/dependabot.yml](../../../.github/dependabot.yml)
- Append `other-minor-patch` (`patterns: ["*"]`, `update-types: ["minor", "patch"]`) to `npm.groups`.
- Add `groups.actions` (`patterns: ["*"]`) to `github-actions`.

## Verification Plan
### Automated Tests
- `yaml.safe_load` check on `.github/dependabot.yml`
- `npm run change-dev:branch -- check`
- `npm run change-dev:plan-check`
- `npm run fork:verify && npm run typecheck && npm test && npm run secret-scan && npm run build`
