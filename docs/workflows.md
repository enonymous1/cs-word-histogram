# Workflows

What automation runs on this repo, when, and why. Update this file
in the same commit as any workflow change, so it never describes a
setup that no longer exists.

## At a glance

| Automation | File | When it runs | What it does |
| --- | --- | --- | --- |
| CI | `.github/workflows/ci.yml` | Push to `main`, and every pull request | Build, test, and format-check the solution on Ubuntu with .NET 10 |
| Release | `.github/workflows/release.yml` | Push of a `v*.*.*` tag | Test, publish self-contained binaries for 4 platforms, create a GitHub Release with the zips attached |
| Dependabot | `.github/dependabot.yml` | Monthly (version updates); security updates as needed | One grouped PR for GitHub Actions bumps, one grouped PR for NuGet bumps |

## CI

- **Trigger:** pushes to `main` and all pull requests. Tag pushes do
  not run CI — the release workflow runs the same checks itself.
- **Steps:** checkout, setup-dotnet (10.0.x), `dotnet build`,
  `dotnet test`, `dotnet format --verify-no-changes`, all Release
  configuration.
- **Permissions:** `contents: read` only. CI never writes to the repo.
- **Concurrency:** one run per ref; a newer push cancels the older
  run instead of queueing behind it.
- **Why:** every change that lands on `main`, and every Dependabot
  PR, is proven to build, pass the xUnit suite, and match the
  formatter before it counts. This is also the test gate for
  environments where the test host cannot run locally.

## Release

- **Trigger:** pushing a tag matching `v*.*.*` (for example
  `v1.0.0`, or `v1.0.0-rc.2` for a prerelease). Branch pushes never
  release anything.
- **Jobs, in order:**
  1. `test` — the same build/test/format checks as CI. It runs first
     on purpose: tag pushes skip CI, so a broken tag must not become
     a release.
  2. `publish` — one job per runtime (`win-x64`, `linux-x64`,
     `osx-arm64`, `osx-x64`), each publishing a self-contained
     single-file binary and uploading it as a zipped artifact. The
     matrix does not fail fast, so one platform's failure does not
     hide the others.
  3. `release` — downloads all four zips and creates the GitHub
     Release with generated notes. Tags containing `-` are marked
     prereleases. If no zips match, the step fails instead of
     publishing an empty release.
- **Permissions:** read-only until the final job, which alone gets
  `contents: write` to create the release.
- **Versioning:** no version is bumped in code. The tag name is the
  version. Tag *after* pushing `main`, so the workflow file in the
  tagged commit is the one that runs.
- **Why:** releases are deliberate, tag-driven events with binaries
  a user can run without the .NET SDK, and a prerelease tag is the
  safe way to prove workflow changes before a real release.

## Dependabot

- **Schedule:** monthly version updates for two ecosystems,
  `github-actions` and `nuget`. Security updates are separate and
  are not held to this schedule.
- **Grouping:** each ecosystem is one group, so a month of bumps
  arrives as at most two PRs instead of one PR per dependency.
  Grouping is also correctness, not just tidiness:
  upload-artifact and download-artifact must move together
  (artifact format contract), and xunit, its Visual Studio runner,
  and Microsoft.NET.Test.Sdk are a compatibility trio that should
  be bumped and CI-tested together.
- **Why monthly:** this repo's dependencies move slowly, and weekly
  ungrouped PRs produced a pileup of superseded branches. Monthly
  grouped PRs keep everything current with two reviews a month at
  most. Nothing auto-merges; a human merges after CI passes.

## Deliberately not automated

- **No auto-merge** of Dependabot PRs, grouped or otherwise.
- **No scheduled CI** — nothing here rots on a clock; pushes, PRs,
  and tags cover every change.
- **No Pages/site deploy** — there is no website in this repo; the
  README and screenshots are the documentation.
