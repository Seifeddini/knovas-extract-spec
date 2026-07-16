# Changelog — Knovas extraction spec

All notable changes to `schema.json`, `MANIFEST.yaml`, the corpus, and the tooling are recorded here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows [SemVer](https://semver.org/) and is tracked independently in `MANIFEST.yaml::spec_version` (schema) and `MANIFEST.yaml::corpus_version` (fixtures).

A **major** spec bump is a breaking change to the JSON contract; every language implementation must be updated before they can claim conformance to the new version.

## [Unreleased]

## [1.3.0] — 2026-07-16

Reconciles the published contract with the fields the reference implementation
(`knovas-extract-python` ≥ 0.2.0) has been emitting since 1.1.0. All additions
are **optional** — a 1.0.0-shaped output still validates — so this is a
minor bump, not a breaking change.

### Added
- `source.path` (nullable string) — caller-supplied source path, stored verbatim
  as metadata; never opened or used for MIME detection. (1.2.0)
- `content.pages[].line_start` / `line_end` and `content.sections[].line_start` /
  `line_end` (nullable integers) — 1-based line coordinates into `content.text`. (1.2.0)
- `content.markdown` (nullable string) — sanitized whole-document Markdown,
  emitted only on caller opt-in. (1.2.0)
- `content.sentences` (nullable array) — deterministic sentence tokenization with
  exact char/line coordinates and page/section back-pointers, emitted only on
  caller opt-in. (1.2.0)
- `content.tables` (nullable array) — structured tables (`client_table_hint`,
  `title`, `headers`, `rows`, `page`, `bbox`). (1.1.0)

### Fixed
- Previously `schema.json` was pinned at 1.0.0 while implementations emitted the
  fields above, so conformant output failed schema validation. The schema now
  matches the 1.3.0 contract emitted by `knovas-extract-python`.

[Unreleased]: https://github.com/knovas/KnowledgeBase/compare/develop...HEAD
[1.3.0]: https://github.com/knovas/KnowledgeBase/releases/tag/spec-v1.3.0
