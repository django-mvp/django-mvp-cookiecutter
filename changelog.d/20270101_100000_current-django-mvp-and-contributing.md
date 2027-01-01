### Added

- A generated package has a `CONTRIBUTING.md` that follows django-mvp's: setup, running the demo, tests, code quality, the pull request process, component development and recording a change. Its "What we accept" section is a placeholder for the package author to fill in.

### Changed

- A generated package requires `django-mvp>=0.54.0,<0.55`. It was `>=0.42.1,<0.43`.
- The generated demo sets `page_lead` on its overview page, which is what django-mvp calls the attribute that used to be `page_subtitle`.
- The generated demo settings no longer register the dock renderer django-mvp removed, and list `daisy_cotton` directly below `mvp` as django-mvp's getting-started guide does.
