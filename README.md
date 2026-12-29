# formula — a formula evaluator in Blood

A zero-dependency Blood workspace for **formula-core v1 (Blood profile)**: a
parse → evaluate → serialize evaluator with three surface dialects
(`kernel-fn`, `cms-brace`, `pb-compat`), nested JSON context, dependency
tracking, lazy conditionals, structured errors with byte spans, and parse/eval
budgets. It was extracted from Trellis and now stands on its own; Trellis
consumes it as an ordinary dependency.

**Status:** 0.1.0 packaged (`formula`, tagged `v0.1.0`), with the
Product A computed-properties + JSON-LD spikes, the cross-process sheet cache,
Product B sandbox, and kernel-fn list lambdas. `blood check` clean, `blood lint`
0 findings, 48 tests passing.

- Library docs: [lib/README.md](lib/README.md) · [lib/SPEC.md](lib/SPEC.md) ·
  [lib/CHANGELOG.md](lib/CHANGELOG.md)
- Remaining gaps and product directions:
  [docs/gaps-and-products.md](docs/gaps-and-products.md)
- Packaging pass record: [docs/publishing-pass.md](docs/publishing-pass.md)
- Interactive visual aid: `../rug/formula-evaluator-gaps_aid.html`

## Run it

From the workspace root (`formula/`):

```sh
blood check
blood lint
blood test                # 48 tests across lib + spikes
blood run demo.main       # dialect tour: all three dialects, deps, registry, budgets
blood run computed.main   # computed-properties workbench (Product A)
blood run linked.main     # JSON-LD linked-records workbench
blood run cache.main      # cross-process sheet cache workbench
blood run sandbox.main    # safe formula sandbox workbench (Product B)
```

`blood run` with no entry needs a package context; pass one of the entries
above or run inside a member folder.

## Layout

- `workspace.blood` — workspace root pinning toolchain `0.0.25`, members
  `lib`, `demo`, `spikes`.
- `lib/` — package **`formula`** (`caps: []`):
  - `formula.blood` — library only (no tests, no `main`).
  - `formula_tests.blood` — 25 library tests.
  - `package.blood`, `README.md`, `SPEC.md`, `CHANGELOG.md`, `LICENSE`.
- `demo/` — package **`formula.demo`** (`entry: "demo.main"`, `caps: [.Stdio]`,
  depends on `formula`): dialect tour.
- `spikes/` — package **`formula.spikes`** (`caps: [.Stdio]`, depends on
  `formula`):
  - `computed.blood` — Product A: `Sheet`, `Rule`, `EngineError` + 11 tests
    and the `computed.main` workbench, including the cross-process cache.
  - `linked.blood` — JSON-LD `@id` hydration + write-back adapter: `Graph`,
    `Graph.context`, `Graph.write_computed`, `Graph.to_json`,
    `merge_computed` + 7 tests and the `linked.main` workbench.
  - `cache.blood` — `cache.main` workbench: process A snapshot → process B
    all-cached restore → process C partial recompute after an edit.
  - `sandbox.blood` — Product B: `Policy`, `Report`, `SandboxError`, `run` +
    5 tests and the `sandbox.main` workbench.
- `docs/` — gap analysis and publishing-pass record.

## Library quickstart

See [lib/README.md](lib/README.md) for install and the full API. The core
surface is:

```blood
let ctx = formula.Context.new()
ctx.set("price", .List([.Num(12.5)]))        // single-element list unwraps on coercion
ctx.set("quantity", .Num(4.0))

formula.run("{price} * {quantity}", ctx, .CmsBrace)?          // .Num(50)
formula.run(r"$mul($price, $quantity)", ctx, .KernelFn)?      // .Num(50)
formula.run(r"$if(true, 10, $nope())", ctx, .KernelFn)?        // .Num(10) — lazy
formula.run(r"$add(1, $nope())", ctx, .KernelFn)?              // .Err(UnknownFunction("$nope"))
```

Consumer install (from Git tag):

```sh
blood pkg add github:turtlehq/formula@v0.1.0 --path lib --name formula
blood pkg lock
```

## Dialects

