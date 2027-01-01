# Overview & Architecture

`libdata` is a pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`, zero external dependencies beyond bundled `std`) structured text data library designed as the single structured-data foundation for the FOL ecosystem.

## Design Pillars

- **One Shared Arena DOM (`libdata::core::Doc`):** JSON, JSONC, JSON5, TOML 1.0, YAML 1.2.2, INI, and CSV/TSV all parse into the exact same flat, arena-indexed tree (`vec[Node]` + parallel `vec[Span]`), enabling zero-friction cross-format conversion, uniform typed accessors, querying, patching, merging, and diffing.
- **Exact Source Spans:** Every parsed node records `Span { start, end, line, col }` and every object entry records its own `Pair.key_span`, allowing downstream config validators and diagnostic printers to underline both offending keys and values.
- **Streaming Where Needed:** Large JSON streams (`json::JsonReader`) and multi-megabyte CSV/TSV files (`csv::CsvReader`) can be read with `O(1)` memory overhead per record without building a full DOM.
- **Hardened by Default:** Unified `core::Limits` enforce depth, input byte, node count, object key count, encoded output byte, and YAML alias-expansion caps.

## Strict Acyclic Module DAG

In FOL `0.8.x`, `ali[exp]` creates a distinct nominal type rather than a transparent alias, and folder packages cannot import upward circularly. `libdata` avoids both pitfalls with a strict acyclic DAG and zero `ali[exp]` wrappers:

```text
std  (bundled FOL standard library)
 ▲
src/core/          Canonical types (Doc, Node, Pair, Span, DateTime, Limits,
 ▲                 DataError, Format) + accessors, builders, UTF-8/float/datetime
 │                 primitives, canonical binary codec, formal `thm` proofs.
 ├── src/json/     RFC 8259, JSONC, JSON5, RFC 8785 JCS, streaming JsonReader
 ├── src/toml/     TOML v1.0.0 two-phase arena parser & section/inline emitter
 ├── src/yaml/     YAML 1.2.2 Core Schema single/multi-doc parser & emitter
 ├── src/ini/      Sectioned/nested INI parser & emitter
 ├── src/csv/      RFC 4180 CSV/TSV streaming CsvReader, CsvTable & DOM
 ├── src/query/    RFC 6901 JSON Pointer & RFC 9535 JSONPath (compound filters, $..[...])
 └── src/merge/    RFC 7396 Merge Patch, RFC 6902 JSON Patch, deep_merge, diff
 ▲                 (src/merge/ imports ../core and ../query acyclically)
src/lib.fol        Re-exports all 8 submodules via `use[exp]` + unified facade
```

## Unified Root Facade

The root package `libdata` re-exports all eight submodules and provides format-agnostic entry points:

- `libdata::detect_format(filename: str, sample: str): opt[core::Format]` — inspects the filename extension case-insensitively (`.json`, `.jsonc`, `.json5`, `.toml`, `.yaml`, `.yml`, `.ini`, `.cfg`, `.conf`, `.csv`, `.tsv`) and falls back to BOM/whitespace-aware content sniffing.
- `libdata::parse(fmt: core::Format, text: str): core::Doc / core::DataError`
- `libdata::parse_with_limits(fmt: core::Format, text: str, limits[bor]: core::Limits): core::Doc / core::DataError`
- `libdata::format(fmt: core::Format, doc[bor]: core::Doc, pretty: bol): str / core::DataError`
- `libdata::convert(from: core::Format, to: core::Format, text: str, pretty: bol): str / core::DataError`

```fol
use data: pkg = {"libdata"};

pro[] convert_config(toml_src: str): str / data::core::DataError = {
    var out: str = data::convert(
        data::core::Format::Toml,
        data::core::Format::Json,
        toml_src,
        true,
    ) || report;
    return out;
};
```
