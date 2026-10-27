# TODO

Compiler tasks live in `../trdl/TODO.md`.

- ! check the 16 post-rig-drop rigs on all checker rows, compiled both as shipped and with the complete dependency graph — [ideas/post-rig-drop-both-ways.md](ideas/post-rig-drop-both-ways.md)
- ! automate the declared-colour vs checker-verdict sweep over v1-tests (measured once by hand in `v1-tests-review.md` §3 via `tmp/v1-checker-sweep.js`)
- ! fix `js · todajs` ReqSatError on ed25519 rigs: 57 of 58 declared-VALID v1-tests fixtures, plus `reqsat/ed25519-rigs/twist-chain-with-fields` and `twist-isolation-multi-line`
- stop `app.js` copying one ctx-construction failure into every checker row, so "all agree" is distinguishable from "none ran"
- port toda-bb to JS via SCI to drop the bb sidecar JVM (deferred; ~1–2 days POC, 3–5 maintainable)
