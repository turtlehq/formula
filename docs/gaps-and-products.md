# Gaps and products · computable linked data

What the Blood formula evaluator does not do yet, how each gap would be
closed, and the two products that fall naturally out of the current slice.

Written 2026-12-28, after the seven-gap adoption pass. Companion visual aid:
`../../rug/formula-evaluator-gaps_aid.html` (interactive toggles for every
item below).

## Where we are

`lib/formula.blood` (package `formula`, zero dependencies, 25 library
tests + 23 spike tests) implements formula-core v1 (Blood profile) as a
Blood implementation, plus seven adopted extensions:

- Nested `Value.Obj(Map)` / `Value.List(Vec)` context with single-element
  unwrap, instead of the original flat key map.
- Arena AST: `Formula { nodes: Vec<Expr>, root: NodeId }`.
- JS-compatible number formatting (compact shortest + shaping).
- Dependency extraction (`evaluate_tracked` → `(Value, Deps)`).
- Lazy `$if` and failures as values (`Value.Err`).
- Byte-span `Error { kind, span }` and a versioned `Registry`
  (frozen v1 + host overlay, no shadowing).
- Parse/eval budgets (`Limits { max_depth, fuel }`).

Deliberate divergences from the TS v1 core: lazy `$if` (TS evaluates all
args), `Value.Err` propagation (TS throws/aborts), spans and budgets
(no TS equivalent). `classifyPbCompat` is ported as `classify_pb_compat`;
TS's debug `tokenize` is deliberately not ported (arena AST + spans replace it).

---

## Gap 1 · Cross-node links

**Today.** `Field { path: Vec<str> }` resolves by walking `.Obj` maps only.
`{customerId}` yields the id string; nothing follows it.

**Fix shape.**

- *Adapter-first (no core change):* the host hydrates linked objects into
  `Context` before evaluation, so formulas stay `@customer.tier`.
  Cross-node dependencies then need a qualified dep key — e.g.
  `link:customer:c_42.tier` instead of `record.customer.tier` — so an edit
  to customer `c_42` invalidates the order.
- *If links resolve lazily:* a resolver cannot be captured by a `Builtin`
  (stored closures cannot capture), so it must travel through evaluation:
  either a `links` map on `Context` (`Context.set_link(kind, id, Value)`)
  or a parameter threaded through `eval_node` / `call_builtin` like `reg`.
  Small mechanical change, but it turns `evaluate` from "pure over plain
  data" into "pure over data + lookup table" — still deterministic if the
  adapter freezes the lookup table per pass.
- Cheap pre-pass available today: collect every `Field` path from
  `Formula.nodes` and hydrate one hop; `evaluate_tracked` then reports
  what was actually read.

**Hard part:** scheduling, not parsing.

**Spike status (2026-12-28):** landed. `Context.set_link(id, value)` stores
hydrated records; core `$get(id, path)` walks dotted paths, follows pure
`{"@id": …}` reference hops through the link table, and records qualified deps
per hop (`link:<id>.<path>`); `Sheet.set_link` recomputes link consumers +
downstream computed fields. `spikes/linked.blood` adds the JSON-LD adapter:
`parse_json`, `Graph.add_json`, and `Graph.context` hydrate `"@id"` nodes and
embedded nodes automatically from JSON text. Write-back landed: `to_json`
(compact JSON renderer), `Graph.set_field`, `Graph.write_computed` (writes a
sheet's non-`Err` properties into a node), `Graph.to_json` (`@graph` snapshot
that round-trips through `add_json`), and `merge_computed(record_json, sheet)`
(merges computed properties into record JSON). Still open: network fetch of
remote graphs.

## Gap 2 · List operations

**Today.** `Value.List(Vec<Value>)` exists, but there are no aggregates or
indexing; `to_number(List)` → NaN, `$eq` on lists → false, and
`resolve_field` calls `unwrap_single`, so a one-element list becomes its
element before any builtin sees it.

**Fix shape.**

- Aggregates (`$sum`, `$count`, `$avg`, `$min`, `$max`, `$at`, `$in`) fit
  the `Registry` signature as-is:
  `fn(view Vec<Value>, view Context) -> Value from {}`.
- Blocker: **where unwrap happens.** `$sum(@lineItems)` breaks at exactly
  one element because resolution already turned the list into an object.
  Moving single-element unwrap from `resolve_field` into the
  coercion/display boundary (`to_number`, `value_to_str`, comparison)
  keeps lists intact for aggregates while preserving scalar behavior for
  `@items + 1`.
