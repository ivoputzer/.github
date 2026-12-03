# .github

Default community health files, templates, and reusable workflows for repositories under [@ivoputzer](https://github.com/ivoputzer).

> Note: Keep this repository **public** so GitHub automatically falls back to these defaults for any repository without its own local overrides.

## Automatically inherited defaults

| File | Purpose |
| --- | --- |
| `.github/funding.yml` | Default sponsor links |
| `.github/issue_template/` | Default issue forms and chooser config |
| `.github/pull_request_template.md` | Default pull request checklist |
| `contributing.md` | Contribution guidelines |
| `code_of_conduct.md` | Community code of conduct |
| `security.md` | Security vulnerability reporting policy |
| `support.md` | Where to ask questions and get help |

## Reusable workflows

Workflows in `.github/workflows/` using `on: workflow_call` can be invoked from any repository:

```yaml
jobs:
  pr-hygiene:
    uses: ivoputzer/.github/.github/workflows/reusable-pr-hygiene.yml@main
```

## Copy-in templates

Files inside `templates/` (such as `dependabot.yml` and `copilot-instructions.md`) are not inherited automatically by GitHub and are meant to be copied into individual repositories as needed.
