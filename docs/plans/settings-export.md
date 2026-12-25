# Plan: export the settings

Owners export every setting as one file.

```crewmill-tasks
version: 1
epic: EXP
wave: factory
tasks:
  - key: export-model
    title: Collect the settings for export
    role: backend
    size: S
    acceptance:
      - Every setting is in the export.
  - key: export-button
    title: Export the settings from the page
    role: frontend
    size: S
    depends: [export-model]
    acceptance:
      - The page offers the export.
```
