# TODO

Compiler tasks live in `../trdl/TODO.md`.

- ! automate the declared-colour vs checker-verdict sweep over v1-tests (measured once by hand in `v1-tests-review.md` §3 via `tmp/v1-checker-sweep.js`)
- stop `app.js` copying one ctx-construction failure into every checker row, so "all agree" is distinguishable from "none ran"
- port toda-bb to JS via SCI to drop the bb sidecar JVM (deferred; ~1–2 days POC, 3–5 maintainable)
