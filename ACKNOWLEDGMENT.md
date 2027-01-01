# Acknowledgments

`libdata` is a pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`) structured text data
library with zero external dependencies beyond bundled `std`. Its grammars,
edge-case semantics, security hardening, and conformance test matrices are
grounded in the following published standards, conformance suites, and reference
designs.

## Published Standards & Specifications

- **RFC 8259** — *The JavaScript Object Notation (JSON) Data Interchange Format*
  (IETF, T. Bray, 2017): strict default JSON grammar, UTF-8 encoding, number
  grammar, and UTF-16 surrogate pair rules.
- **RFC 8785** — *JSON Canonicalization Scheme (JCS)* (IETF, A. Rundgren,
  B. Jordan, S. Erdtman, 2020): deterministic UTF-16 code-unit property sorting,
  ECMAScript-compatible shortest number formatting, and `-0.0` normalization.
- **JSON5 Specification v1.0.0** (https://spec.json5.org/) & **VS Code JSONC**
  conventions: line/block comments, trailing commas, single-quoted and multiline
  strings, unquoted ECMAScript identifier keys, hexadecimal integers, and
  `Infinity`/`NaN` literals.
- **TOML v1.0.0 Specification** (https://toml.io/en/v1.0.0, T. Preston-Werner &
  contributors): full TOML 1.0 grammar, table/super-table/dotted-key/inline-table
  immutability rules, and RFC 3339 date/time variants.
- **YAML 1.2.2 Specification** (https://yaml.org/spec/1.2.2/, O. Ben-Kiki,
  C. Evans, I. döt Net): block/flow collections, literal/folded block scalars
  with chomping and explicit indentation, document streams (`---`/`...`),
  anchors/aliases, and Core Schema (§10.3) tag resolution.
- **RFC 3339** — *Date and Time on the Internet: Timestamps* (IETF, G. Klyne &
  C. Newman, 2002): Gregorian calendar validation, leap-year and leap-second
  rules, and timezone offset formatting.
- **Unix / systemd / git-config INI conventions**: sectioned and nested
  `[section]` headers, `;`/`#` comments, `=`/`:` delimiters, quoted values,
  line continuations, and multi-value key collection policies.
- **RFC 4180** — *Common Format and MIME Type for Comma-Separated Values (CSV)
  Files* (IETF, Y. Shafranovich, 2005) & **IANA `text/tab-separated-values`**:
  doubled-quote escaping, multiline quoted fields, and streaming record parsing.
- **RFC 6901** — *JavaScript Object Notation (JSON) Pointer* (IETF, P. Bryan,
  K. Zyp, M. Nottingham, 2013): `~0`/`~1` escaping order, strict array indices,
  and `-` append semantics.
- **RFC 9535** — *JSONPath: Query Expressions for JSON* (IETF, S. Gössner,
  G. Normington, C. Bormann, 2024): child/index/wildcard/slice/descendant/union
  selectors, filter expressions, and normalized pointer output.
- **RFC 7396** — *JSON Merge Patch* (IETF, P. Hoffman & J. Snell, 2014):
  recursive object merging and `null`-key deletion semantics.
- **RFC 6902** — *JavaScript Object Notation (JSON) Patch* (IETF, P. Bryan &
  M. Nottingham, 2013): atomic `add`/`remove`/`replace`/`move`/`copy`/`test`
  patch operations and official Appendix A test vectors.

## Conformance Suites & Design Inspiration

- **[`nst/JSONTestSuite`](https://github.com/nst/JSONTestSuite)** (MIT, Nicolas
  Seriot): `y_*`, `n_*`, and `i_*` JSON parser conformance edge cases.
- **[`toml-lang/toml-test`](https://github.com/toml-lang/toml-test)** (MIT,
  TOML contributors): v1.0.0 valid and invalid grammar and table-immutability
  edge cases.
- **[`yaml/yaml-test-suite`](https://github.com/yaml/yaml-test-suite)** (MIT,
  YAML contributors): YAML 1.2.2 Core Schema, block scalar, and multi-document
  edge cases.
- **[`serde-rs/json`](https://github.com/serde-rs/json)** &
  **[`toml-rs/toml`](https://github.com/toml-rs/toml)** (MIT / Apache-2.0):
  ergonomic typed value accessors and diagnostic span conventions.
- **`libluna`** (`fol-libs/libluna`, MIT) & **`libvine`** (`libzig/libvine`,
  MIT): proven FOL `0.8.x` arena DOM, two-phase TOML table arena, IEEE-754
  shortest float round-trip ideas, canonical binary encoding, and downstream
  operator-config key/value span diagnostic requirements.
