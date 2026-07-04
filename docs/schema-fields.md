# `ExtractionResult` — field semantics

Field-by-field reference for [`schema.json`](../schema.json). When the contract and the prose disagree, the JSON Schema wins; file a PR.

## Top-level

| Field | Type | Required | Notes |
|---|---|---|---|
| `spec_version` | `"X.Y.Z"` | yes | Must match the `spec_version` in the runtime spec the implementation pins. Mismatch → implementation must refuse to publish output. |
| `source` | object | yes | Provenance of the input bytes. **Computed by the extractor**, not parsed from the file. |
| `metadata` | object | yes | Document-level metadata; every field nullable. |
| `content` | object | yes | Extracted text. `text` always present; `pages` / `sections` only when meaningful for the format. |
| `warnings` | string[] | yes | Empty array if none. Used for "macros stripped", "page 7 had unrecognized font", etc. |
| `extractor` | object | yes | Identifies the implementation that produced this result. |

## `source`

| Field | Notes |
|---|---|
| `mime_type` | IANA media type. Detected via header/magic-bytes (libmagic / equivalent). **Never** trust the file extension — polyglot files are real. |
| `sha256` | Hash of the raw input bytes, lowercase hex. Stable identity across implementations. |
| `size_bytes` | Raw input size. Implementations should refuse files exceeding their configured `Limits.max_input_bytes`. |
| `filename` | Original filename if known. Informational only; never used to dispatch. |

## `metadata`

All fields **nullable**. `null` means "the extractor did not find this", not "the document had an empty value". Implementations must not invent values.

| Field | Notes |
|---|---|
| `title`, `author` | Verbatim from document metadata; whitespace-trimmed. |
| `language` | BCP-47 tag if reliably detected (`'de'`, `'en-US'`); otherwise `null`. Implementations may use heuristic language detection. |
| `created`, `modified` | ISO 8601 timestamps. Tolerance ±1 s when comparing across implementations (timezone parsing varies). |
| `page_count` | Pages in the source (NOT in `content.pages` — those may be capped by `Limits`). |
| `word_count` | Whitespace-separated token count of `content.text`. Implementations should compute this themselves rather than trusting source metadata. |
| `extra` | Format-specific keys, namespaced (`pdf:producer`, `docx:revision`, `eml:message_id`). A language implementation **may omit** keys it does not extract; it **must not invent** keys not documented here. |

### Currently allocated `extra` keys

| Namespace | Key | Format |
|---|---|---|
| `pdf:` | `producer`, `creator`, `pdf_version` | PDF |
| `docx:` | `revision`, `template`, `last_printed` | DOCX |
| `eml:` / `msg:` | `message_id`, `from`, `to`, `cc`, `subject_prefix`, `has_attachments` | EML / MSG |
| `html:` | `charset_declared`, `description`, `keywords` | HTML |

Adding a key requires a spec PR.

## `content`

### `text`

- **Always present**, even if empty (e.g. scanned-image PDF with no OCR → empty string + warning).
- **NFC-normalized** (`unicodedata.normalize('NFC', s)`).
- **LF newlines** (`'\n'`), never CRLF, regardless of source.
- **Trailing whitespace stripped** per line.
- **Max one blank line** between paragraphs (`\n{3,}` → `\n\n`).
- No leading/trailing whitespace on the document as a whole.

These rules let `text` compare across languages without per-platform noise.

### `pages` (nullable)

Present only when the format is naturally paginated (PDF, paginated DOCX export). Each entry: `{ "index": 0-based, "text": <same rules as content.text> }`. Sum of `pages[*].text` is **not** required to equal `content.text` (extractors may apply different join logic between pages, e.g. footnote merging).

### `sections` (nullable)

Present only when the document carries heading structure (DOCX `Heading 1..6`, HTML `<h1>..<h6>`, MD `#..######`). Flat list (not nested), in document order. `level` ∈ [1, 6]. Implementations may merge consecutive same-level sections.

### `tables` (nullable, since spec 1.1.0)

Structured tables detected in the document. `null` for formats without table support (RTF, EML, MSG, TXT) or when no tables were detected. Each entry:

- `client_table_hint` (required, string, 1–128 chars) — extractor-supplied identifier for correlation across pipeline stages (e.g. `"pdf_p3_t0"` = PDF page 3, table index 0). **Not a security boundary.** Downstream consumers such as the Knovas server derive their own canonical `table_id` from `(tenant, document, this hint, table_index)` so that malicious clients cannot pick a hint colliding with another tenant's known table.
- `title` (nullable, ≤ 512 chars) — table caption when the source format carries one; otherwise `null`.
- `headers` (array, ≤ 64 entries, each ≤ 512 chars) — column names in left-to-right order.
- `rows` (array, ≤ 5000 entries) — data rows in top-to-bottom order. Each row is an array of cell strings; row length must equal `headers` length (extractors must pad short rows with `""` or omit the row and emit a warning).
- `page` (nullable, integer ≥ 1) — 1-indexed source page for paginated formats.
- `bbox` (nullable, `[x0, y0, x1, y1]`) — bounding box in the source page's coordinate system when available.

Cell values are NFC-normalized per the same canonicalization rules as `content.text`. Extractors MUST truncate cells beyond 1024 characters and emit a warning (`"tables[i].rows[j].[k] truncated"`); this bound prevents pathological memory blowup downstream. Implementations SHOULD sanitize markdown-hostile characters (`|`, `\n`) at the *server* serialization step, not at extraction — preserve source values verbatim (within the length cap).

Per-format support:

| Format | Table extraction | Library |
|---|---|---|
| PDF | supported | PyMuPDF `page.find_tables()` |
| DOCX | supported | `python-docx.doc.tables` (native `w:tbl`) |
| HTML | supported | selectolax `<table>` traversal |
| MD | not supported (v1) | — |
| RTF | not supported | striprtf does not preserve structure |
| EML/MSG/TXT | not supported | no structured tables in these formats |

## `warnings`

Free-form, human-readable strings. Stable prefixes are encouraged for diffability:

- `"macros stripped"` — DOCX/PPTX macros encountered and ignored.
- `"javascript dropped"` — PDF embedded JS encountered and ignored.
- `"page N: unreadable font"` — partial extraction failure.
- `"truncated at <limit>"` — output was capped by `Limits`.

Warnings are part of the contract; adversarial-corpus tests assert specific warnings appear.

## `extractor`

Used by `tooling/diff_extraction.py` to attribute regressions across implementations. Both fields are recorded in nightly soak reports.

| Field | Example |
|---|---|
| `name` | `"knovas-extract-python"` |
| `version` | `"0.1.0"` |
