# [Project Name]

<!--

NOTES

The AGENTS.md file SHOULD be a compact, token-efficient representation of the
key pieces of information from the human-facing documentation in the same
repository. The AGENTS.md file SHOULD replicate information in README.md and
CONTRIBUTING.md, but tailored for the perspective of agents and the tasks
they're allowed to perform in the repository. AGENTS.md MAY cross-reference
human-facing documentation artifacts such as RFCs and design docs, as well
as external technical standards, but otherwise it SHOULD be reasonably
self-contained as a reference resource.

-->

A short paragraph describing what this project does, who it is for, and any
constraints that materially affect how AI agents should approach changes to it.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Team

- **[Name], Product Owner** — Owns the requirements specification and
  prioritizes the backlog. First point of contact for scope questions.

- **[Name], Project Lead** — Owns overall direction, priorities, and scope
  trade-offs. Final decision-maker when requirements conflict.

- **[Name], Tech Lead / Architect** — Owns architecture decisions, design docs,
  and RFCs. Reviews significant structural changes.

- **[Name], Security Lead** — Runs threat modeling sessions, owns the risk
  register, and reviews changes to authentication, authorization, and data
  handling.

- **[Name], QA / Test Lead** — Owns test strategy and the automated test suite.
  Signs off on acceptance testing before release.

- **[Name], Release Manager** — Owns the release process and versioning. Decides
  when a release branch is cut and what ships in it.

- **[Name], Documentation Owner** — Maintains developer and maintainer docs,
  including keeping architectural decision records up to date.

## Tech stack

Language and runtime versions, and major frameworks and libraries that the
project depends on.

- **[Name]**, used for ...

- **[Name]**, used for ...

## Project structure

- **`src/`** — Application source.

- **`tests/`** — Automated tests (unit, integration, system).

- **`run/`** — Dev tools (Bash scripts).

- **`docs/`** — Developer/maintainer docs, including architectural decision
  records.

- **`.agents/skills/`** — On-demand context for agents.

## Documentation

- **Development tools and methods** — `docs/development/`

- **Style guide** — `docs/style/`

- **Product requirements documents (PRDs)** — `docs/ideas/` (mono-repo) |
  <https://github.com/kieranpotts/ideas> (multi-repo)

- **Software requirements specification (SRS)** — `docs/specs/` (mono-repo) |
  <https://github.com/kieranpotts/specs> (multi-repo)

- **Design docs** — `docs/design/` (mono-repo) |
  <https://github.com/kieranpotts/design> (multi-repo)

- **Delivery plans** — `docs/plans/` (mono-repo) |
  <https://github.com/kieranpotts/plans> (multi-repo)

- **Research reports** — `docs/research/` (mono-repo) |
  <https://github.com/kieranpotts/research> (multi-repo)

- **Architecture decision records (ADRs)** — `docs/decisions/` (mono-repo) |
  <https://github.com/kieranpotts/rfc> (multi-repo)

- **Architecture audit reports** — `docs/audits/` (mono-repo) |
  <https://github.com/kieranpotts/audits> (multi-repo)

- **Risk register** — `docs/risks/` (mono-repo) |
  <https://github.com/kieranpotts/risks> (multi-repo)

## Tools

The following commands are available to automate development lifecycle steps.

- **`make install`** — Install project dependencies.

- **`make build`** — Build production-grade artifacts.

- **`make format`** — Format the source files, in place.

- **`make lint`** — Run the linter.

- **`make test`** — Run the automated test suite.

- **`make version`** — Tag a release point. Interactive. Moves the
  `CHANGELOG.md` "Unreleased" entries under the new version, commits, and
  creates an annotated tag, without pushing.

- **`make clean`** — Remove build output and caches.

## Utilities

Besides standard Debian utilities available in the bookworm-slim base image,
the following programs are installed in your shell environment.

- `codespell`
- `curl`
- `ec` (editorconfig-checker)
- `gh` (GitHub CLI)
- `git` and `git-lfs`
- `gpg` (GnuPG)
- `jq`
- `make`
- `nvm` and `node`
- `pre-commit`
- `python3`
- `rg` (ripgrep)
- `shellcheck`
- `skills-ref`
- `tar`
- `tmux`
- `unzip`
- `wget`

## Rules

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

- The root [`README`](./README.md) is for _users_ of the project. It covers
  requirements, installation, and usage. Material for developers and
  maintainers MUST NOT be included here. That belongs in
  [`CONTRIBUTING.md`](./CONTRIBUTING.md).

