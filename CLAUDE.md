# Rigging Workshop

Browser tool for authoring TODA rigs in TRDL (a JSONL format) and visualising
the resulting `.toda` bytes. Editor is the source of truth. Compile / decompile
run entirely in the browser via the sibling `../trdl` repo, imported through
the `trdl` symlink.

**Scope:** single test rigs (≤ ~500 twists). Abjects with delegation chains,
sub-rigs, or external poptops are detected on load and bailed out with a
banner in the rig-check panel — they need full multi-rig validation that
the workshop doesn't implement. See [abject-workshop.md](abject-workshop.md)
for the preliminary spec for the sibling tool that would handle those.

## Status
See [TODO.md](TODO.md) for current plan, tasks, and deferred items.

## Layout
- `index.html`, `style.css` — app shell (visual structure copied from `rw.html`).
- `rw.html` — original design mock, kept as reference, not loaded.
- `app.js` — adapted copy of `../svgiewer/svgiewer.js`. Takes an `ArrayBuffer`,
  populates the viz / hex / metadata / rig-check panels.
- `editor.js`, `hex.js`, `bridge.js` — workshop-specific glue.
- `trdl` — symlink to `../trdl/js`: the TRDL compiler / decompiler reference
  implementation (JS port of `toda-twist-maker` + the parts of `toda-core`
  it needs). Split out of this repo (August 2026, with git history) into the
  sibling `../trdl` repo, which also holds the TRDL spec, the Node test
  suites, and the browser byte-parity harness. See `../trdl/CLAUDE.md`.
- `toda/` — rig-checker bundles only, now that the TRDL modules moved to
  `../trdl`: holds `rustoda-wasm/` and `rignet/`, described below.
- `src/`, `rels.js` — symlinks into `../svgiewer/`. Don't edit; they're shared.
- `todatests/` — symlink into `../todatests/`. Three fixture families, all
  discovered by `rig-manifest.js` walking the static server's directory
  indexes (adding a fixture needs no code change):
  - `rigging/` + `reqsat/` — ~340 paired `.toda` / `.json` tests. `.toda`
    loads route through decompile; the `.json` sidecar carries moniker /
    colour / corkline.
  - `v1-tests/` — 6,708 `.trdl` spec-conformance fixtures, nested
    `<Structure>/<Property>/<Condition>.trdl`, each with a generated
    `.json` sidecar. The sidecar colour is authoritative. The comment
    header (`Structure`, `Property`, `Condition`, `Expected evaluation`,
    parsed by `parse_trdl_header` in `editor.js`) still supplies the only
    Structure / Property / Condition text, and a header verdict that
    disagrees with the sidecar renders struck through. `VALID` and `GREEN`
    mean the same thing, and a few files underscore-join the words.
  Index hrefs are percent-encoded and 5.7k v1-tests names contain `=`, so
  the manifest decodes them — otherwise labels show `%3D` and filtering on
  those names fails.
- `toda/rustoda-wasm/` — `wasm-pack build --target web --release` output
  of `../rustoda` (the Rust rig-checker). Bundle is `rigcheck.js` (glue)
  + `rigcheck_bg.wasm` (~223 KB). Rebuild after changes to `../rustoda`
  with:
  ```
  cd ../rustoda && wasm-pack build --target web --release \
      --out-dir ../riggingworkshop/toda/rustoda-wasm && \
      trash ../riggingworkshop/toda/rustoda-wasm/.gitignore
  ```
  The trailing `trash` is needed because wasm-pack writes a `*` gitignore
  into the out-dir to treat it as a build artifact; we want the bundle
  committed instead. Wired into `app.js` as the 4th `CHECKERS` entry
  (`id: 'rust'`); loaded lazily, falls back to `warn` if the bundle is
  missing or fails to instantiate.
- `toda/rignet/` — compiled browser ES modules of the `../rignet` checker
  (a from-scratch TypeScript TODA interpreter; it uses WebCrypto, so the
  check path is browser-safe). Only the check-path closure of
  `interpreter`/`atom`/`lat` is bundled — `tsc` emits the full transitive
  set, which excludes `index.ts` (`node:fs`) and `torus.ts` (webtorrent).
  Rebuild after changes to `../rignet/src` with (build to a writable dir,
  then copy — the `rignet` symlink points outside the workshop):
  ```
  rignet/node_modules/.bin/tsc rignet/src/interpreter.ts \
      rignet/src/atom.ts rignet/src/lat.ts \
      --outDir "$TMPDIR/rignet-dist" --target ES2022 --module ES2022 \
      --moduleResolution bundler --skipLibCheck
  cp "$TMPDIR/rignet-dist"/*.js toda/rignet/
  ```
  Wired into `app.js` as the 5th `CHECKERS` entry (`id: 'rignet'`); loaded
  lazily, falls back to `broke` if the bundle is missing. `rignet_check`
  replicates `parseTodaBytes` inline (atomFromBytes loop → `lat` → `checkRig`)
  and maps green/yellow/red → ok/warn/bad. Caveat: `checkRig(l, corklineHex)`
  takes only the corkline and derives the focus from the file, so it verifies
  the rig's own focus rather than the user-clicked twist.
