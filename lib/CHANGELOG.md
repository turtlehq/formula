# Changelog

All notable changes to `formula` are recorded here. The format follows
Keep a Changelog; versions use SemVer.

## 0.1.0 — 2026-12-28

First published package: **formula-core v1, Blood profile** (see `SPEC.md`).
Independent of Trellis; Trellis consumes it as a dependency.

### Added

- Three dialects — `.KernelFn` (`$fn(...)` call trees, dotted fields, string
  literals, `fn($x) => ...` lambdas), `.CmsBrace` (numeric infix with
  `{field}` refs) and `.PbCompat` (arithmetic, comparisons, lazy `&&`/`||`/`!`,
  strings/bools/null, `@field`/`@request.*`, bare calls mapped to `$name`).
- Arena AST (`Formula { nodes, root }`), `parse` / `parse_with`, and
  `serialize` round-trip in each dialect.
- Evaluation entry points: `evaluate`, `evaluate_in`, `evaluate_tracked`,
  `evaluate_tracked_in`, `evaluate_report`, `run`, `run_in`; lazy `$if` and
  `Value.Err` propagation.
- Nested `Value` (`Null`, `Bool`, `Num`, `Str`, `Obj`, `List`, `Err`) and
  `Context` (record, request, links, lambda locals) with `Context.project`.
- `$get(id, path)` link lookup with pure `@id` hops and per-hop
  `link:<id>.<path>` dependency tracking; inline-object `$get`; `resolve_dep`.
- Frozen v1 `Registry` (`$add`, `$sub`, `$mul`, `$div`, `$if`, `$gt`, `$eq`,
  `$round`, `$concat`) with non-shadowing host overlay, per-builtin fuel cost,
  and opt-in list/lambda helpers (`register_lists`: `$sum`, `$count`, `$avg`,
  `$min`, `$max`, `$at`, `$in`, `$pluck`, `$join`, `$map`, `$filter`, `$any`,
  `$all`).
- `Limits { max_depth, fuel }` parse/eval budgets and `EvalReport` cost
  metrics; byte-span `Error { kind, span }` with `error_kind_name` /
  `error_text`.
- Static `inspect` (`AstInfo { fields, calls }`), JSON helpers `parse_json` /
  `to_json`, and `classify_pb_compat`.
- JS-style number formatting (`number_to_str`) verified against a small
  representative set.

### Deferred

- TS debug `tokenize` helper (arena AST + spans replace it).
- Full TS corpus parity for number/coercion edge cases (hex strings in
  `to_number` remain NaN).
