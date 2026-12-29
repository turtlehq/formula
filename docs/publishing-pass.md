# Publishing pass

What it takes to ship this evaluation slice as a standalone Blood package.
Assessment (2026-12-28): **a clean prototype, not yet a published package.**
Level 1 (phases 1, 2, 3, 5, 6) publishes a `0.1.0`. Level 2 (add phase 4)
makes it a drop-in replacement for `trellis-node/src/formula` (the
TypeScript implementation it was originally ported from).

## Status (2026-12-28)

Level 1 (minimum publishable `0.1.0`) is complete; Level 2 (phase 4 semantic
parity) is deferred.

- **Decisions recorded:** package/namespace `formula` (renamed from
  `trellis.formula`); repo `turtlehq/formula`; semantics label
  *formula-core v1, Blood profile*; `classify_pb_compat` ships in
  `0.1.0`; TS `tokenize` is deliberately deferred. These are written up in
  `lib/SPEC.md` §1.
- **Phases 1–3:** done — workspace split `lib` / `demo` / `spikes`, library
  tests split into `lib/formula_tests.blood`, every `pub` item documented
  (`blood map --docs` reads as an API), `lib/README.md`, `lib/SPEC.md`,
  `lib/CHANGELOG.md`, `lib/LICENSE` (AGPL-3.0-or-later, Turtle Labs).
- **Phase 5:** done — check, lint, 48 tests (dev + release), demo and spike
  workbenches, consumer smoke test, and doc coverage pass.
- **Phase 6:** fresh history on `main` with annotated tag `v0.1.0`, pushed to
  `github.com/turtlehq/formula` (public). The earlier `trentbrew/trellis.formula`
  repo was replaced by the neutral-named copy. `rug/` scratch stays outside the
  repo.
- **Phase 4:** deferred to a later minor/major pass; see "Deliberately not
  ported" in `README.md`.

## Target layout

```text
formula/                      # git repo root
  workspace.blood             # Workspace { members: ["lib", "demo"] }
  lib/
    package.blood             # name, version, caps: [], toolchain
    formula.blood             # library only (no tests, no main)
    formula_tests.blood       # all tests moved out
    README.md
    SPEC.md
    CHANGELOG.md
    LICENSE
  demo/
    package.blood             # entry "demo.main", caps: [.Stdio], dep on lib
    demo.blood
```

## Phase 1 · Layout + manifest split

- Move `demo.blood` into `demo/` as a workspace member; remove
  `entry: "demo.main"` from the library manifest. The demo needs
  `std.sys.Stdio`, which should not travel with the library.
- Move the inline `test "..."` blocks (~lines 1090–1285) into
  `lib/formula_tests.blood`; move test-only helpers with them, mark
  internal helpers `priv`.
- `lib/package.blood`:

  ```blood
  Package {
      name: "formula"      # decision needed, see phase 2
      version: "0.1.0"
      caps: []
      toolchain: "0.0.25"
  }
  ```

- `demo/package.blood`: name `formula.demo`, entry `demo.main`,
  `caps: [.Stdio]`, workspace dep on the lib by name.
- **Done when:** `blood check`, `blood test`, `blood lint`, `blood run`
  pass from the workspace root; the library package has no `main`.

## Phase 2 · Name + semantics decision

- Pick package/namespace: `formula` or `formula.core`
  (public names must be unique across packages; bare `formula` is too
  generic). Rename namespace, package, demo references, tests.
- Pick the semantics label, write it in `SPEC.md`:
  - option A: "formula-core v1, Blood profile" — documents lazy `$if`,
    `Value.Err`, spans, budgets as intended differences from ADR 0059;
  - option B: v2 semantics — claim a new frozen version.
- Decide whether `classifyPbCompat` and `tokenize` are in 0.1.0 or
  explicitly deferred.
- **Done when:** a one-paragraph decision is in `SPEC.md`; no code claims
  exact TS parity without a caveat.

## Phase 3 · API audit + docs

- Audit the ~38 public items. Keep host-facing helpers public
  (`parse`, `evaluate*`, `run*`, `serialize`, `Registry`, `Limits`,
  `Deps`, `Context.set*`, …); everything else `priv`:
  `to_number`, `value_to_str`, `resolve_field`, `error_kind_name`,
  `error_text`, … (decide item by item).
- Add `///` doc comments to every surviving `pub` (currently only a
  handful). They must surface under `blood map --docs` / `blood show --docs`.
- `README.md`: what it is, install, quickstart, dialect table, `Value`
  kinds, errors/spans, registry, budgets, semantics vs TS core, non-goals.
- `SPEC.md`: grammar for the three dialects, coercion table, number
  formatting rules, nested lookup + unwrap, dependency tracking, lazy
  `$if` + `Err` propagation, error kinds/spans, budget rules,
  registry/shadow rule, versioning.
- `CHANGELOG.md` (0.1.0 entry), `LICENSE`.
- Run `blood guide naming` / `blood guide style`; `blood lint` clean.
- **Done when:** `blood map --docs` reads like a published API and the
  README quickstart compiles in a fresh consumer.

## Phase 4 · Semantic fidelity (parity pass — optional for 0.1.0)

Required only if consumers expect parity with `trellis-node/src/formula`:

- Port `classifyPbCompat` and `tokenize` (or list them as deferred).
- Make kernel-fn error spans real byte offsets (stop offsetting against
  trimmed substrings); store the call span on `Expr::Call` so
  `Value.Err` spans are not `0..0`.
- Port the TS corpus (`test/formula/runner.test.ts`,
  `test/cms/formula.test.ts`, PB/shablon cases) to a data-driven
  `formula_corpus_tests.blood`, including `roundtrip` rows.
- Expand number/coercion tests to a table generated from Node
  (`Number("0x10")`, `Number("1e3")`, blanks, `1e-5`, `1e20`, `1e21`,
  `-0`, `Infinity`) instead of 11 hand-picked values.
- Update corpus expectations for the deliberate divergences (lazy `$if`,
  `Err` values) rather than hiding them.
- Optional: parse → serialize → parse fuzz symmetry
  (`blood test --fuzz`); benchmark `resolve_field` cloning on a large
  nested record.

## Phase 5 · Verification gates

- `blood check` clean, `blood lint` 0 findings, `blood test` green in
  dev and release.
- Workspace-level `blood test` covers lib + demo; `blood run` prints
  the demo.
- **Consumer smoke test:** fresh package, `blood pkg add` the tagged
  source, `blood pkg lock`, `blood check` + a tiny `main` that parses
  and evaluates one formula.
- **Docs check:** every `pub` item has `///`.

## Phase 6 · Git + tag

- `git init`, commit, annotated `git tag v0.1.0`, push to GitHub.
  (This sandbox is not a git repo yet; stop at the push — no remote.)
- Confirm the tag excludes `rug/` scratch screenshots.
- Consumers pin: `blood pkg add github:owner/repo@v0.1.0 --path lib`.

## Scope summary

| Level | Phases | Result |
|---|---|---|
| Minimum publishable 0.1.0 | 1, 2, 3, 5, 6 | Packaged prototype, same behavior |
| Drop-in replacement | + 4 | Corpus-verified TS parity |

Open decisions to record before starting: package namespace (phase 2),
semantics label (phase 2), and whether `classifyPbCompat`/`tokenize`
ship in 0.1.0 or are deferred (phases 2–4).
