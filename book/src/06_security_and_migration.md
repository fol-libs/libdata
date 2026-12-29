# Security Hardening & Migration

## Resource Budgets & DoS Protections

All parsers, encoders, canonical binary codecs, and `deep_merge` accept `core::Limits`:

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

- **Deep Nesting Stack Overflow:** Every recursive parser/writer/merger and the iterative `JsonReader` stack checks `depth < limits.max_depth` before descending (backed by `thm depth_step_bounded`).
- **YAML Billion-Laughs & Cycles:** An `active_anchors` stack catches self-referential and nested cyclic aliases immediately (`ErrorKind::CyclicAlias`). Every node cloned by `*alias` is charged via `core::clone_subtree_budgeted(..., as_alias = true, ...)` against both `max_alias_expansions` and `max(4096, input_bytes * max_alias_ratio)` (`ErrorKind::LimitAlias`).
- **UTF-8 & Surrogate Hardening:** Input bytes are validated via `core::validate_utf8` (rejecting overlong encodings, truncated sequences, CESU-8 surrogates, and scalars `> 0x10FFFF`). JSON/JSON5/YAML double-quoted `\uXXXX` escapes reject unpaired surrogates (`ErrorKind::InvalidUnicode`); TOML `\uXXXX`/`\UXXXXXXXX` forbids the entire surrogate range `0xD800..0xDFFF`.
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
