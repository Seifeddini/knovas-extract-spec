# Changelog — Knovas extraction spec

All notable changes to `schema.json`, `MANIFEST.yaml`, the corpus, and the tooling are recorded here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/) and is tracked independently in `MANIFEST.yaml::spec_version` (schema) and `MANIFEST.yaml::corpus_version` (fixtures).

A **major** spec bump is a breaking change to the JSON contract; every language implementation must be updated before they can claim conformance to the new version.

## [Unreleased]

## [1.1.0] - 2026-07-03

### Added
- `content.tables[]` — optional structured-table array with `{client_table_hint, title, headers, rows, page, bbox}` per detected table. Non-breaking: legacy consumers that ignore the field still validate. Sourced from `PyMuPDF.find_tables()`, `python-docx.doc.tables`, and selectolax `<table>` traversal in `knovas-extract-python`; consumed by Knovas server-side `TableSerializer` to emit `chunk_kind="table_whole"` embedding chunks.
- Hard bounds on `tables[]`: 50 tables/document, 5000 rows/table, 64 columns/table, 1024 chars/cell, 512 chars/header, 512 chars/title. Bounds are security-critical — see the Knovas server's `_validate_tables()` for the fail-closed enforcement contract.
- Note on `client_table_hint`: it is a correlation label only. Downstream consumers (Knovas server) derive their own canonical `table_id` from `(tenant, document, client_hint, index)`; never trust the hint as a security boundary.

## [1.0.0] - 2026-06-25

### Added
- Initial scaffold: `schema.json` v1.0.0, `MANIFEST.yaml`, validation tooling, contributor docs.
- Empty corpus directories for: pdf, docx, msg, eml, html, rtf, txt, md, torture, adversarial.

[Unreleased]: https://github.com/knovas/knovas-extract-spec/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/knovas/knovas-extract-spec/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/knovas/knovas-extract-spec/releases/tag/v1.0.0
