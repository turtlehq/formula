# formula — Specification (v0.1.0)

## 1. Identity and decisions

**Package:** `formula`, namespace `formula`, version `0.1.0`.
**Semantics label: "formula-core v1, Blood profile".** The library implements
the formula-core v1 surface in Blood, plus seven extensions: nested context,
arena AST, JS number formatting, dependency tracking, lazy `$if` +
`Value.Err`, spans + versioned registry, and parse/eval budgets. This package
is the reference implementation of the profile; it does not claim bit-for-bit
parity with the original TypeScript implementation. The intended profile
differences are the lazy conditional, failures as values, byte spans, budgets,
explicit infix IR nodes in `pb-compat`, and left-associative binary operators.
`classify_pb_compat` mirrors `classifyPbCompat`; the debug `tokenize` helper is
**not ported** (the arena AST plus spans replace it) and full corpus-level
number/coercion parity is deferred.

The package declares `caps: []` and has no dependencies. The workspace pins
Blood toolchain `0.0.25`.

## 2. Values and context

`Value` is one of `Null`, `Bool(bool)`, `Num(f64)`, `Str(str)`,
`Obj(Map<str, Value>)`, `List(Vec<Value>)`, `Err(Error)`.

`Context` holds four read-only-in-formula maps:

- `record` — set with `Context.set(key, value)`; read by kernel `$name`,
  cms `{name}`, and pb `@name`.
- `request` — set with `Context.set_request(key, value)`; read by pb
  `@request.name` (and `$request`-free kernel forms only via `$get` inline
  objects).
- `links` — hydrated cross-node records set with `Context.set_link(id, value)`
  and read by `$get`.
- `locals` — lambda bindings added with `Context.with_local(ctx, name, value)`;
  each call copies the locals map while sharing record/request/links.

`Context.project(ctx, keys, keep_links)` builds a restricted copy containing
only the top-level record/request fields named by the first path segment of
each qualified key (`"record.price"`, `"record.customer.tier"`,
`"request.auth.id"`), copying that top-level subtree; links are copied only
when `keep_links` is true.

### Nested lookup and unwrap

- A field path is split on `.`. Resolution walks `.Obj` maps key by key. A
  missing key or a non-object intermediate yields `.Null`; an `Err` propagates.
- In `.KernelFn`, `$a.b` and `$get(inline_object, "a.b")` walk objects. In
  `.PbCompat`, `@a.b` walks objects; `@request.a.b` uses the request map.
  In `.CmsBrace`, `{key}` is a single top-level record key (dots are not
  split); nested paths belong to the other dialects.
- Single-element lists are **not** unwrapped during field lookup. Unwrap
  happens only at coercion/display boundaries: `to_number`, `value_to_str`,
  `strict_eq`, truthiness, and relational comparison recursively peel
  single-element lists. Aggregates therefore see real lists while scalar
  formulas preserve JSON-LD single-array behavior.

### `$get(id, path)` and links

`$get` is an evaluator special form (not a registry entry).

- `id` may be a string, number, bool, an object with a string `"@id"`, or a
  single-element list unwrapping to one of those.
- If `id` is an object with no `"@id"`, the path is read directly into that
  inline object (no dependency recorded).
- Otherwise `id` names an entry in `Context.links`. Path segments walk the
  object; before each subsequent segment, a pure reference value
  `{"@id": "<other>"}` (exactly one field) is followed through `links`.
- Each hop records a qualified dependency `link:<id>.<remaining.path>` (with
  `link:<id>` when the path is empty). Unresolved ids yield `.Null` but still
  record the dependency.
- Hydrating or editing a link and re-running tracked evaluation lets hosts
  invalidate exactly the affected formulas.

## 3. Grammar

Whitespace (` `, `\t`, `\n`, `\r`) is insignificant between tokens. Byte
offsets are UTF-8 byte offsets.

### 3.1 `.KernelFn`

```text
expr  := atom
atom  := number | string | "true" | "false" | "null"
       | "$" ident ( "." ident )*            // field (record scope)
       | "$" ident "(" args ")"              // call (builtin or host)
       | "fn(" "$" ident ")" "=>" atom       // lambda (as an argument)
args  := ε | atom ( "," atom )*              // trim; empty args are dropped
```

- `ident` starts with an ASCII letter or `_`, followed by letters, digits or
  `_`.
- `number` is parsed by `std.num.parse_f64` (decimal/exponent forms).
- `string` is `'...'` or `"..."`; it is matched by the first and last quote
  byte and has **no escape sequences**.
- Calls may use any name; names are looked up at evaluation time (`$name`).
- A call span covers the call's bytes in the source. Lambda bodies are parsed
  as kernel atoms (not full expressions).
- Infix operators are not part of `.KernelFn`; use `$add`, `$gt`, etc.

