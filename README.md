# Hamaca

A template for projects designed by humans and developed by AI agents, with git as the only interface. It is extracted from [verano-studio/brisa](https://github.com/verano-studio/brisa). Take notes from it when you start a new project.

## The idea

- People set vision, look and decisions. Agents write code, docs, tests and pull requests.
- Everything an agent needs is in the repo: docs on `master`, issues on an orphan `issues` branch, CI in `.github`.
- One issue, one branch, one pull request.

## What is inside

| Path | What it is |
| --- | --- |
| [template/](template/) | Files to copy into a new project |
| [template/AGENTS.md](template/AGENTS.md) | Rules agents read first |
| [template/docs/](template/docs/README.md) | Docs skeleton: index, agents, issues, guidelines, development, releases, git hygiene |
| [template/docs/ui/](template/docs/ui/README.md) | The interface docs shared by Brisa and Tierra |
| [template/app/](template/app/) | A starter app with that interface: window, Settings and updates |
| [template/issues-branch/](template/issues-branch/README.md) | Contents of the orphan `issues` branch |
| [template/.github/](template/.github/) | CI check, canary and release workflows, PR template |
| [template/scripts/](template/scripts/) | `new-project.sh`, `init-issues.sh` |
| [GUIDE.md](GUIDE.md) | Step by step: start a new project from this template |
| [STACK.md](STACK.md) | The Rust (Tauri) + React starter app and `project.json` |

## Quick start

The last line opens the new app. It needs what [development.md](template/docs/development.md) lists.

```sh
git clone https://github.com/verano-studio/hamaca
sh hamaca/template/scripts/new-project.sh ~/code/my-app "My App"
cd ~/code/my-app && npm ci && npm run app
```

Then follow [GUIDE.md](GUIDE.md).

## License

- **What you copy into your project**, everything in [template/](template/): [CC0 1.0](LICENSES/CC0-1.0.txt). Use it for anything, with no credit needed, and give your project the license you want.
- **The rest**, such as this page and the guides: [CC BY-SA 4.0](LICENSE).
