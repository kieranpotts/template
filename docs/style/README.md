# 🎨 Style guide

The coding conventions and other style rules that are unique to this project.

This guide is deliberately short. It records only what a competent contributor
could not infer from the sources it builds on.

- **Automated checks** — Anything a formatter or linter can enforce belongs in
  that tool's configuration, and is not repeated here.

- **Technical standards** — The general conventions for each language and format
  are set by the [technical standards](https://kieranpotts.com/standards) that
  the project adopts. They are listed in [`AGENTS.md`](../../AGENTS.md).

Where this guide conflicts with a technical standard, this guide takes
precedence. Where both are silent, follow the conventions of the surrounding
code.

## Automated checks

| Configuration        | Covers                                                   |
| -------------------- | -------------------------------------------------------- |
| `.editorconfig`      | Encoding, line endings, indentation. Checked in CI.      |
| `.rumdl.toml`        | Markdown layout, applied by `make format`.               |
| `.markdownlint.yaml` | Markdown linting, in editors and other compatible tools. |

Add the formatter and linter for each language the project uses.

## Conventions

The rules below are illustrative. Replace them with the project's own, and
delete any section that has none.

### Naming

- Modules MUST be named after the domain concept they own, using the term given
  in the [glossary](../design/glossary.md), eg. `invoicing`, not
  `billing-utils`.

- Database tables MUST be plural and in snake case, eg. `line_items`.

### Code structure

- Code under `src/domain/` MUST NOT import from `src/infrastructure/`.

- Tests MUST mirror the path of the code they cover, eg. `src/orders/refund.ts`
  is tested by `tests/unit/orders/refund.test.ts`.

### Error handling

- Expected failures, such as a declined payment, MUST be returned as values.
  Exceptions are reserved for defects and infrastructure failures.

### User-facing text

- Error messages SHOULD say what the user can do next, not only what went wrong.

- The product name is always written "Product Name", never abbreviated.

### Exemptions

- Generated code under `src/generated/` is exempt from this guide, and MUST NOT
  be edited by hand.
