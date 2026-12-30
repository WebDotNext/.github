# Architecture

This is the `.github` repository of the [`WebDotNext`](https://github.com/WebDotNext) organisation. It holds no application: GitHub reads its files to fill gaps in the organisation's other repositories and to render the organisation profile.

## Topology

```mermaid
flowchart LR
  subgraph repo["WebDotNext/.github"]
    defaults["Community health files and templates"]
    profile["profile/README.md"]
    automation["PR lint and Dependabot"]
  end
  defaults -->|"used when a repo has no file of its own"| others["Other WebDotNext repos"]
  profile -->|"rendered by GitHub"| page["Organisation profile page"]
  automation -->|"runs on"| self["This repo's pull requests and actions"]
```

| Part | Job | Where |
|---|---|---|
| Community health files and templates | Organisation-wide defaults for security, support, issues and pull requests | [`SECURITY.md`](SECURITY.md), [`SUPPORT.md`](SUPPORT.md), [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md), [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) |
| Profile | Public page for the organisation | [`profile/README.md`](profile/README.md) |
| PR lint | Checks that PR titles here follow Conventional Commits | [`.github/workflows/pr-lint.yml`](.github/workflows/pr-lint.yml) |
| Dependabot | Weekly updates of the actions used here | [`.github/dependabot.yml`](.github/dependabot.yml) |

## Boundaries and constraints

A change to a default file takes effect in every repository that relies on it, without a commit or pull request there. The rules come from GitHub's [default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

- **This repository must stay public.** Otherwise GitHub stops applying the defaults. They apply to private repositories too.
- **A repository's own file wins.** For issue templates the override is all or nothing: one valid template or `config.yml` in a repo's `.github/ISSUE_TEMPLATE/` hides every default in that folder.
- **Workflows, Dependabot configuration and `LICENSE` are not inherited.** A repository that needs them must carry its own.
- **Template labels must exist in both places.** `bug` and `enhancement` have to be defined here and in each repository that uses the templates.
- **The advisory link in `SECURITY.md` needs private vulnerability reporting.** GitHub offers it only on public repositories, and it has to be enabled. It was off for this repository on 2026-12-30.

## Key decisions

- **Only files with real content are defaults** ([#6](https://github.com/WebDotNext/.github/pull/6)). `FUNDING.yml`, `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md` were removed: they held placeholders, another account's links or rules nothing enforced, and other repositories could inherit them.
