# Query, Patch, Merge & Diff

## RFC 6901 JSON Pointer (`libdata::query`)

JSON Pointer provides exact path addressing across any `core::Doc` regardless of the format it was parsed from:

- `pointer_escape(token)` (`~` → `~0`, `/` → `~1`) and single-pass `pointer_unescape(token)` (`~1` → `/`, `~0` → `~`, so `~01` decodes to `"~1"`, rejecting invalid `~` sequences with `ErrorKind::InvalidPointer`).
- `pointer_parse(ptr)` splits `/`-prefixed pointers (`""` returns empty token list).
- `pointer_get([bor]doc, root, ptr)` and `pointer_exists([bor]doc, root, ptr)` enforce strict RFC 6901 array indices (`"0"` or `[1-9][0-9]*`, rejecting `"01"` and `"-"` on read).
- `pointer_set([mut, bor]doc, root, ptr, val_id)` updates object keys/array elements or appends via `"/-"`; `pointer_insert_at` inserts into arrays shifting elements right (for RFC 6902 `add`); `pointer_remove` removes an object key or array element and returns its node ID.

## RFC 9535 JSONPath (`libdata::query`)

- `path_compile(expr)` compiles expressions starting with `$` into a reusable `JsonPath` with strict compile-time syntax validation (`ErrorKind::InvalidPath` on trailing tokens, malformed numbers, trailing union commas, or invalid escapes):
  - Child `.name` / `['name']` (decoding `\uXXXX` with UTF-16 surrogate pairs, `\b`, `\f`, `\n`, `\r`, `\t`, `\'`, `\"`, `\\`, `\/`), index `[0]` / `[-1]`, wildcard `.*` / `[*]`.
  - Slices `[start:end:step]` with positive or negative bounds and reverse steps (`[::-1]`).
  - Recursive descent `..name`, `..*`, and full bracketed descendants `$..[0]`, `$..[-1]`, `$..[0:2]`, `$..[0, 2]`, `$..['a', 'b']`, `$..[*]`, `$..[?...]`.
  - Name/index unions `['a','b']` / `[0,2]`.
  - Full compound filter AST supporting `||` < `&&` < unary `!` < `(...)`, singular query paths (`@`, `@.a.b`, `@['a']['b']`, `@[0]`, and root `$` paths), existence tests (`[?@.isbn]`, `[?!@.isbn]`), and all 6 comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`) with exact mathematical JSON numeric equality (`1 == 1.0`).
- `path_query([bor]doc, root, [bor]path)` returns matching `vec[int]` node IDs; `path_query_matches` returns `vec[QueryMatch]` pairing each `node_id` with its normalized RFC 6901 `pointer`; `query([bor]doc, root, expr)` compiles and runs in one call.

## RFC 7396 Merge Patch & RFC 6902 JSON Patch (`libdata::merge`)

- **Merge Patch (`merge::merge_patch` & `merge::merge_patch_with_limits`):** implements RFC 7396 verbatim — non-object patches replace the target; object patches recursively merge into objects (stripping `null`-valued keys even inside newly added nested patch objects). `merge_patch_with_limits` enforces full `core::Limits` (`max_depth`, `max_nodes`, `max_bytes`, `max_keys_per_object`); `merge_patch` includes an internal recursion guard (`depth < 1024`).
- **JSON Patch (`merge::apply_patch` & `merge::apply_patch_with_limits`):** executes `PatchOp` arrays (`Add`, `Remove`, `Replace`, `Move`, `Copy`, `Test`) **atomically** on a cloned `Doc` under `core::Limits` (defaulting to `limits_default()` in `apply_patch`), leaving `target` untouched if any operation fails (`ErrorKind::PatchTestFailed`, `ErrorKind::InvalidPointer` on moving into a proper child, or `ErrorKind::LimitNodes`/`LimitBytes` on exponential `copy` bombs). `Test` enforces RFC 6902 §4.6 mathematical numeric equality (`1 == 1.0`, `-0.0 == 0`, `9007199254740993 != 9007199254740992.0`, `"1" != 1`). Convert to/from JSON DOM arrays with `patch_from_doc` and `patch_to_doc`.

## Deep Merge & Structural Diff (`libdata::merge`)

- **`merge::deep_merge([bor]base, [bor]overlay, [bor]opts)`:** merges two documents under `MergeOpts { array_strategy, null_deletes_key, limits }`, supporting 4 `ArrayMerge` strategies:
  - `Replace` — overlay array replaces base array.
  - `Append` — concatenates base and overlay items.
  - `ConcatUnique` — appends overlay items not structurally `doc_eq` to an existing item.
  - `MergeByIndex` — recursively merges elements pairwise by index and preserves any trailing elements.
- **`merge::diff([bor]a, [bor]b)` & `merge::diff_to_patch([bor]a, [bor]b)`:** computes structural `DiffEntry` records (`Added`, `Removed`, `Replaced`) and generates an RFC 6902 `vec[PatchOp]` emitting array additions in ascending order and removals in descending order so `apply_patch(a, diff_to_patch(a, b))` is always structurally `doc_eq` to `b`.

```fol
use data: pkg = {"libdata"};

pro[] patch_roundtrip(a_json: str, b_json: str): bol / data::core::DataError = {
    var da: data::core::Doc = data::json::parse(a_json) || report;
    var db: data::core::Doc = data::json::parse(b_json) || report;
    var ops: vec[data::merge::PatchOp] = data::merge::diff_to_patch([bor]da, [bor]db);
    var patched: data::core::Doc = data::merge::apply_patch([bor]da, [bor]ops) || report;
    return data::core::doc_eq([bor]patched, patched.root, [bor]db, db.root);
};
```