| Tag | Surface | Parse entry |
|-----|---------|-------------|
| `kernel-fn` | `$mul($a, $b)`, `$customer.tier`, `$map($xs, fn($x) => $x.amount)` | Function calls + dotted `$field` refs, string literals, lambdas |
| `cms-brace` | `{field} * 2` | Infix numeric + single-key `{name}` refs |
| `pb-compat` | `@field * 2`, `@role == "admin" && @price > 10`, `round(@price, 2)` | Infix arithmetic + comparisons (`== != < <= > >=`) + lazy `&& \|\| !` + strings/bools/null + bare calls mapped to `$name` (`round`, `concat`, host builtins) + `@name` / `@request.*`; rejects `$` refs |

## Semantics vs the TS core

Semantics label: **formula-core v1, Blood profile** (full grammar and
coercion tables in [lib/SPEC.md](lib/SPEC.md)).

- **Lazy `$if`** — only the taken branch evaluates (TS evaluates all args).
- **Failures as values** — `Value.Err(Error)` propagates through ops instead
  of aborting (TS throws). Unknown functions return `Value.Err` with the call
  span; bare lambdas return `LambdaNotCallable`.
- **Spans + budgets** — every parse error carries a byte `Span`; `Limits
  { max_depth, fuel }` bounds parse and eval. `Registry.register_cost` charges
  extra fuel per host builtin call (default 1); `evaluate_report` returns
  `EvalReport { value, deps, fuel_used, max_depth }`.
- **Arena AST** — `Formula { nodes: Vec<Expr>, root: NodeId }`.
- **Registry** — frozen v1 builtins plus a host overlay; host names cannot
  shadow v1.
- **Richer `pb-compat`** — comparisons, lazy `&&`/`||`/`!`, and string/bool/null
  literals are explicit IR nodes (`Cmp`, `And`, `Or`, `Not`) so `serialize`
  round-trips. Binary operators are left-associative. `<`/`>`/`<=`/`>=` compare
  strings lexicographically and everything else numerically.
  `classify_pb_compat` mirrors the TS `classifyPbCompat` labels
  (`cms-numeric` / `rich` / `invalid`). TS's debug `tokenize` is deliberately
  not ported.
- **List extensions** (host overlay via `Registry.register_lists`): `$sum`,
  `$count`, `$avg`, `$min`, `$max`, `$at`, `$in`, `$pluck`, `$join`, plus
  lambdas for `$map`, `$filter`, `$any`, `$all`
  (`$map($items, fn($x) => $x.amount)`; field-string forms like
  `$map($items, "amount")` still work). Nested lambdas keep outer locals;
  lambda-local fields are skipped by `inspect` and dependency tracking, and
  lambdas serialize/parse round-trip. Single-element list unwrap happens at
  coercion/display boundaries (`to_number`, `value_to_str`, `strict_eq`,
  `is_truthy`), so aggregates see real lists.
- **Kernel-fn paths** — dotted fields (`$customer.tier`) resolve like
  pb-compat nested paths; `$get(object, "path")` reads inline objects as well
  as hydrated links (string ids go through the link table).
- **Links** — `Context.set_link(id, value)` hydrates cross-node records; core
  `$get(id, path)` reads them and records qualified dependencies
  (`link:<id>.<path>`). `evaluate_tracked_in` accepts a custom registry.
- **JSON** — `parse_json` / `to_json` convert between JSON text and `Value`
  (the `linked` spike builds JSON-LD hydration and write-back on them).

JS number formatting is verified on a representative value set, not the full
TS corpus; `to_number` does not parse hex strings.

## Computed-properties spike (Product A, `spikes/computed.blood`)

- `Rule { property, dialect, expr }` — computed properties in any of the three
  dialects; each rule is parsed **once** into an arena `Formula`.
- `Sheet.new(ctx, rules)` — topologically orders computed-on-computed fields
  (cycles fail `EngineError.Cycle`), evaluates the initial pass with
  `evaluate_tracked`, and stores computed values back into the context.
- `Sheet.set_field(field, value)` — applies a source edit and recomputes only
  properties whose runtime `Deps` (transitively) include it; untouched
  properties stay `cached`. Lazy `$if` branches are tracked correctly.
- `Sheet.set_link(id, value)` — replaces a hydrated linked record and
  recomputes only `link:<id>` consumers.
