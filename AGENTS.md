# Agent Guide

This repository is a documentation-only project for the API Blueprint
specification, tutorials, and examples. There is no build system or test suite.

## Repo layout

- `README.md`: project overview and entry points.
- `API Blueprint Specification.md`: language specification.
- `Tutorial.md`, `Advanced Tutorial.md`: learning materials.
- `Glossary of Terms.md`: terminology.
- `examples/`: end-to-end example blueprints.
- `assets/`: images referenced by documentation.

## Editing guidelines

- Keep changes focused and in-place; avoid reorganizing files without need.
- Preserve existing prose tone and formatting.
- Use Markdown fenced blocks with the existing language hints:
  - `apib` for API Blueprint examples.
  - `json`, `http`, or `bash` when appropriate.
- Prefer relative links. For files with spaces, match the existing link style
  (URL-encoded spaces like `Advanced%20Tutorial.md` in README).
- When adding images, place them in `assets/` and link with a relative path.

## Checks

There are no automated tests. Manually review the edited Markdown for typos,
broken links, and formatting consistency.