- Nested aggregates (`@lineItems.price`) and `filter`/`map` need either
  field-aware builtins (`$sum_field(@lineItems, "price")`) or lambdas.
  Lambdas are a language addition; field-aware builtins are cheap.
- Performance note: `lookup_key` clones the whole list on every read.
  Fine for dozen-item lists; thousands of rows would want borrowed lookup.

**Spike status (2026-12-28):** landed. Single-element unwrap moved out of
`resolve_field` into `to_number`, `value_to_str`, `strict_eq`, `is_truthy`.
Host overlay list helpers (`Registry.register_lists`): `$sum`, `$count`,
`$avg`, `$min`, `$max`, `$at`, `$in`, `$pluck`, `$join` — composable, e.g.
`$sum($pluck($lineItems, "amount"))`. Lambdas landed (`fn($x) => ...`) for
`$map`, `$filter`, `$any`, `$all`; kernel-fn also understands dotted paths
(`$customer.tier`) and `$get(inline_object, "path")`. Still open: deeper
property-path aggregates (use a lambda).

## Gap 3 · Boolean logic and strings outside `kernel-fn`

**Today.** `kernel-fn` has `$gt/$eq/$if/$concat` and string literals.
`pb-compat` is arithmetic-only by contract (`@a > 2` is a parse error);
`cms-brace` is numeric infix only. A "rich" CMS formula gets classified
into `kernel-fn` — that classifier (`classifyPbCompat`) was not ported.

**Fix shape.**

- No new IR needed: desugar in the parser. `a > b` → `Call("$gt", …)`;
  `a && b` → `$if(a, b, false)` (short-circuits because `$if` is lazy);
  `a || b` → `$if(a, true, b)`; `!a` → `$if(a, false, true)`;
  `a == b` → `$eq`. Add `$ne/$lt/$le/$ge` to v1 or the host registry.
- Allow string literals in the pb tokenizer (`Expr.Str` already exists).
- Catch: serialization round-trip. `@a > 2` parsed to `$gt(@a, 2)`
  serializes back as `$gt(@a, 2)`, not the original text. If stored
  expressions must round-trip unchanged, keep comparison/boolean node
  variants or make the serializer dialect-aware.

**Spike status (2026-12-28):** landed, choosing explicit IR nodes over
desugaring: `Cmp { op: CmpOp, .. }`, `And`, `Or`, `Not` evaluate with lazy
short-circuit and serialize back to infix (round-trip tested). `pb-compat`
accepts strings, `true`/`false`/`null`, `== != < <= > >=`, `&& || !`.
`classify_pb_compat` ports the TS `classifyPbCompat` labels. Binary ops are
now left-associative. Strings no longer trip the pb fence (new
`UnterminatedString` error with span); `$` refs are still fenced.
`<`/`>`/`<=`/`>=` compare strings lexicographically and everything else
numerically. Runtime `Value.Err` for unknown functions now carries the call
span (`Expr::Call.span`). Bare calls in pb syntax (`round(...)`,
`concat(...)`, host builtins) parse to `$name` calls and serialize back bare;
the `concat()` fence was removed. The TS classifier still labels any call
"rich" (parity). `tokenize` is deliberately not ported (AST + spans replace
it).

## Gap 4 · Dates, regex, string slicing

**Today.** No date type; strings support only `$concat`; no regex.

**Fix shape — registry, with one caveat each.**

- **Dates:** ISO strings or epoch day numbers (`Value.Num`) with host
  builtins (`$days_between`, `$date_add`, `$format_date`). "Now" must
  come from context or be pinned by the host — `$now()` is the classic
  determinism leak. Epoch days cover ordering without a new variant.
- **Regex:** `pkg/regex` behind `$matches(s, pattern)`. Fuel counts
  nodes, not work inside a builtin, so a catastrophic regex is one fuel
  unit; per-builtin caps are needed.
- **String slicing:** pure and cheap — register `$slice/$upper/$lower/$trim`,
  or grow frozen v1 if standardization is wanted.

## Gap 5 · Row/cell scale, not graph-wide queries

**Today.** Every field read clones the root map, clones each object/list
along the path, and clones builtin results (`clone_value(fun(...))`).
Fuel limits node count, not data size. The tool is shaped for "parse once,
evaluate per record".

