# JSON, JSONC, JSON5, JCS & Streaming

`libdata::json` provides strict RFC 8259 parsing by default, opt-in JSONC and JSON5 presets, canonical RFC 8785 (JCS) formatting, and a zero-copy streaming pull parser (`JsonReader`).

## Parsing Modes & Presets

| Preset | Features Enabled |
|---|---|
| `json::opts_strict()` | Strict RFC 8259: rejects comments, trailing commas, leading zeros, unescaped control bytes `0x00..0x1F`, unpaired UTF-16 surrogates, UTF-8 BOM, and duplicate object keys (`DupKeyPolicy::Reject`). |
| `json::opts_jsonc()` | Enables `//` line comments, `/* ... */` block comments, trailing commas, and UTF-8 BOM stripping. |
| `json::opts_json5()` | Full JSON5 v1.0.0: comments, trailing commas, single-quoted strings, multiline `\<LF>` continuations, `\xXX`/`\v`/`\0`/`\'`, unquoted ECMAScript identifier keys, hex integers (`0xDEAD`), `.5`/`5.`/`+5`, `Infinity`, `-Infinity`, and `NaN`. |

Duplicate object keys are controlled by `opts.duplicate_keys` (`DupKeyPolicy::Reject`, `LastWins`, `FirstWins`, or `CollectArray`). Integers within signed 64-bit bounds stay `KIND_INT`; decimal integers overflowing `i64` promote to `KIND_FLT` (failing with `ErrorKind::InvalidNumber` if `f64` overflows to infinity).

```fol
use data: pkg = {"libdata"};

pro[] parse_json5_example(src: str): data::core::Doc / data::core::DataError = {
    var opts: data::json::JsonOpts = data::json::opts_json5();
    var doc: data::core::Doc = data::json::parse_with(src, [bor]opts) || report;
    return doc;
};
```

## Formatting & RFC 8785 JCS

- `json::format([bor]doc, id)` — compact RFC 8259 output.
- `json::format_pretty([bor]doc, id)` — indented output (`indent = 2`).
- `json::format_canonical([bor]doc, id)` — RFC 8785 JSON Canonicalization Scheme (JCS): compact output, object keys sorted by UTF-16 code units (`U+10000` precedes `U+E000`), ECMAScript shortest float formatting (`-0.0` normalized to `0`, `1.0` to `1`, `1e21` to `1e+21`), and minimal string escapes.
- `json::format_with([bor]doc, id, [bor]opts)` / `json::write_json([bor]doc, id, [bor]opts, [mut, bor]out)` — supports `sort_keys`, `escape_html` (escaping `<`, `>`, `&` as `\u003c`, `\u003e`, `\u0026`), `trailing_newline`, and incremental `max_encoded_bytes` enforcement.

`NaN` and `Infinity` fail with `ErrorKind::UnsupportedInFormat`, `KIND_DATETIME` emits as a quoted RFC 3339 string, and invalid UTF-8 `raw_bytes` fail with `ErrorKind::InvalidUtf8`.

## Streaming Pull Parser (`JsonReader`)

`JsonReader` shares the same borrowed-source lexer (`src[bor]: vec[u8]` + `JsonPos`) as the DOM parser with `O(1)` memory per token and an iterative depth stack enforcing `opts.limits.max_depth`:

```fol
use data: pkg = {"libdata"};

pro[] find_keep_field(payload: str): int / data::core::DataError = {
    var[mut] r: data::json::JsonReader = data::json::reader_new(payload, data::json::opts_strict());
    while (true) {
        var ev: data::json::JsonEventSpan = data::json::next_event([mut, bor]r) || report;
        when(ev.event) {
            is(data::json::JsonEvent::Key(k)) {
                if (k == "skip") {
                    data::json::skip_value([mut, bor]r) || report;
                };
            }
            is(data::json::JsonEvent::Int(v)) {
                return v;
            }
            is(data::json::JsonEvent::Eof) {
                return 0;
            }
            * {}
        };
    };
    return 0;
};
```
