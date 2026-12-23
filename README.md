# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for chrismeller repositories. Each repository combines the presets it needs in `extends` and keeps only its own rules locally.

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>chrismeller/renovate-config",            // default.json
    "github>chrismeller/renovate-config:dotnet",
    "github>chrismeller/renovate-config:docker",
    "github>chrismeller/renovate-config:release-deps" // a release-* preset always goes last
  ],
  "packageRules": [
    // only this repository's own families, exclusions and path rules
  ]
}
```

## Presets

| Preset | What it does |
|---|---|
| `default` | `config:best-practices`, OpenSSF scorecard, combined patch/minor PRs, the `githubActionsVersions` custom manager. 3-day `minimumReleaseAge`, `internalChecksFilter: strict`, majors wait for Dependency Dashboard approval, `dependencies` label, Conventional Commits. Security PRs from GitHub and OSV skip the schedule and the age wait, and the dashboard lists every OSV vulnerability. Non-major GitHub Actions updates automerge once every check passes. `platformAutomerge: false`, so Renovate merges a PR only when all of its checks pass, not just the required ones. |
| `dotnet` | Reads mise's bare `dotnet` pin. Uses `loose` versioning for mise `dotnet:` tools. Puts global.json, the mise pins and the `mcr.microsoft.com/dotnet/*` and `devcontainers/dotnet` images in **one** PR (`internalChecksFilter: none` + `timestamp-optional`). Adds Aspire packages, the AppHost SDK and the CLI to the `aspire monorepo` group and `dotnet-ef` to the `dotnet monorepo` group. Groups OpenTelemetry (core + contrib), xunit + Microsoft.Testing.Platform, NSubstitute and Verify. |
| `dotnet-library` | Multi-targeted libraries: never take a major of `Microsoft.AspNetCore.*` / `Microsoft.Extensions.*`. |
| `docker` | Dockerfile and Compose base images, `# renovate:` comments in Dockerfiles, and no digest pinning for Dev Container Features. |
| `tailwind` | One PR for every Tailwind CLI pin (mise, Dockerfile, CI), with a reminder about checksums. |
| `github-packages` | Login for the `nuget.pkg.github.com` feed. Needs **`GITHUB_PACKAGES_TOKEN`** (a classic PAT with only `read:packages`) in the Mend portal's **organization** credentials. Renovate rejects a config that names a missing secret. |
| `release-deps` | Every update is committed as `deps: …`. release-please needs a `deps` changelog section. |
| `release-fix` | Every update is committed as `fix(deps): …` (release-please's default sections). |
| `release-chore` | Every update is committed as `chore(deps): …` (hidden, not released) and security fixes as `fix(deps): …`. The repository adds its own rules after it for what ships. |
| `schedule-monday` | Creates update branches and PRs only on Mondays (UTC), all day; lock file maintenance too. Security fixes still arrive at any time. Automerge isn't limited to Mondays, open PRs are still rebased during the week, and the Dependency Dashboard can create any pending PR at once. |
| `automerge-nonmajor` | Every minor, patch, pin and digest update automerges once its checks pass. The repository needs CI that runs on Renovate's PRs. |

### Order matters

Renovate applies `packageRules` in order and later matches win. A preset's rules come before the repository's own rules, and presets apply in the order they are listed in `extends`.

- Put the **`release-*` preset last** in `extends`, so it overrides `config:best-practices`' fix/chore split.
- Put rules that change a commit type for shipped code (for example lumexui's `src/**/*.csproj` → `deps`) in the repository's own `packageRules`. They then come after `release-chore` and win.

## Suggested `extends` for each repository

| Repository | Presets | Still local |
|---|---|---|
| lumexui | default, dotnet, dotnet-library, github-packages, automerge-nonmajor, release-chore | Rollup group; `deps:` for `src/**/*.csproj` and npm `dependencies` (with `additionalBranchPrefix`) |
| lumexui-motion | default, dotnet, dotnet-library, release-chore | same as lumexui |
| gpsd-exporter-dotnet | default, dotnet, docker, automerge-nonmajor, release-chore | `fix` rule for shipped packages; Grafana regex; `ignorePaths: []`; PR limits; majors automerge after approval, if still wanted |
| rdap-dotnet-cli | default, dotnet, release-deps | SDK `allowedVersions <11`, runner images disabled |

## Behaviour changes when a repository moves over

- **Group names change**, and so do branch names. Renovate closes the old PRs and opens new ones once. Examples: `.NET Core Docker containers` → `.NET SDK and images` (`dotnet-sdk`), `Verify test snapshotting packages` → `Verify`, and the two OpenTelemetry monorepo PRs → `OpenTelemetry`. Tests that read a repository's `renovate.jsonc` must follow the groups into the preset.
- **A separate `EF Core` group goes away.** EF Core goes back to the `dotnet monorepo` PR, with the Microsoft.Extensions packages it depends on, and `dotnet-ef` joins it.
- **`platformAutomerge: false` everywhere.** Automerge now waits for all checks, not only the ones a branch ruleset requires.
- **Secret name.** Add `GITHUB_PACKAGES_TOKEN` at the organization level before moving a repository that uses a different secret for the feed.

## Verification

Every preset passes `renovate-config-validator --strict`; CI runs the same check (`.github/workflows/validate.yml`).

Before publishing, two repositories were dry-run with Renovate 45.44.5 (`--platform=local --dry-run=lookup`), comparing their current config with one built from these presets:

- **First repository** — the same 48 updates in the same number of branches. Only renames changed, plus the two OpenTelemetry monorepos merging into one PR.
- **Second repository** — the same 53 updates. The changes:
  - the Aspire CLI major now lands in the **same** PR as the Aspire packages; today they are split across `aspire` and `aspire monorepo`;
  - EF Core goes back to `dotnet monorepo`;
  - the Microsoft.Testing.Platform extensions move from `mstest monorepo` to `xunit`;
  - the OpenTelemetry PRs merge.

GitHub-hosted datasources (Actions, github-releases) could not be resolved in that sandbox, so their grouping was not compared.