**Fine today:** `Formula` is reusable across rows; `Deps` gives the
invalidation graph; budgets bound a single bad formula.

**Redesign needed for graph-wide:** borrowed lookups instead of
clone-per-step, batch/columnar evaluation, indexed joins, plan cache
keyed by canonical formula. That is a query engine, not this package.

---

## Product A · Computed properties on JSON/JSON-LD records

**The loop:** a record carries formula strings per property; reading
computes derived properties; editing a source field recomputes only
properties whose `Deps` contain that field.

**Maps to the slice:**

- `cms-brace` / `kernel-fn` are the property formulas; `serialize` is the
  canonical stored form.
- Parse each formula once into its arena `Formula`; reuse across reads.
- `evaluate_tracked` populates the invalidation index (field → formulas).
- `Value.Err` per property: one broken formula errors in its cell, not
  the whole record.
- Nested `Obj`/`List` + unwrap already match JSON-LD shapes.
- **MVP that ships today:** nested embedded records, numeric/conditional/
  string properties, per-property errors, deps-driven recompute.
  Computed-on-computed just adds field names to dep sets (with cycle
  detection in the scheduler).

**Add beyond the slice:**

1. Record-store adapter: load record → build `Context`, write/render
   computed values back.
2. Scheduler: deps index, topological order, cycle error.
3. Link hydration (Gap 1) + qualified dep keys.
4. Aggregate builtins (Gap 2) once a property sums child rows.
5. Cache key: canonical formula string + record revision (or dependency
   value hash).

**Spike status (2026-12-28):** implemented in `spikes/computed.blood` + `spikes/linked.blood`
(24 tests total, `blood run` and `blood run linked.main` workbenches). Covers:
parse-once arena per rule, topological order with cycle detection,
`evaluate_tracked` runtime-dep invalidation (including lazy `$if` branch
tracking), per-property `Value.Err`, static `inspect` (fields/calls), link
consumers via `Sheet.set_link`, list aggregates as computed properties, and
JSON-LD `@id` hydration via `linked.Graph`, record-store write-back
(`Graph.write_computed`, `merge_computed`, `to_json`), and cross-process cache
(`Sheet.snapshot` → JSON of values + canonical formulas + dep keys/values;
`Sheet.new_cached` reuses a property only when its canonical formula and all
current dep values match, skipping `Err` properties so they retry). Cache key
is canonical formula + dependency values. List lambdas (`$map`, `$filter`,
`$any`, `$all`) are available for rules.

## Product B · Safe formula sandbox for generated expressions

**The loop:** an LLM or user writes an expression → host validates →
runs against an explicit context and registry → returns `Value` or a
structured error the author can act on.

**Maps to the slice:**

- `parse` never executes code; `Error { kind, span }` is the feedback
  signal for editor underlines and model retries.
- `evaluate_in(...)` takes a host `Registry`; only registered helpers
  exist. `v1` is frozen; host names cannot shadow it.
- `Limits` caps nesting and work; `Value.Err` returns failures as data.
- `serialize` canonicalizes accepted formulas; `evaluate_tracked` shows
  what fields the formula actually reads.
- **Security move before eval:** walk parsed `nodes`, collect every
  `Field` path and `Call` name, reject fields/functions outside the
  allow-list, then build a `Context` with only allowed fields. Today the
  sandbox stops *code* injection, not *data* over-read.

**Add beyond the slice:**

1. **Static AST inspection API** — walk `Formula.nodes` collecting field
   paths and call names. Unlocks hydration planning, allow-listing, and
   validation in both products. Cheapest shared addition.
2. **Exact kernel-fn spans** — currently approximate (`0..len` on trimmed
   substrings); infix spans are exact. This is the dialect models are
   most likely to write.
3. **`EvalReport`** — fuel used / depth reached alongside the value, for
   pricing and throttling.
4. **Richer pb/cms grammar** (Gap 3) if authors write `@a > 2 && @b`.
5. **Cost limits for builtins** (regex especially).

---

## Takeaway

Both products are shippable today on the pure nested-record slice.
Cross-node links and list aggregates are the two gaps that matter for
"computable linked data", and both have a clean seam: a resolver/dep key
for links, and moving single-element unwrap out of field resolution for
aggregates. The shared first move is a small AST walker over
`Formula.nodes` to list fields and calls without evaluating.
