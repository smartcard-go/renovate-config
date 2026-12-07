# renovate-config

The dependency policy shared by every `smartcard-go` repository, as a
[Renovate](https://docs.renovatebot.com) preset.

- Updates come weekly, in two pull requests per repository: one for Go modules,
  one for GitHub Actions.
- Go module updates are always read by a person before they are merged.
- Action updates, which are pinned to commit SHAs, merge themselves once CI
  passes. So does the `golangci-lint` version that the lint workflow runs.
- Each repository has a Dependency Dashboard issue listing what is pending.
- Renovate pushes its branches with git rather than making its commits through
  GitHub's API (`platformCommit` is disabled): the organization's repositories
  use SHA-256 object IDs, and Renovate's API commits find no changes in them, so
  it would create no branch at all. Its commits are not marked Verified.

## Use

The [Mend Renovate app](https://github.com/apps/renovate) is installed for the
whole organization. A repository opts in with a `renovate.json`:

```json
{ "extends": ["local>smartcard-go/renovate-config"] }
```

and adds `packageRules` of its own only for what is particular to it, such as a
dependency it must hold back.

## Changing the policy

Edit `default.json`. CI checks it with Renovate's own validator, and every
repository picks up the change on Renovate's next run.
