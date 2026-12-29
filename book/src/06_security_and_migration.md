# Security Hardening & Migration

## Resource Budgets & DoS Protections

All parsers, encoders, canonical binary codecs, `apply_patch_with_limits` / `apply_patch`, `merge_patch_with_limits`, and `deep_merge` accept `core::Limits`:

| Limit Field | `limits_default()` | `limits_strict()` | `limits_luna()` | Error Kind |
|---|---:|---:|---:|---|
| `max_depth` | `128` | `64` | `512` | `LimitDepth` |
| `max_bytes` | `16 MiB` | `1 MiB` | `64 MiB` | `LimitBytes` |
| `max_nodes` | `500,000` | `65,536` | `1,000,000` | `LimitNodes` |
| `max_keys_per_object` | `65,536` | `4,096` | `262,144` | `LimitKeys` |
| `max_encoded_bytes` | `64 MiB` | `4 MiB` | `64 MiB` | `LimitBytes` |
| `max_alias_expansions` | `1,000` | `128` | `1,000` | `LimitAlias` |
| `max_alias_ratio` | `100` | `20` | `100` | `LimitAlias` |
| `track_spans` | `true` | `true` | `false` | — |

### Threat Mitigations

- **Deep Nesting Stack Overflow:** Every recursive parser/writer/merger, TOML dotted-key descent, and the iterative `JsonReader` stack checks `depth < limits.max_depth` before descending (backed by `thm depth_step_bounded`); internal tree helpers (`clone_subtree`, `doc_eq`, `sort_object_keys`, `merge_patch`, `diff`, JSONPath descendants) enforce hard recursion ceilings (`1024`).
- **YAML Billion-Laughs & Cycles:** An `active_anchors` stack catches self-referential and nested cyclic aliases immediately (`ErrorKind::CyclicAlias`). Every node cloned by `*alias` is charged via `core::clone_subtree_budgeted(..., as_alias = true, ...)` against both `max_alias_expansions` and `max(4096, input_bytes * max_alias_ratio)` (`ErrorKind::LimitAlias`).
- **JSON Patch `copy` Bombs & Merge Expansion:** `merge::apply_patch_with_limits` (and `apply_patch` via `limits_default()`) and `merge::merge_patch_with_limits` clone subtrees through `core::clone_subtree_budgeted`, terminating exponential `copy` chains immediately with `ErrorKind::LimitNodes` or `ErrorKind::LimitBytes`.
- **Canonical Binary & CSV Integrity:** `core::from_canonical_bytes` enforces `Limits` and rejects duplicate object keys (`ErrorKind::DuplicateKey`); `csv::parse_doc` rejects duplicate headers (`ErrorKind::DuplicateKey`) and charges all DOM scalar and container nodes against `Limits`.
- **UTF-8 & Surrogate Hardening:** Input bytes are validated via `core::validate_utf8` (rejecting overlong encodings, truncated sequences, CESU-8 surrogates, and scalars `> 0x10FFFF`). JSON/JSON5/YAML/JSONPath `\uXXXX` escapes reject unpaired surrogates; TOML `\uXXXX`/`\UXXXXXXXX` forbids the entire surrogate range `0xD800..0xDFFF`; YAML writers escape C1 control characters (`U+0080..U+009F`), `U+2028`, `U+2029`, and `U+FEFF`.
- **Sorting Pathology:** Key sorting uses non-recursive bottom-up `O(n log n)` merge sort (`sort_pairs_utf8` / `sort_pairs_utf16`) immune to quicksort worst-case inputs.

## Ecosystem Migration Guide

### Migrating `libluna`

1. Depend on `libdata` in `libluna/build.fol` and configure codecs with `data::core::limits_luna()` (`max_depth = 512`, `max_bytes = 64 MiB`, `track_spans = false`).
2. Replace `libluna`'s embedded JSON, TOML, YAML, INI, and canonical binary routines with `data::json::*`, `data::toml::*`, `data::yaml::*`, `data::ini::*`, and `data::core::{to_canonical_bytes, from_canonical_bytes}`.
3. Keep only a thin Lua `Value` ↔ `data::core::Doc` bridge using `add_raw_bytes` for arbitrary non-UTF-8 Lua byte strings and distinguishing empty arrays (`KIND_ARRAY`) from empty maps (`KIND_OBJECT`).

### Migrating `libvine` Operator Configs

Parse operator TOML files with `data::toml::parse(raw)`, inspect tables (`[node]`, `[tun]`, `[[bootstrap_peers]]`, `[[allowed_peers]]`, `[policy]`) via `core::get_key`/`core::get_str`/`core::get_int`/`core::get_bool`, and attach both `core::key_span_of` (for unknown keys) and `core::span_of` (for out-of-range values like `prefix_len = 33`) directly to diagnostic reports.

### Other Downstream Consumers

- **`libconf`:** layered TOML/JSONC/JSON5/YAML/INI loading + `merge::deep_merge` + provenance spans.
- **`librpcs` / `libhttp`:** strict `json::parse_with` / `json::JsonReader` with `core::limits_strict()`.
- **`liblogs`:** high-throughput NDJSON emission via `json::write_json` into a reused `vec[u8]` buffer.
- **`libmark`:** YAML (`---`) and TOML (`+++`) frontmatter parsing into `core::Doc`.
