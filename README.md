# few-updater

A lightweight CLI to manage common maintenance and release operations consistently
across projects using different package managers.

Supported: **uv**, **npm**, **bun**.

<p align="center">
  <img src="assets/references/elfew-mechanic.png" alt="Elfew holding an adjustable wrench and a maintenance toolbox" width="480">
</p>

## Workflow

![Few updater workflow](workflow.svg)

## Requirements

| Tool | Requirement | Tested version |
| --- | --- | --- |
| [Python](https://www.python.org/) ≥ 3.11 | Required | 3.13.5 |
| [Git](https://git-scm.com/) | Required | 2.47.3 |
| [uv](https://docs.astral.sh/uv/) | Required | 0.11.13 |
| [Node.js](https://nodejs.org/) | Optional | 26.13.1 |
| [npm](https://docs.npmjs.com/) | Optional | 11.20.0 |
| [Bun](https://bun.sh/) | Optional | 1.4.4 |

Package managers must be available in the current shell's `PATH`.

When using
[nvm](https://github.com/nvm-sh/nvm), select the appropriate Node.js version
before running `few-updater`.

## Installation

```bash
uv tool install .
```

## Usage

Run in a terminal at the Git repository root, on `main`.

```bash
few-updater upgrade
few-updater bump major|minor|patch
few-updater release
few-updater release --bump minor
few-updater release --no-bump
```

## License

- Software: [Apache 2.0](LICENSE).
- Original FewFewSoft artwork: [CC BY-SA 4.0](assets/references/LICENSE).