- Agents MUST read the [style guide](./docs/style/README.md) before writing or
  reviewing code. It takes precedence over the technical standards listed under
  [References](#references).

- Agents MUST run `make format` before committing changes.

- MUST NOT do this.

- SHOULD do this.

- MAY do this.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing this
repository. See the `README` file in that directory for descriptions of the
available skills and the situations when you should use them.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

(Delete from the template those that don't apply.)

- [**TS-1: Software Requirements Specification**](https://kieranpotts.com/standards/001/AGENTS.md)
- [**TS-2: Software Design Philosophy**](https://kieranpotts.com/standards/002/AGENTS.md)
- [**TS-3: Design Docs**](https://kieranpotts.com/standards/003/AGENTS.md)
- [**TS-4: Modeling**](https://kieranpotts.com/standards/004/AGENTS.md)
- [**TS-5: Application Architecture**](https://kieranpotts.com/standards/005/AGENTS.md)
- [**TS-6: Distributed System Design**](https://kieranpotts.com/standards/006/AGENTS.md)
- [**TS-7: Code Design**](https://kieranpotts.com/standards/007/AGENTS.md)
- [**TS-8: Issue Tracking**](https://kieranpotts.com/standards/008/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-10: Releasing**](https://kieranpotts.com/standards/010/AGENTS.md)
- [**TS-11: Versioning**](https://kieranpotts.com/standards/011/AGENTS.md)
- [**TS-12: Quality Assurance**](https://kieranpotts.com/standards/012/AGENTS.md)
- [**TS-13: Functional Testing**](https://kieranpotts.com/standards/013/AGENTS.md)
- [**TS-14: Quality Attribute Testing**](https://kieranpotts.com/standards/014/AGENTS.md)
- [**TS-15: User Interfaces**](https://kieranpotts.com/standards/015/AGENTS.md)
- [**TS-16: Command Line Interfaces (CLIs)**](https://kieranpotts.com/standards/016/AGENTS.md)
- [**TS-17: Graphical User Interfaces (GUIs)**](https://kieranpotts.com/standards/017/AGENTS.md)
- [**TS-18: Web GUIs**](https://kieranpotts.com/standards/018/AGENTS.md)
- [**TS-19: Search Engine Optimization (SEO)**](https://kieranpotts.com/standards/019/AGENTS.md)
- [**TS-20: Network APIs**](https://kieranpotts.com/standards/020/AGENTS.md)
- [**TS-21: HTTP APIs**](https://kieranpotts.com/standards/021/AGENTS.md)
- [**TS-22: Webhooks**](https://kieranpotts.com/standards/022/AGENTS.md)
- [**TS-23: Messages and Events**](https://kieranpotts.com/standards/023/AGENTS.md)
- [**TS-24: User Manuals**](https://kieranpotts.com/standards/024/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-27: Markdown**](https://kieranpotts.com/standards/027/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
- [**TS-29: JSON Schema**](https://kieranpotts.com/standards/029/AGENTS.md)
- [**TS-30: YAML**](https://kieranpotts.com/standards/030/AGENTS.md)
- [**TS-31: Unix Shells and POSIX Standards**](https://kieranpotts.com/standards/031/AGENTS.md)
- [**TS-32: Bash**](https://kieranpotts.com/standards/032/AGENTS.md)
- [**TS-33: Java**](https://kieranpotts.com/standards/033/AGENTS.md)
- [**TS-34: PHP**](https://kieranpotts.com/standards/034/AGENTS.md)
- [**TS-35: Python**](https://kieranpotts.com/standards/035/AGENTS.md)
- [**TS-36: ECMAScript (JavaScript/TypeScript)**](https://kieranpotts.com/standards/036/AGENTS.md)
- [**TS-37: Web Platform APIs**](https://kieranpotts.com/standards/037/AGENTS.md)
- [**TS-38: Node.js Applications**](https://kieranpotts.com/standards/038/AGENTS.md)
- [**TS-39: HTML**](https://kieranpotts.com/standards/039/AGENTS.md)
- [**TS-40: CSS**](https://kieranpotts.com/standards/040/AGENTS.md)
- [**TS-41: React**](https://kieranpotts.com/standards/041/AGENTS.md)
- [**TS-42: Vue**](https://kieranpotts.com/standards/042/AGENTS.md)
- [**TS-43: Relational Databases and SQL**](https://kieranpotts.com/standards/043/AGENTS.md)
- [**TS-44: Non-Relational (NoSQL) Databases**](https://kieranpotts.com/standards/044/AGENTS.md)
- [**TS-45: Data Migrations**](https://kieranpotts.com/standards/045/AGENTS.md)
- [**TS-46: Distributed Data and Caching**](https://kieranpotts.com/standards/046/AGENTS.md)
- [**TS-47: Dates and Times**](https://kieranpotts.com/standards/047/AGENTS.md)
- [**TS-48: Environment Variables**](https://kieranpotts.com/standards/048/AGENTS.md)
- [**TS-49: Cloud Platform Engineering**](https://kieranpotts.com/standards/049/AGENTS.md)
- [**TS-50: Cloud Economics**](https://kieranpotts.com/standards/050/AGENTS.md)
- [**TS-51: Amazon Web Services (AWS)**](https://kieranpotts.com/standards/051/AGENTS.md)
- [**TS-52: Security and Secrets Management**](https://kieranpotts.com/standards/052/AGENTS.md)
- [**TS-53: Privacy and Data Protection**](https://kieranpotts.com/standards/053/AGENTS.md)
- [**TS-54: Threat Modeling**](https://kieranpotts.com/standards/054/AGENTS.md)
- [**TS-55: Authentication and Authorization**](https://kieranpotts.com/standards/055/AGENTS.md)
- [**TS-56: JSON Web Tokens (JWTs)**](https://kieranpotts.com/standards/056/AGENTS.md)
- [**TS-57: Logging, Monitoring, Observability**](https://kieranpotts.com/standards/057/AGENTS.md)
- [**TS-58: Docker**](https://kieranpotts.com/standards/058/AGENTS.md)
- [**TS-59: Terraform**](https://kieranpotts.com/standards/059/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
- [**TS-61: AI Tools**](https://kieranpotts.com/standards/061/AGENTS.md)
- [**TS-62: Make**](https://kieranpotts.com/standards/062/AGENTS.md)
- [**TS-63: URL Design**](https://kieranpotts.com/standards/063/AGENTS.md)
- [**TS-64: Go**](https://kieranpotts.com/standards/064/AGENTS.md)
- [**TS-65: Email**](https://kieranpotts.com/standards/065/AGENTS.md)
- [**TS-66: Mobile Applications**](https://kieranpotts.com/standards/066/AGENTS.md)
