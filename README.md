# libdata

Pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`, zero external dependencies beyond bundled `std`) structured text data library providing a single arena-backed, span-preserving DOM, streaming pull readers, canonical formatters, query engines, and structural patch/merge/diff primitives across **JSON (RFC 8259)**, **JSONC / JSON5**, **TOML 1.0**, **YAML 1.2.2 Core Schema**, **INI**, and **CSV / TSV (RFC 4180)**.

## Modules

`libdata` uses a strict acyclic module DAG with zero `ali[exp]` nominal wrappers — every submodule operates directly on `libdata::core::Doc`, `Span`, `DateTime`, `Limits`, and `DataError`.

| Module | Scope |
|---|---|
| `libdata::core` | Arena `Doc`/`Node`/`Pair`, `Span` & per-key `key_span`, RFC 3339 `DateTime`, `Limits`/`Budget`, typed accessors (`get_key`, `num_cmp_int_flt`), IEEE-754 shortest & RFC 8785 JCS ES6 float formatting, canonical binary codec (`'b'`/`'D'` tags, dup-key rejection), and 5 `thm` proofs. |
| `libdata::json` | Strict RFC 8259, JSONC, JSON5, compact/pretty/HTML-safe/RFC 8785 JCS writers, and O(1)-memory streaming `JsonReader` (`next_event`, `skip_value`). |
| `libdata::toml` | Full TOML v1.0.0 parser (two-phase immutability arena with dotted-key depth bounds, all 4 string forms, `0x`/`0o`/`0b` ints, all 4 RFC 3339 `DateTime` kinds, key/value spans) and section/inline emitter. |
| `libdata::yaml` | YAML 1.2.2 Core Schema parser (strict EOL/doc boundaries, collection tag validation `!!seq`/`!!map`, key anchors) & multi-document streams (`---`/`...`), `|`/`>` block scalars, bounded `&anchor`/`*alias` expansion, and C1/LS/PS/BOM-safe emitter. |
| `libdata::ini` | Sectioned & nested `[a.b]` INI parser/emitter with `;`/`#` comments, `=`/`:` delimiters, quoted values, indent-aware continuations (`.gitconfig`-safe), optional typed scalars, and all 4 `DupKeyPolicy` modes. |
| `libdata::csv` | Character-level RFC 4180 streaming `CsvReader`, `CsvTable`, DOM `parse_doc` (duplicate-header rejection & container budgeting), multiline quoted fields, ragged-row policy, and comment/`trim_ws`-safe CSV/TSV writers. |
| `libdata::query` | RFC 6901 JSON Pointer (`pointer_get`/`set`/`remove`/`exists`/`escape`/`unescape`) and RFC 9535 JSONPath (`path_compile`, `path_query`, `path_query_matches`, `query`) with compound `&&`/`||`/`!`/`(...)` filters and `$..[...]` bracketed descendants. |
| `libdata::merge` | RFC 7396 `merge_patch` / `merge_patch_with_limits`, RFC 6902 atomic `apply_patch` / `apply_patch_with_limits` (with §4.6 numeric equality), configurable `deep_merge` (4 `ArrayMerge` strategies), and structural `diff` / `diff_to_patch`. |
| `libdata` (root) | Unified `detect_format`, `parse`, `parse_with_limits`, `format`, and `convert` across all 8 `core::Format` variants. |

## Installation

In `build.fol`:

```fol
build.add_dep({
    alias = "libdata",
    source = "git",
    target = "git+https://github.com/fol-libs/libdata.git",
    version = "tag:v0.1.0",
});
```

## Quick Example

```fol
use std: pkg = {"std"};
use data: pkg = {"libdata"};

pro[] example(): non / data::core::DataError = {
    var cfg: str = "[tun]\nname = \"vine0\"\nprefix_len = 33\n";
    var doc: data::core::Doc = data::toml::parse(cfg) || report;
    var tun: int = data::core::get_key([bor]doc, doc.root, "tun");

    // Exact key and value source spans for downstream diagnostics.
    var plen_id: int = data::core::get_key([bor]doc, tun, "prefix_len");
    var val_span: data::core::Span = data::core::span_of([bor]doc, plen_id);
    when(data::core::key_span_of([bor]doc, tun, "prefix_len")) {
        on(key_span) {
            std::io::echo_str("key line: " + std::fmt::int_to_str(key_span.line));
        }
        * {}
    };
    std::io::echo_str("val col: " + std::fmt::int_to_str(val_span.col));

    // Cross-format conversion and RFC 6901 JSON Pointer lookup.
    var as_json: str = data::convert(data::core::Format::Toml, data::core::Format::Json, cfg, true) || report;
    var jdoc: data::core::Doc = data::json::parse(as_json) || report;
    var name_id: int = data::query::pointer_get([bor]jdoc, jdoc.root, "/tun/name") || report;
    when(data::core::as_str([bor]jdoc, name_id)) {
        on(name) { std::io::echo_str(name); }
        * {}
    };
    return;
};
```

## Hardening & Limits

Every parser, writer, and merge operation accepts `core::Limits` (`limits_default()`, `limits_strict()`, `limits_luna()`):

- `max_depth` (`128` default): checked before every recursive/stack step (`ErrorKind::LimitDepth`).
- `max_bytes` (`16 MiB`), `max_nodes` (`500,000`), `max_keys_per_object` (`65,536`), `max_encoded_bytes` (`64 MiB`).
- `max_alias_expansions` (`1,000`) & `max_alias_ratio` (`100`): defeats YAML billion-laughs bombs (`ErrorKind::LimitAlias`) alongside active-stack cycle detection (`ErrorKind::CyclicAlias`); `apply_patch_with_limits` / `merge_patch_with_limits` defeat RFC 6902 `copy` bombs (`ErrorKind::LimitNodes` / `LimitBytes`).
- Strict UTF-8 validation (`ErrorKind::InvalidUtf8`), UTF-16 surrogate pair enforcement (`ErrorKind::InvalidUnicode`), and optional `track_spans = false` for bulk ingestion.

## Commands

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL files
oslo make check     # typecheck and verify formal thm proofs
oslo make test      # run conformance, fuzz, and security test suite
oslo make verify    # fmt-check + check + test
oslo make build     # build static library into .fol/install/lib/liblibdata.a
```

## Documentation & Attribution

- Full user guide and API reference: [`book/`](book/src/SUMMARY.md)
- Standards, conformance suites, and attributions: [`ACKNOWLEDGMENT.md`](ACKNOWLEDGMENT.md)

## License

MIT. See [LICENSE](LICENSE).
