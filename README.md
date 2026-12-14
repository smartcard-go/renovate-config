# renovate-config

The dependency and automerge policy shared by every `smartcard-go` repository,
as a [Renovate](https://docs.renovatebot.com) preset.

## Policy & Supply-Chain Hardening

- **Supply-chain cooldown**: Third-party updates wait `3 days`
  (`minimumReleaseAge`) before Renovate opens a PR (`internalChecksFilter: "strict"`),
  protecting against freshly published malicious releases.
- **Immediate security alerts**: `osvVulnerabilityAlerts` is enabled; OSV
  vulnerability fixes bypass both the weekly schedule and the 3-day cooldown and
  are labeled `security`.
- **SHA-pinned GitHub Actions**: Every GitHub Action is pinned to an immutable
  commit SHA with a semver comment (`helpers:pinGitHubActionDigestsToSemver`).
- **GitHub native auto-merge**: `platformAutomerge` is enabled so PRs merge
  automatically the instant all required CI checks pass (requires
  `allow_auto_merge` enabled on the repository).
- **SHA-256 Git compatibility**: `platformCommit` is `disabled` so Renovate
  pushes via git rather than GitHub's commit API (which skips SHA-256 object ID
  repositories).

## Automerge Tiers

| Dependency Tier | Cooldown | Schedule | Automerge (when CI passes) |
|---|---|---|---|
| `github.com/smartcard-go/*` Go modules (`minor`/`patch`/`digest`) | 0 days | Immediate | Yes |
| `smartcard-go/.github` reusable workflows (`minor`/`patch`/`digest`) | 0 days | Immediate | Yes |
| GitHub Actions & workflow tools (`golangci-lint`, `actionlint`) | 3 days | Weekly | Yes (`minor`/`patch`/`digest`) |
| `tools/go.mod` dev/lint dependencies | 3 days | Weekly | Yes (`minor`/`patch`/`digest`) |
| Go toolchain patch versions (`1.27.x -> 1.27.y`) | 3 days | Weekly | Yes (`patch` only) |
| Indirect Go module dependencies | 3 days | Weekly | Yes (`minor`/`patch`/`digest`) |
| Core Go ecosystem modules (`golang.org/x/*`, `spf13/*`, `yaml`, `cbor`, `purego`, `memguard`, `connectrpc`, `buf.build`) | 3 days | Weekly | Yes (`minor`/`patch`/`digest`) |
| Other direct third-party Go modules | 3 days | Weekly | **No** (human review) |
| All `major` version updates & minor Go releases | 3 days | Weekly | **No** (human review) |

## Use

The [Mend Renovate app](https://github.com/apps/renovate) is installed for the
whole organization. A repository opts in with `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>smartcard-go/renovate-config"]
}
```

## Changing the policy

Edit `default.json`. CI checks it with `renovate-config-validator --strict` and
`actionlint`, and every repository picks up the change on Renovate's next run.
