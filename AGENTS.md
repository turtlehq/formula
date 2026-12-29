This is a Blood workspace (`workspace.blood`) with three member packages:

- `lib/` — package `formula`, library only (`caps: []`), tests in `formula_tests.blood`.
- `demo/` — package `formula.demo`, entry `demo.main`, caps `[.Stdio]`, depends on `formula`.
- `spikes/` — package `formula.spikes`, caps `[.Stdio]`, depends on `formula`; workbenches `computed.main`, `linked.main`, `cache.main`, `sandbox.main`.

Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check`, `blood test`, and `blood lint` from the workspace root after edits (they auto-sync disk).
Run workbenches from the workspace root with an explicit entry, e.g. `blood run demo.main`.
