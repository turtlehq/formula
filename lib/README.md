# formula

A zero-dependency Blood evaluator for the formula language:
**parse → evaluate → serialize** over nested JSON context, with three surface
dialects (`kernel-fn`, `cms-brace`, `pb-compat`), dependency tracking, lazy
conditionals, structured errors with byte spans, and parse/eval budgets.

- Package: `formula` · namespace `formula` · version `0.1.0`
- Toolchain: Blood `0.0.25` · capabilities: none (`caps: []`)
- Semantics: **formula-core v1, Blood profile** — see [SPEC.md](SPEC.md) for
  the grammar, coercion table and the deliberate profile decisions.

## Install

The package has no dependencies and asks for no host capabilities.

```sh
# From Git (tagged release; the library lives in the `lib/` subfolder):
blood pkg add github:turtlehq/formula@v0.1.0 --path lib --name formula
blood pkg lock
```

Or as a workspace member: add `lib/` to `members` in `workspace.blood` and
declare `Dep { name: "formula" }` in the consuming package.

## Quickstart

```blood
namespace app

pub fn main() fails { formula.Error } {
    let ctx = formula.Context.new()
    ctx.set("price", .List([.Num(12.5)]))   // single-element list unwraps on coercion
    ctx.set("quantity", .Num(4.0))

    let total = formula.run("{price} * {quantity}", ctx, .CmsBrace)?
    // .Num(50)

    // Parse once, evaluate many times.
    let ast = formula.parse(r"$mul($price, $quantity)", .KernelFn)?
    let value = formula.evaluate(ast, ctx)?

    // Lazy $if: the untaken branch is never evaluated.
    let safe = formula.run(r"$if(true, 10, $nope())", ctx, .KernelFn)?
    // .Num(10)

    // Value errors stay in-band as Value.Err.
    let bad = formula.run(r"$add(1, $nope())", ctx, .KernelFn)?
    // .Err(Error { kind: .UnknownFunction("$nope"), span: 8..15 })
}
```

`run` returns `Value fails { Error }`: parse/budget failures travel through
`fails`, while unknown functions and other value-level failures come back as
`Value.Err(Error)` (so `try run(...)` is `.Ok(.Err(e))`). Inspect a value with
`value_to_str`, `to_number`, or a pattern match on `Value`.

## Dialects

| Dialect | Surface | Notes |
|---|---|---|
| `.KernelFn` | `$mul($price, $quantity)`, `$customer.tier`, `$map($items, fn($x) => $x.amount)` | Call-tree form; `$name` fields (dotted paths allowed), string literals, `true`/`false`/`null`, and list lambdas `.Map` / `.Filter` / `.Any` / `.All` |
| `.CmsBrace` | `{price} * {quantity} + 2` | Numeric infix only: `+ - * /`, unary `-`, parentheses, `{field}` record keys and number literals |
| `.PbCompat` | `@customer.tier * 2`, `@role == "admin" && @price > 10`, `round(@price, 2)` | Infix arithmetic, comparisons (`== != < <= > >=`), lazy `&& \|\| !`, strings/bools/null, `@name` / `@request.*` refs, bare calls mapped to `$name`; rejects `$` refs outside strings |

`classify_pb_compat(expr)` returns `FormulaClass` (mirroring the TS
`classifyPbCompat`): `.CmsNumeric` (`"cms-numeric"`), `.Rich` (`"rich"`) or
`.Invalid` (`"invalid"`). `FormulaClass.name` yields the wire label.

## Value kinds

```blood
pub enum Value {
    Null
    Bool(bool)
    Num(f64)
    Str(str)
    Obj(Map<str, Value>)
    List(Vec<Value>)
    Err(Error)
}
```

`Context` holds four maps: record fields (`set`), request fields
(`set_request`), hydrated cross-node links (`set_link`, read by `$get`), and
lambda-local bindings (`with_local`). Field paths walk `.Obj` keys; a missing
key or non-object yields `.Null`, while an `Err` propagates.

Single-element lists are **not** unwrapped during lookup. Unwrapping happens
at coercion/display boundaries (`to_number`, `value_to_str`, `strict_eq`,
truthiness, relational comparison), so aggregates see real lists while scalar
formulas keep JS-LD-style single-array behavior.

## Errors and spans

Every parse, budget and runtime failure is an `Error { kind: ErrorKind, span:
Span }` where `Span { start, end }` is a half-open byte range in the source.
Use `error_kind_name` (stable identifier such as `"ExpectedParen"` or
`"UnknownFunction"`) and `error_text` (includes the function name payload).

- Parse errors fail through `fails { Error }` and point at the offending bytes.
- Unknown functions produce `Value.Err(.UnknownFunction("$name"))` with the
  call-site span.
- A bare lambda evaluates to `Value.Err(.LambdaNotCallable)`.
- Budget exhaustion fails through `fails { Error }` as `.DepthExceeded` or
  `.FuelExhausted`.
- `ErrorKind.PbStringForbidden` and `.PbConcatForbidden` are retained for
  compatibility; the current parser no longer emits them.

## Registry and builtins

`Registry.new()` contains the frozen v1 builtins: `$add`, `$sub`, `$mul`,
`$div` (`$add`/`$mul` fold all arguments; `$sub`/`$div` use the first two),
`$if` (lazy), `$gt`, `$eq`, `$round(x, digits)` (JS `Math.round`), and
`$concat`.

`Registry.register(name, fn)` / `Registry.register_cost(name, fn, cost)` add
host builtins with signature
`fn(view Vec<Value>, view Context) -> Value from {}`. A host name can never
shadow a v1 name (or an existing host name): registration returns `false` and
leaves the registry unchanged. `Registry.has` tests both layers.