- List aggregates work as computed properties: `$sum($pluck($lineItems,
  "amount"))`, `$count($lineItems)`.
- Values are per-property: one formula returning `Value.Err` does not blank the
  rest of the record.
- Static `inspect` returns `fields` (`FieldRef` with scope/path/key) and
  `calls` without evaluating.
- `Sheet` accessors: `value`, `text_of`, `status_of`, `deps_of`, `fields_of`,
  `calls_of`, `last_recomputed`, `names`, `len`.
- Cross-process cache: `Sheet.snapshot()` renders evaluated values plus each
  property's canonical formula, runtime dep keys and current dep values as
  compact JSON. `Sheet.new_cached(base, rules, snapshot)` reuses a property
  only when its canonical formula and every current dependency value match;
  reused ones get status `cached`, the rest evaluate and appear in
  `last_recomputed`. `Err` properties are skipped in snapshots and retried.
  Malformed snapshots fail `EngineError.BadCache`. The host persists the
  snapshot string between processes.

## JSON-LD link adapter (`spikes/linked.blood`)

- `parse_json(text)` converts JSON text to `formula.Value`.
- `Graph.new()`, `Graph.add(node)`, `Graph.add_json(text)` — store full nodes
  keyed by `"@id"` (one node, an array, or `{"@graph": [...]}`). Pure
  `{"@id": …}` reference stubs are skipped, never overwrite a full node.
- `Graph.context(g, record_json)` — hydrates every graph node into
  `Context.links`, registers embedded full nodes found in the record, and
  sets top-level record fields. Reference fields stay as `{"@id": …}`.
- `$get($customer, "tier")` accepts a reference object, id string, or number;
  dotted paths resolve through pure reference hops (`$get("org_1", "owner.tier")`
  follows `org_1.owner = {"@id": "c_42"}` and reads `c_42.tier`). Every hop is
  recorded as a qualified dep (`link:org_1.owner.tier`, `link:c_42.tier`), so
  `Sheet.set_link` recomputes exactly the affected properties.
- Write-back: `formula.to_json(value)` renders compact JSON
  (single-element lists stay arrays, non-finite numbers and `Err` become
  `null`, strings escaped); `Graph.set_field(id, field, value)` updates one
  stored node field; `Graph.write_computed(id, sheet)` writes a sheet's
  non-`Err` computed properties into a node and returns how many were written;
  `Graph.to_json()` renders `{"@graph":[...]}` (round-trips through
  `add_json`); `merge_computed(record_json, sheet)` merges computed properties
  into record JSON while preserving source fields.

## Safe formula sandbox (`spikes/sandbox.blood`)

- `Policy.new()` + `allow_record(name)` / `allow_request(name)` / `allow(key)` /
  `with_links()` — declares exactly which fields and link access an expression
  may use.
- `run(expr, ctx, dialect, policy, registry, limits) -> Report fails { SandboxError }`
  — parses with the budget, runs static `inspect` to reject disallowed fields
  (`FieldNotAllowed`) and functions not in `registry` (`FunctionNotAllowed`;
  `$get` only with `with_links()`), then evaluates tracked.
- `Report { value, deps, fields, calls, fuel_used, max_depth }` — runtime
  value + deps, statically inspected fields/calls, and evaluation cost.
  Failures stay in `Value.Err`; parse/budget errors surface as
  `SandboxError.Formula(formula.Error)` with kind + span.
- Defense in depth: evaluation runs against `Context.project(ctx, keys,
  keep_links)` — only the allowed top-level record/request fields (and links
  only with `with_links()`) are present in the evaluated context.
- Static checking is stricter than lazy runtime: calls in untaken `$if`
  branches are still rejected up front.

## Docs

- [library README](lib/README.md) — package overview, install, quickstart, API
  map.
- [library SPEC](lib/SPEC.md) — grammar for the three dialects, coercion table,
  number formatting, nested lookup/unwrap, dependency tracking, lazy `$if` +
  `Err`, error kinds/spans, budget rules, registry/shadow rule, versioning.
- [Changelog](lib/CHANGELOG.md) — 0.1.0 entry.
- [Gaps and products](docs/gaps-and-products.md) — gaps in detail + product
  directions.
- [Publishing pass](docs/publishing-pass.md) — packaging decisions and status.
