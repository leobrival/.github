# .github

Organization-wide GitHub configurations and templates for Topographic Studio.

## Contents

- **profile/** - Organization profile README
- **ISSUE_TEMPLATE/** - Issue templates for bug reports and feature requests
- **workflows/** - Reusable GitHub Actions workflows
- **CONTRIBUTING.md** - Contribution guidelines
- **CODE_OF_CONDUCT.md** - Community code of conduct
- **SECURITY.md** - Security policy and vulnerability reporting
- **PULL_REQUEST_TEMPLATE.md** - Pull request template

## Workflows

### ci.yml
Runs on every push and PR:
- Linting with Biome
- Type checking with TypeScript
- Tests
- Build verification

### release.yml
Automated releases with Changesets:
- Creates release PRs
- Publishes to npm
- Updates CHANGELOGs

### publish-npm.yml
Reusable workflow for publishing individual packages to npm.

## Usage in Projects

These templates and workflows are automatically available to all repositories in the organization.

## Transfer to Organization

Once the `topographic-studio` organization is created, transfer this repository to become the special `.github` repo that applies to all organization repositories.

```bash
gh repo transfer leobrival/.github topographic-studio
```