### 3.2 `.CmsBrace`

```text
expr    := additive
additive:= multiplicative ( ("+" | "-") multiplicative )*
mult   := unary ( ("*" | "/") unary )*
unary   := "-" unary | primary
primary := number | "(" expr ")" | "{" key "}"
```

- `{key}` trims the inside; an empty key is `.EmptyField`; a missing `}` is
  `.UnclosedBrace`. The key is a single record key.
- `number` is digits with an optional fractional part (`123`, `12.5`); there
  is no exponent syntax or leading-dot literal.
- No strings, booleans, function calls or comparisons.

### 3.3 `.PbCompat`

```text
expr      := or
or        := and ( "||" and )*                 // precedence 1, lazy
and       := cmp ( "&&" cmp )*                 // precedence 2, lazy
cmp       := add ( ("=="|"!="|"<="|">="|"<"|">") add )*   // precedence 3
add       := mul ( ("+"|"-") mul )*            // precedence 4
mul       := unary ( ("*"|"/") unary )*        // precedence 5
unary     := "-" unary | "!" unary | primary
primary   := number | string
           | "true" | "false" | "null"
           | bare_ident "(" args ")"           // call -> "$bare_ident"
           | "@" ident ( "." ident )*          // field
           | "(" expr ")"
```

- Binary operators are left-associative.
- `@request.x.y` resolves in the request map with path `x.y`; any other
  `@a.b` resolves in the record map.
- Bare calls map to `$name` calls, so `round(@x, 2)` and `concat(...)` use the
  same registry/host lookup as kernel calls. Bare identifiers that are not
  `true`/`false`/`null` and not followed by `(` are `.BadPrimary`.
- Strings use `'` or `"` delimiters with no escapes; an unterminated string is
  `.UnterminatedString`.
- Before parsing, the surface is checked: `$` immediately followed by an
  identifier start outside strings fails `.PbKernelRefForbidden` (span covers
  the two bytes). `$` inside a string is ordinary text.
- Comparisons, boolean operators and string/bool/null literals are explicit
  AST nodes (`Expr.Cmp`, `Expr.And`, `Expr.Or`, `Expr.Not`, `Expr.Str`,
  `Expr.Bool`, `Expr.Null`) so they serialize back in pb-compat form.
- `classify_pb_compat(expr) -> FormulaClass` mirrors the TS classifier:
  - empty/whitespace input → `.Invalid`;
  - any quote or `$ident` outside the above rules → `.Rich`;
  - any identifier followed (after optional whitespace) by `(` → `.Rich`;
  - remove `@ident` references; if the rest is empty or consists only of
    digits, whitespace, `.`, `+`, `*`, `/`, `(`, `)`, `-` → `.CmsNumeric`;
  - anything else (including `{`, letters, `==`, wrong punctuation) → `.Rich`.
  `FormulaClass.name` returns `"cms-numeric"`, `"rich"` or `"invalid"`.

## 4. Evaluation, coercion and formatting

### 4.1 Evaluation order and errors

- `evaluate` / `evaluate_in` / `evaluate_tracked*` / `evaluate_report` take a
  parsed `Formula`; `run` / `run_in` parse then evaluate with default limits.
- Arguments of ordinary calls are evaluated left to right. If any argument is
  `Value.Err`, that first error value is returned without calling the builtin.
- Operators propagate `Value.Err` operands (first error encountered) instead
  of raising.
- `$if(cond, a, b)` evaluates `cond`, then only the chosen branch (`b` if the
  condition is falsy); an `Err` condition propagates. Missing arguments read
  as `.Null`.
- `&&` evaluates the right side only when the left is truthy; `||` evaluates
  the right side only when the left is falsy. Their results are booleans;
  `Err` operands propagate.
- `bin` arithmetic and unary minus coerce operands with `to_number`; division
  by zero follows `f64` (`Infinity`/`NaN`).
- `==`/`!=` use strict equality (after single-list unwrap); relational
  `< <= > >=` compare two strings lexicographically by bytes when both
  unwrapped operands are strings, otherwise numerically (`NaN` comparisons
  are false).
- An unknown call returns `Value.Err(.UnknownFunction("$name"))` with the
  call span; a bare lambda returns `Value.Err(.LambdaNotCallable)`.

### 4.2 Coercion table

| Value | `to_number` | `value_to_str` | truthiness |
|---|---|---|---|
| `.Null` | `0` | `""` | false |
| `.Bool(b)` | `1` / `0` | `"true"` / `"false"` | `b` |
| `.Num(n)` | `n` | JS formatting (below) | `n != 0` and not NaN |
| `.Str(s)` | trimmed; empty → `0`; `parse_f64` decimal/exponent/`Infinity`; failure → NaN | `s` | non-empty |
| `.Obj` | NaN | `"[object]"` | true |
| `.List` len 1 | recurse on element | recurse on element | truthiness of element |
| `.List` other len | NaN | `"[list]"` | true |
| `.Err(e)` | NaN | `"Err(" + error_text(e) + ")"` | false |