- Rig-check backend lives in the sibling `../rigchecker/` repo
  (`TodaQFinance/rigchecker`). The workshop's clj/bb rig-checkers point at
  the ALB-fronted deployment (`rigchecker.todaq.net/rigcheck-clj` and
  `…/rigcheck-bb`, HTTPS via ACM); see that repo's `terraform/`. Localhost
  URLs are kept commented next to the live ones in `app.js` as an
  offline-dev fallback for when you've run `clj -M:server` /
  `clj -M:server-bb` from `../rigchecker/`.

## Running
1. Static server serving `~/Dev` (already running per dev setup).
2. Open `http://<host>/toda/riggingworkshop/` — the workshop runs entirely in
   the browser.

## TRDL tests

The compiler's tests (Node suites + browser byte-parity harness) moved to
the trdl repo with the split — see `../trdl/CLAUDE.md` for how to run them.

## Known v1 caveats
Compiler-level caveats (ed25519 key format, decompile hoist detection,
random shields, anonymous-line naming) moved to `../trdl/CLAUDE.md`.
- Rig check uses `HalfHitchInterpreter` in `app.js`, a thin subclass of the
  canonical Interpreter that allows half-hitches: `hitchPost` returns null
  on a missing post-rig-entry instead of throwing `MissingPostEntry`, and
  `_verifyHitchLine` drops the "must be full hitch" check + null-guards
  the walk-back. This is *not* the unshielded relaxation we removed — that
  was a compile bug; this is about TRDL test rigs that use `post:"none"`
  to model the last hitch on a corkline.
- svgiewer registers only a secp256r1 reqsat satisfier. `app.js` registers
  an ed25519 one (raw 32-byte key, raw 64-byte sig, per the rig spec);
  without it every ed25519 rig failed `js · todajs` with ReqSatError. The
  benches (`disagreement-bench.js`, `roundtrip-bench.js`) don't import
  `app.js`, so their js numbers still lack it.
- **6,697 of 6,708 `todatests/v1-tests/` fixtures compile** (Node,
  2026-10-27). Selecting one of the remaining 11 shows a TRDL COMPILE
  ERROR. None is a workshop gap:
  - 8 — `composite` reqsats with an `rslist` component. Rejected by
    design: rslist exposes no raw pubkey or unwrapped sign function.
  - 2 — genuinely circular twist specs, correctly rejected.
  - 1 — a deliberately truncated 4-byte packet.
  `node ../trdl/tests/v1-compile.test.mjs` re-measures in ~7s and pins the
  failing set both ways. Node and the browser have agreed at every
  measurement so far.
- **Compiling is not checker-green.** Declared colour vs checker verdict
  is measured by hand with `tmp/v1-checker-sweep.js` (see
  `v1-tests-review.md` §3). 2026-10-27: rustoda agrees with the sidecar
  colour on 22% (1,451 / 6,686), down from 56% on 2026-08-12. 2,085 of the
  misses are rustoda `reqsat MISMATCH: reqs is NULL but sats is not`.
  These are fixtures that set a twist's `reqs` to `null` while the line's
  default reqsat still signs the successor. They most likely date from
  `../trdl` 19d894a (2026-09-15), which started honouring twist-line
  `reqs` strings. `js · todajs` and `rignet · ts` throw while parsing ~94%
  of fixtures (malformed atoms are the corpus's raw material) and return
  no verdict there.

## Git policy (overrides global)
You manage git directly in this project. The global "manual git" rule does
NOT apply here. `git push` remains denied at the permission layer; the user
handles pushing.

Workflow:
- Commit after each meaningful change passes its tests. One logical change
  per commit.
- Stage only the files relevant to the change. Use `git add <paths>`, not
  `git add .` or `git add -A`. Do not sweep up unrelated edits.
- Before committing, run `git diff --staged` and verify the diff is exactly
  what you intend. If something unintended is staged, `git restore --staged
  <path>` to unstage.
- Conventional commit messages: feat:, fix:, refactor:, docs:, test:, chore:.
  First line under 72 chars. Body if useful, omitted if not.
- Never commit on red. If a test was passing and now isn't, fix the test or
  the code before committing — do not commit broken state.
- Do not include AI attribution in commit messages.
