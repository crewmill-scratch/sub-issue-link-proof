# Plan: one settings page

Owners see every setting on one page.

```crewmill-tasks
version: 1
epic: SET
wave: factory
tasks:
  - key: read-model
    title: Read the settings through one module
    role: backend
    size: M
    acceptance:
      - Every settings read goes through the module.
  - key: settings-page
    title: Show the settings on one page
    role: frontend
    size: S
    depends: [read-model]
    acceptance:
      - The page lists every setting with its source.
  - key: docs
    title: Document the settings page
    role: backend
    size: S
    depends: [settings-page, read-model]
    acceptance:
      - The guide shows the page.
```