Note: `to_number` does not accept hex strings (`"0x10"` → NaN). `strict_eq`
unwraps single-element lists, then returns true only for matching `Null`,
`Bool`, `Num` (standard float equality; NaN ≠ NaN) or `Str`; objects and
lists are never strictly equal.

### 4.3 JS number formatting

`value_to_str(.Num(n))` (and string coercion inside `$concat`, etc.):

- `NaN` → `"NaN"`, `Infinity` → `"Infinity"`, `-Infinity` → `"-Infinity"`.
- `0.0` and `-0.0` → `"0"`.
- Otherwise use the shortest round-trip decimal representation. If the
  magnitude is in `[1e-6, 1e21)`, render in fixed notation without exponent;
  outside that range render scientific notation as `d[.ddd]e±n` with an
  explicit exponent sign and no zero padding (e.g. `1e-7`, `1e+21`).
- Minimum integral forms drop `.0` (`2`, `1000000000000000`).

Formatting is verified on a representative value set, not the full TS corpus.

## 5. Builtins, lambdas and registry

### 5.1 Frozen v1 builtins

`Registry.new()` installs nine v1 builtins, each with fuel cost 1:

| Name | Arity/behaviour |
|---|---|
| `$add(...)` | folds `to_number` over all arguments (0 args → 0) |
| `$sub(a, b)` | `to_number(a) - to_number(b)` |
| `$mul(...)` | folds `to_number` over all arguments (0 args → 1) |
| `$div(a, b)` | `to_number(a) / to_number(b)` |
| `$if(cond, a, b)` | lazy special form (see 4.1) |
| `$gt(a, b)` | numeric greater-than |
| `$eq(a, b)` | strict equality |
| `$round(x, digits)` | JS `Math.round` scaled by `10^digits` (half toward +∞) |
| `$concat(...)` | concatenate `value_to_str` of every argument |

`$get` is an evaluator special form rather than a registry builtin.

### 5.2 Host overlay and shadow rule

- `Registry.register(reg, name, f)` adds a host builtin of cost 1;
  `Registry.register_cost(reg, name, f, cost)` sets an explicit fuel cost
  (calls always charge `cost` fuel).
- Builtin signature: `fn(view Vec<Value>, view Context) -> Value from {}`.
- Host names cannot shadow a v1 name or an existing host name: `register*`
  returns `false` and leaves the registry unchanged. The registry is passed by
  value to `register*` (`mut r`), so the mutation updates the caller's
  registry variable.
- `Registry.has(reg, name)` is true for v1 and host entries.
- `Registry.register_lists(reg)` installs the optional host helpers:
  - `$sum(v)`, `$avg(v)`, `$min(v)`, `$max(v)` — numeric aggregates over a
    value or nested list (flattening lists; nulls skipped; empty `$min`/`$max`
    → `.Null`, empty `$avg` → NaN);
  - `$count(v)` — list length (null → 0, scalar → 1);
  - `$at(list, i)` — element at index (out of range/non-list → `.Null`);
  - `$in(needle, list)` — strict-equality membership;
  - `$pluck(list, "path")` — dotted-path projection over items;
  - `$join(list, sep)` — join with `value_to_str`;
  - `$map`, `$filter`, `$any`, `$all` — field-string forms using the second
    argument as a dotted path.
- `Deps` and `EvalReport` are immutable snapshots.

### 5.3 Lambdas

- `.KernelFn` accepts `fn($x) => <kernel atom>` as an argument. For `$map`,
  `$filter`, `$any`, `$all` whose second argument AST node is a lambda, the
  evaluator binds `$x` per item with `Context.with_local` and evaluates the
  body:
  - `$map` returns a list of body results;
  - `$filter` keeps the original item when the body is truthy;
  - `$any` returns true at the first truthy body and false otherwise;
  - `$all` returns false at the first falsy body and true otherwise.
- The first `Err` from a body aborts the iteration and is returned.
- The list argument may be a list, `.Null` (empty), or a scalar (one item).
- Nested lambdas inherit outer locals; `$x.field` resolves `.Obj` fields.
- Field references whose first segment is a lambda parameter are not recorded
  as record dependencies and are excluded from `inspect`.
- A lambda in any other position (or a bare lambda) evaluates to
  `Value.Err(.LambdaNotCallable)`.
- `serialize` in `.KernelFn` renders `fn($x) => ...` and dotted fields so
  parsed kernel lambdas round-trip.

## 6. Dependency tracking and inspection

