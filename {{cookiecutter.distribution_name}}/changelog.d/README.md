# Changelog fragments

Record each change as a file in this directory. Never edit `CHANGELOG.md`: two
pull requests that both add a line there conflict, and two that each add a file
here do not.

Create one with `uvx --from "scriv[toml]" scriv create`, or by hand as
`changelog.d/<yyyymmdd>_<hhmmss>_<short-name>.md`:

```markdown
### Fixed

- The sign-in page no longer fails with `TemplateDoesNotExist`.
```

Use one heading per file: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`
or `Security`. Write each bullet for someone deciding whether to upgrade: what
changed for them and what they have to do about it, not which files moved.

Prepare Release collects every file here into a section for the new version in
`CHANGELOG.md` and deletes them. This README is left alone.
