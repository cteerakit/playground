# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

This is a minimal **playground** repository. At present it contains only `README.md` with the heading `# playground`. There is no application source code, package manifest, build system, test suite, or container configuration.

## Development commands

| Task | Command | Notes |
|------|---------|-------|
| Install dependencies | *(none)* | No `package.json`, `requirements.txt`, or similar |
| Lint | *(none)* | No linter configuration |
| Test | *(none)* | No test framework or test files |
| Build | *(none)* | No build targets |
| Run (dev) | *(none)* | No dev server or entry point |

## Services

No services are required. There is nothing to run for end-to-end testing until application code is added.

## Git

- Default branch: `main`
- Clone and git operations work normally; no special git hooks are configured (only default `.git/hooks/*.sample` files).

## Cursor Cloud specific instructions

- **No dependency install step**: The VM update script is a no-op (`true`) because this repo has no lockfiles or package manifests to refresh.
- **No services to start**: Do not look for Docker Compose, dev servers, or databases — none exist yet.
- **Adding an application**: When code is added, update this file with the real install/lint/test/run commands and adjust the VM update script in `.cursor/environment.json` (or the cloud agent SetupVmEnvironment configuration) to match the chosen package manager.
- **Branch naming for cloud agents**: Use `cursor/<descriptive-name>-da00` for feature branches off `main`.
