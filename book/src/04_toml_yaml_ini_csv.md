# TOML 1.0, YAML 1.2.2, INI & CSV/TSV

## TOML v1.0.0 (`libdata::toml`)

`libdata::toml` implements a two-phase `TomlArena` parser and section-grouped emitter adhering strictly to TOML v1.0.0:

- **Keys & Tables:** bare (`A-Za-z0-9_-`), quoted basic/literal (including empty `""`/`''`), and dotted keys (depth-checked against `limits.max_depth`); `[table]`, implicit super-tables (definable later via `[super]` or extendable via dotted keys in parent tables), `[[array_of_tables]]` with nested sub-tables, and strictly single-line immutable inline tables `{ k = v }` (supporting internal dotted keys, rejecting trailing commas and newlines).
- **Redefinition Rules:** rejects duplicate keys, reopening dotted-key tables as `[table]`, extending explicitly defined `[table]` headers via dotted keys, reopening dotted-extended implicit super-tables as `[table]`, reopening closed inline tables, and conflicting static arrays vs `[[array_of_tables]]`.
- **Strings & Scalars:** basic `"..."`, multiline basic `"""..."""` (first-newline trim, line-ending backslash trimming, up to 2 trailing quotes, rejecting 6 consecutive quotes), literal `'...'`, multiline literal `'''...'''`, strict bare-CR (`\r`) rejection, Unicode scalar validation (forbidding surrogates), decimal/`0x`/`0o`/`0b` ints with validated `_` separators, `inf`/`-inf`/`nan`, and all 4 RFC 3339 `DateTime` variants stored as `KIND_DATETIME`.
- **Emission:** `toml::format`, `toml::format_with`, and `toml::write_toml` support `sort_keys`, `prefer_multiline` (automatically disabled inside inline tables), and `inline_max_keys`. `KIND_NULL` and non-object roots return `ErrorKind::UnsupportedInFormat`.

## YAML 1.2.2 Core Schema (`libdata::yaml`)

`libdata::yaml` implements YAML 1.2.2 Core Schema (§10.3) for single and multi-document streams:

- **Strict EOL & Document Boundaries:** every scalar, flow collection, alias, and `...` terminator requires EOL or EOF (after optional whitespace/comment), and every document asserts EOF, `---`, or `...` after its root node (`ErrorKind::Syntax` on malformed indentation or trailing tokens).
- **Collections, Anchors & Tags:** block mappings (`key: value`, explicit `? key` / `: value`, and key anchors/tags such as `&k foo: bar`), block sequences (`- item`, same-indent sequences under mapping keys, compact nested `- &item a: 1` and `- &item\n  a: 1`), and multiline flow mappings/sequences (`{ &k a: 1 }`, `[1, 2,]`, rejecting empty elements like `[1, , 2]`). Explicit collection tags (`!!seq`, `!!map`) and scalar tags (`!!str`, `!!int`, `!!float`, `!!bool`, `!!null`) are validated against node kind (`ErrorKind::TypeMismatch` on mismatch).
- **Scalars:** plain, single-quoted (`''`), double-quoted (full YAML 1.2 escapes + UTF-16 surrogate pairs + `\<LF>` folding), and literal (`|`) / folded (`>`) block scalars with strip (`-`), clip, and keep (`+`) chomping, explicit indentation digits (`1..9`), and space-only more-indented line preservation.
- **Core Schema & Emitter Safety:** `null`/`Null`/`NULL`/`~`/empty → `KIND_NULL`; `true`/`false` variants → `KIND_BOOL`; decimal/`0o`/`0x` → `KIND_INT` (`010` is decimal `10`); `.inf`/`-.inf`/`.nan` and trailing-dot floats (`1.`, `1.e2`) → `KIND_FLT`. Legacy YAML 1.1 words (`yes`/`no`/`on`/`off`/`y`/`n`) remain `KIND_STR` on parse and are quoted on emit when `quote_yaml11_booleans = true`. The writer quotes `"..."` / `"---"`, emits explicit indent indicators (`|2`) when the first non-empty line starts with a space, and escapes C1 controls (`U+0085` as `\N`, others as `\u00XX`), `U+2028` (`\L`), `U+2029` (`\P`), and `U+FEFF` (`\uFEFF`).
- **Multi-Document Streams:** `yaml::parse_all`, `yaml::parse_all_with`, and `yaml::format_all` handle `---` / `...` streams and `%YAML 1.2` / `%TAG` directives with document-scoped anchors.

## INI (`libdata::ini`)

`libdata::ini` supports Unix, systemd, and `.gitconfig`-style INI files via `IniOpts` and `IniFmtOpts`:

- Root keys (`allow_root_keys`), `[section]` headers, and optional nested section splitting (`nested_section_sep = "."` turns `[db.primary]` into nested objects).
- `;` and `#` comments (never stripped inside quoted `"..."` / `'...'` values), optional `:` key/value delimiter (`allow_colon_delimiter`), trailing `\` and strictly more-indented multiline continuations (`allow_multiline`, so `.gitconfig`-style uniformly indented keys parse as distinct entries), optional `typed_scalars`, and all 4 `DupKeyPolicy` modes (`LastWins` default; `CollectArray` collects repeated keys into `KIND_ARRAY`). Empty arrays return `ErrorKind::UnsupportedInFormat` on emit.

## CSV & TSV (`libdata::csv`)

`libdata::csv` provides RFC 4180 compliant character-level parsing and minimal-quoting emission:

- **Streaming (`CsvReader`):** `csv::reader_new(text, opts)` + `csv::next_row([mut, bor]r)` preserves embedded delimiters, doubled quotes `""`, embedded `\n` and `\r\n` inside quoted fields, and trailing empty fields (`a,b,`) while recording exact `Span`s per field.
- **Table & DOM APIs:** `csv::parse_table` enforces uniform column counts unless `opts.allow_ragged = true` and preserves raw header rows; `csv::parse_doc` returns an Array of Objects when `has_header = true` (rejecting duplicate header names with `ErrorKind::DuplicateKey`) or an Array of Arrays when `false`, charging all DOM scalar and container nodes against `opts.limits`.
- **Presets & Writers:** `csv::opts_csv()` (comma) and `csv::opts_tsv()` (tab) pair with `csv::write_row`, `csv::format_table`, and `csv::format_doc`, quoting fields that contain delimiters/quotes/newlines, start with `opts.comment`, or have leading/trailing trim whitespace under `opts.trim_ws = true`.
