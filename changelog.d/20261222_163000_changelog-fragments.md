### Changed

- A generated package records each change as a file in `changelog.d/` instead of
  an entry under `## [Unreleased]` in `CHANGELOG.md`, and its Prepare Release
  collects those files into the new version's section. It arrives with
  `changelog.d/`, an empty `## [Unreleased]`, `[tool.scriv]` in its
  `pyproject.toml`, and the rule in its `AGENTS.md`. Generated workflows call
  the shared workflows at v0.8.0, which does the collecting, and their
  `pull_request` triggers include `ready_for_review`, so marking a draft ready
  starts its checks.
- This template records its own changes the same way: add a file to
  `changelog.d/` and leave `CHANGELOG.md` alone.