Special forms handled by the evaluator: `$if` (lazy), `$get(id, path)` (link
and inline-object lookup, records `link:<id>.<path>` dependencies), and the
higher-order list calls when their second argument is a `fn($x) => ...`
lambda. `Registry.register_lists()` adds the optional host helpers:

| Helper | Meaning |
|---|---|
| `$sum(v)` / `$avg(v)` / `$min(v)` / `$max(v)` | Numeric aggregates, flattening nested lists; `$min`/`$max` of empty is `.Null`, `$avg` of empty is NaN |
| `$count(v)` | List length (0 for null, 1 for a scalar) |
| `$at(list, i)` | Element at index, or `.Null` |
| `$in(needle, list)` | Membership by strict equality |
| `$pluck(list, "path")` / `$join(list, sep)` | Project a dotted path; join with string coercion |
| `$map(list, "path")` / `$filter(list, "path")` | Field-string forms (also accept lambda in `.KernelFn`) |
| `$any(list, "path")` / `$all(list, "path")` | Field-string forms (also accept lambda in `.KernelFn`) |

Lambdas bind their parameter as a local (`$x`, `$x.amount`); nested lambdas
keep outer locals. Lambda-local fields are skipped by dependency tracking and
`inspect`.

## Budgets

```blood
let limits = formula.Limits { max_depth: 32, fuel: 2_000 }
let ast = formula.parse_with(expr, .KernelFn, limits)?
let v = formula.evaluate_in(ast, ctx, reg, limits)?
```

Defaults are `max_depth: 64`, `fuel: 10_000`. Every evaluated AST node spends
one fuel; a builtin call additionally spends its registration cost (default
1); exceeding `max_depth` fails `.DepthExceeded` and reaching zero fuel fails
`.FuelExhausted`. `evaluate_report` returns `EvalReport { value, deps,
fuel_used, max_depth }`.

## Dependency tracking and inspection

`evaluate_tracked` / `evaluate_tracked_in` return `(Value, Deps)` and
`evaluate_report` adds cost metrics. `Deps` holds qualified keys
`record.<path>`, `request.<path>`, `link:<id>.<path>` for fields actually
evaluated (untaken `$if` branches, short-circuited boolean RHS and empty list
lambdas contribute nothing). `resolve_dep(ctx, key)` reads a key's current
value, following `@id` hops for link keys.

`inspect(ast)` performs a static walk without evaluating and returns
`AstInfo { fields: Vec<FieldRef>, calls: Vec<str> }`, where each `FieldRef`
carries `scope`, `path` and the qualified `key`.

## JSON and serialization

- `parse_json(text) -> Value fails { std.json.Bad }` and `to_json(value) -> str`
  convert between JSON text and `Value` (compact JSON; non-finite numbers and
  `Err` become `null`; single-element lists stay arrays).
- `serialize(ast, dialect)` renders a parsed formula back to source text in
  the given dialect (parenthesized infix; pb-compat comparisons, boolean
  operators and bare calls serialize in their original form; kernel lambdas
  and dotted fields round-trip).

## Semantics profile

This package is **formula-core v1, Blood profile**. It implements the v1
surface and seven extensions: nested context, arena AST, JS number
formatting, dependency tracking, lazy `$if` + `Value.Err`, spans + versioned
registry, and budgets. Trellis consumes this package as a dependency; the
profile deliberately differs from the original TypeScript implementation:

- `$if` is lazy (TS evaluates every argument).
- Value failures become `Value.Err` and propagate through operators/calls (TS
  throws/aborts).
- Errors carry byte spans; parse and eval are budgeted (no TS equivalent).
- The AST is a flat arena (`Formula { nodes, root }`), not a recursive union.
- `pb-compat` is richer: comparisons, lazy `&&`/`||`/`!`, and string/bool/null
  literals are explicit IR nodes (`Cmp`, `And`, `Or`, `Not`) and round-trip.
  Binary operators are left-associative.
- JS number **formatting** matches Node on the tested value set, not the full
  TS corpus; `to_number` parses decimals/exponents/`Infinity` via
  `std.num.parse_f64` and does not accept hex strings. TS's debug `tokenize`
  helper is deliberately not ported (the arena + spans cover it).

## Public API map

- Types: `Formula`, `Expr`, `NodeId`, `BinOp`, `CmpOp`, `Dialect`, `Scope`,
  `Value`, `Context`, `Registry`, `Limits`, `Error`, `ErrorKind`, `Span`,
  `Deps`, `EvalReport`, `AstInfo`, `FieldRef`, `FormulaClass`
- Parsing: `parse`, `parse_with`, `classify_pb_compat`, `FormulaClass.name`
- Evaluation: `evaluate`, `evaluate_in`, `evaluate_tracked`,
  `evaluate_tracked_in`, `evaluate_report`, `run`, `run_in`
- Values/context: `Context.new`, `Context.set`, `Context.set_request`,
  `Context.set_link`, `Context.with_local`, `Context.project`,
  `clone_value`, `resolve_dep`, `value_to_str`, `to_number`,
  `parse_json`, `to_json`
- Registry: `Registry.new`, `Registry.register`, `Registry.register_cost`,
  `Registry.register_lists`, `Registry.has`
- Analysis/serialization: `inspect`, `serialize`, `Deps.len/has/keys`,
  `error_kind_name`, `error_text`

## Non-goals

- No network fetching, storage, or scheduling: hosts hydrate `Context` and
  persist snapshots.
- No general-purpose scripting language: only the three dialects and their
  documented extensions.
- No regex, loops, user-defined functions, or recursion.
- No dependency on `std.json` beyond `parse_json`/`to_json`; the library has
  no host I/O capabilities.

## License

AGPL-3.0-or-later (see [LICENSE](LICENSE)).
