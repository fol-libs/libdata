# Core DOM, Spans & Primitives

All formats share the types and primitives in `libdata::core`.

## Value Kinds & Arena Layout

`core::Doc` stores every value in a flat `nodes: vec[Node]` arena indexed by `int` (`core::none_id()` is `-1`), paired with a parallel `spans: vec[Span]` vector and `root: int`:

| Constant | Value | Payload |
|---|---:|---|
| `KIND_NULL` | `0` | none |
| `KIND_BOOL` | `1` | `bol_val: bol` |
| `KIND_INT` | `2` | `int_val: int` (signed 64-bit) |
| `KIND_FLT` | `3` | `flt_val: flt` (IEEE-754 `f64`, canonical quiet NaN, `-0.0` sign preserved) |
| `KIND_STR` | `4` | `str_val: str` (or `raw_bytes: vec[u8]` when `is_raw_bytes == true`) |
| `KIND_DATETIME` | `5` | `dt_val: DateTime` (RFC 3339 / TOML 1.0) |
| `KIND_ARRAY` | `6` | `items: vec[int]` |
| `KIND_OBJECT` | `7` | `pairs: vec[Pair]` (source insertion order preserved) |

Empty arrays (`KIND_ARRAY` with `items = {}`) and empty objects (`KIND_OBJECT` with `pairs = {}`) remain strictly distinct across every parser, writer, and equality check.

## Source Spans & Diagnostics

Every `Span { start, end, line, col }` uses 0-based byte offsets (`[start, end)`) into the untouched input buffer and 1-based line/column coordinates.

- `core::span_of([bor]doc, id)` returns the node's `Span` (safely returning `span_empty()` if `track_spans = false` or `id` is out of range).
- `core::key_span_of([bor]doc, obj_id, key)` returns `opt[Span]` for the key token stored on `Pair.key_span`.
- `core::span_merge(a, b)` computes the minimal bounding span covering both `a` and `b`.
- All fallible routines return `T / core::DataError`, carrying `kind: ErrorKind`, `span: Span`, `path: str`, and `message: str`, formatted human-readably via `core::format_error([bor]err)`.

## Zero-Copy Read Accessors & Builders

Read accessors are pure `fun[exp]` routines borrowing `doc[bor]: Doc`:

- Lookup: `kind_of`, `span_of`, `len_of`, `is_null`, `get_key`, `has_key`, `keys_of`, `key_span_of`, `get_at`.
- Typed extraction on any node ID: `as_bool`, `as_int`, `as_flt` (strict `KIND_FLT` only), `as_number` (widens `KIND_INT` or accepts `KIND_FLT`), `as_str`, `as_raw_bytes`, `as_datetime`, `as_array`, `as_object`.
- Object-field convenience getters: `get_bool`, `get_int`, `get_flt`, `get_number`, `get_str`, `get_datetime`, `get_array`, `get_object`.
- Structural equality: `core::doc_eq([bor]a, aid, [bor]b, bid)` (order-independent on object keys).

Arena builders and mutators are `pro[exp]` routines taking `doc[mut, bor]: Doc`:

- `doc_new`, `add_null`, `add_bool`, `add_int`, `add_flt`, `add_str`, `add_raw_bytes`, `add_datetime`, `add_array`, `add_object` (plus `push_*` variants honoring `limits.track_spans`).
- `array_push`, `object_set`, `object_remove`, `clone_subtree`, `clone_subtree_budgeted`.
- Non-recursive `O(n log n)` merge-sort key ordering: `sort_object_keys` (UTF-8 byte order) and `sort_object_keys_jcs` (RFC 8785 UTF-16 code-unit order).

## Numbers, DateTimes & Canonical Binary Codec

- **Numbers (`src/core/number.fol`):** `parse_i64_radix` and `parse_i64_strict` handle exact `i64::MIN` (`-9223372036854775808`) without overflow. `fmt_float_text` and `fmt_float_jcs` produce bit-verified shortest IEEE-754 decimal strings across subnormals (`5e-324`), normal boundaries (`2.2250738585072014e-308`, `1.7976931348623157e308`), and `-0.0`.
- **RFC 3339 DateTimes (`src/core/datetime.fol`):** `datetime_parse`, `datetime_validate`, `datetime_format`, and `datetime_eq` cover `OffsetDateTime`, `LocalDateTime`, `LocalDate`, and `LocalTime` with Gregorian leap-year rules (`2024-02-29` and `2000-02-29` valid; `2023-02-29` and `2100-02-29` rejected), leap second `60`, nanosecond precision (`0..999_999_999`), and offsets `-1439..1439`.
- **Canonical Binary (`src/core/canonical.fol`):** `to_canonical_bytes` and `from_canonical_bytes` encode all 8 node kinds (including `KIND_DATETIME`, raw non-UTF-8 byte strings, and deterministically sorted object keys) under `core::Limits`.

## Formal `thm` Invariants

`src/core/invariants.fol` statically proves 5 core arithmetic invariants checked on every `oslo make check`:

- `span_len_nonneg`: valid spans always have non-negative byte length.
- `span_merge_preserves_bounds`: merging two in-bounds spans stays in-bounds.
- `push_yields_valid_id`: pushing onto an arena of length `count >= 0` produces a valid `NodeId`.
- `surrogate_cp_in_supplementary_range`: joining any valid high/low UTF-16 surrogate pair yields a supplementary Unicode scalar in `[0x10000, 0x10FFFF]`.
- `depth_step_bounded`: incrementing `depth < max_depth` never exceeds `max_depth`.