- Tracked evaluation records `record.<path>` for record-scope fields,
  `request.<path>` for request-scope fields, and `link:<id>.<path>` for each
  `$get` link hop. Lambda-local field reads are excluded.
- Only evaluated branches contribute: untaken `$if` branches, short-circuited
  `&&`/`||` right sides, and lambda bodies over empty lists add no keys.
- `Deps.len`, `Deps.has(key)` and `Deps.keys()` expose the set.
- `resolve_dep(ctx, key)` resolves a qualified key against the current context
  (following pure `@id` link hops for `link:` keys); unknown keys yield
  `.Null`.
- `inspect(ast)` walks all arena nodes without evaluating and returns deduped
  `fields` (`FieldRef { scope, path, key }`) and `calls` (`Vec<str>`). It is
  static and therefore includes fields/calls in untaken branches.

## 7. Serialization

`serialize(ast, dialect)` renders the arena back to source in the requested
dialect:

- kernel: `$name(arg, ...)`, `$field.path`, `fn($x) => body`, string literals
  in double quotes;
- cms: parenthesized infix, `{key}`;
- pb: parenthesized infix, `@path`, `@request.path`, `==`, `!=`, `<`, `<=`,
  `>`, `>=`, `&&`, `||`, `(!x)`, and calls without the `$` prefix.
- Parse → serialize → parse is intended to preserve evaluation behavior for
  all node kinds; parenthesization is canonical and may add redundant parens.

## 8. Errors and spans

`Error { kind: ErrorKind, span: Span { start, end } }`; spans are half-open
byte offsets in the source expression.

| Kind | Raised when | Span |
|---|---|---|
| `UnexpectedChar(u8)` | reserved/legacy | — |
| `UnclosedBrace` | cms `{key` without `}` | `{` position to one past `{` |
| `EmptyField` | cms `{ }` | `{` through `}` |
| `BadRef` | pb `@` not followed by identifier start | `@` position..after |
| `BadPrimary` | missing/invalid primary | at offending byte |
| `ExpectedParen` | missing `)` or bad call separator | at offending byte |
| `TrailingTokens` | input remains after parsed infix expression | remainder |
| `BadKernelExpr` | malformed kernel atom/call/lambda/number | atom range |
| `PbStringForbidden` | legacy; not emitted | — |
| `UnterminatedString` | pb string without closing quote | opening quote to end |
| `PbConcatForbidden` | legacy; not emitted | — |
| `PbKernelRefForbidden` | pb `$ident` outside a string | `$` and next byte |
| `UnknownFunction(str)` | call to unregistered name (`Value.Err`) | call site |
| `LambdaNotCallable` | bare/misplaced lambda (`Value.Err`) | `0..0` |
| `DepthExceeded` | parse/eval depth exceeds `max_depth` | current byte / `0..0` |
| `FuelExhausted` | parse/eval fuel reaches zero or builtin cost exceeds fuel | current byte / `0..0` |

`error_kind_name(kind)` returns the variant name without payloads (`"UnknownFunction"`);
`error_text(error)` returns the human-readable form, including
`UnknownFunction("$name")` for that variant.

Parse errors and budget exhaustion are raised through
`fails { Error }`; runtime value-level failures are `Value.Err(Error)`.

## 9. Budgets

`Limits { max_depth: u32 = 64, fuel: u32 = 10_000 }`.

- Parsing: each parser step spends 1 fuel and checks `depth > max_depth`
  (`.DepthExceeded`) before decrementing (`fuel == 0` → `.FuelExhausted`).
  `parse` uses default limits; `parse_with` takes explicit limits.
- Evaluation: each visited AST node spends 1 fuel and is bounded by
  `max_depth`; each builtin call charges its registry cost (default 1) after
  evaluating arguments; insufficient fuel fails `.FuelExhausted`.
- `EvalReport.fuel_used` is `limits.fuel - remaining_fuel`; `max_depth` is the
  deepest node depth reached.

## 10. Registry and versioning

- Package version `0.1.0` (tag `v0.1.0`), namespace `formula`.
- Semantics label `formula-core v1, Blood profile`; the frozen v1 builtin
  names (`$add`, `$sub`, `$mul`, `$div`, `$if`, `$gt`, `$eq`, `$round`,
  `$concat`) and `$get`/lambda special forms are the compatibility surface.
- Host-registered names never shadow v1 names; new builtins should be added
  through the host overlay or `register_lists`.
- Breaking changes to the public API (see `README.md`), AST shape, error
  kinds, coercion/formatting rules, or v1 builtin behavior require a major
  version bump; additive helpers and error-message wording are minor.
- `ErrorKind.PbStringForbidden` and `.PbConcatForbidden` are retained enum
  variants for source compatibility even though the current parser does not
  emit them.
