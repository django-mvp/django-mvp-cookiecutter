# Contributing to {{ cookiecutter.distribution_name }}

Thank you for your interest in contributing to {{ cookiecutter.distribution_name }}! This guide will help you get started.

## Core Principles

This project follows the rules in [CONSTITUTION.md](CONSTITUTION.md). Please read it before contributing,
together with the standards it makes binding:

- [Testing standards](docs/contributing/standards/testing.md): what gets a test and what does not,
  the test-first cycle, test structure and fixtures, and the coverage floors.
- [Code documentation standards](docs/contributing/standards/code-documentation.md): docstrings,
  component annotations and comments.
- [Django standards](docs/contributing/standards/django.md): where code lives, and when a new
  abstraction is worth adding.
- [Documentation standards](docs/contributing/standards/documentation.md): what a documentation
  page covers and how it is written.

## What we accept

<!--
  The package author fills this section in before the first release. Say which
  pull requests are welcome as they are, which need an approved issue first, and
  which are declined, so a contributor knows before writing code. Delete this
  comment when done. The headings below are the ones django-mvp's own
  CONTRIBUTING.md uses; keep the ones that apply.
-->

**Welcome straight away:**

- A fix for a bug, where the package doesn't do what its documentation or a specification says. Include a test that fails without the fix.
- A correction to the documentation.
- *(Add what else this package takes without discussion.)*

**Needs an approved issue first.** *(Describe the changes that need one, for example a new or changed setting, component attribute or slot, or any change to how something is meant to behave. Open an issue and wait for a maintainer to approve it before you write code.)*

**Improvements.** *(Say how a change that leaves the public surface and the output identical is treated.)*

**Not accepted:**

- *(List what this package declines, for example refactors with no linked issue, or options that serve a single project.)*

**Why an issue or pull request may be closed:**

- It is already fixed on `main`.
- It duplicates another.
- It can't be reproduced on `main`.
- *(Add the reasons that apply here.)*

## Development Setup

1. Clone the repository
2. Install dependencies with [uv](https://docs.astral.sh/uv/):

   ```bash
   uv sync
   ```

3. Run tests to verify setup:

   ```bash
   uv run pytest
   ```

### Run the demo

The repository holds a demo project that shows the package's components on django-mvp's
application shell. Create its database, fill it with the sign-in accounts, then start it:

```bash
uv run python manage.py migrate
uv run python manage.py seed_demo
uv run python manage.py runserver
```

`seed_demo` prints the accounts it creates: `regular.user@example.com`,
`staff.user@example.com` and `super.user@example.com`, each with the password `password`.
The demo is never deployed, and nothing in it is distributed with the package.

## Testing Requirements

Every component and every page the demo serves is tested against the rendered output, because
a Cotton component that cannot be resolved renders as empty output rather than raising.

```bash
# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov={{ cookiecutter.import_name }}

# Run one test file
uv run pytest tests/test_smoke.py

# Run with verbose output
uv run pytest -xvs
```

## Code Quality

Before submitting a pull request:

1. **Run tests:**

   ```bash
   uv run pytest
   ```

2. **Run linting and formatting.** The hooks run the linter, the formatter and the template
   formatter together:

   ```bash
   uv run pre-commit run --all-files
   ```

3. **Type-check:**

   ```bash
   uv run mypy
   ```

## Pull Request Process

1. Create a feature branch from `main`
2. Write a failing test for the behaviour, then the code that makes it pass
3. Update documentation
4. Run all quality checks
5. Submit a PR with:
   - A clear description of changes
   - A link to any related issues
   - Confirmation that tests pass
   - A note on any breaking changes

## Component Development

Components live at
`{{ cookiecutter.import_name }}/templates/cotton/{{ cookiecutter.import_name }}/<name>.html`, and the tag is
`<c-{{ cookiecutter.import_name }}.<name>>`. When creating or modifying one:

1. **Use snake_case for filenames:** `data_field.html`
2. **Annotate the component** with its `@description`, `@prop` and `@slot` lines, as the
   code documentation standards describe
3. **Provide default values** for optional `c-vars`
4. **Use semantic HTML** with appropriate ARIA attributes
5. **Test the markup the component publishes:** its element, classes, attributes and slots

## Questions?

- Check the [constitution](CONSTITUTION.md) for project rules
- Read the *Scope & philosophy* section of the [README](README.md) for what belongs here
- See [GOALS.md](GOALS.md) for the directions the package is working toward
- Review existing components and tests for examples
- Open an issue for discussion

Thank you for contributing!

## Recording a change

Record each change as a file in `changelog.d/` instead of editing `CHANGELOG.md`. Run `uvx --from "scriv[toml]" scriv create` (the `[tool.scriv]` settings are in `pyproject.toml`), or add the file by hand: a Markdown file with a `### Added`, `### Changed`, `### Deprecated`, `### Removed`, `### Fixed` or `### Security` heading and one bullet for the change. The release collects the files into `CHANGELOG.md`.
