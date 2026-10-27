# Post-rig drop: results

Measured 2026-10-27 for the plan in `ideas/post-rig-drop-both-ways.md`
(retired to git history with this commit). **A** = `../trdl` at `62b44b6`, as shipped. **B** = the same
code with `twist_deps` adding the post-rig value as a dependency
(`if (pk.tag !== 'id') add(pv.id)` → `add(pv.id)`). Each build ran through
all five checker rows, using the rig's own focus and corkline. Driver:
`tmp/post-rig-drop.js`, run from the workshop page.

Verdict columns: js · clj · bb · rust · rignet. G green, Y yellow, R red,
B broke (the checker errored).

| # | Declared | Rig | A | B |
|---|---|---|---|---|
| 1 | GREEN | attempt-to-trigger-tether-loop-false-positive | GG**Y**GG | GGGGG |
| 2 | GREEN | example_rig_from_spec | GG**Y**GG | GGGGG |
| 3 | GREEN | fast_line_multiply_lashed_up_to_slow_line | GG**Y**GG | GGGGG |
| 4 | GREEN | indirect_tether_spliced_to_direct_tether | GG**Y**GG | GGGGG |
| 5 | RED | indirect_tether_spliced_to_direct_tether_bad_post | GG**Y**GG | GGGGG |
| 6 | GREEN | intermediate_line_change_tether_via_corkline | GG**Y**GG | GGGGG |
| 7 | GREEN | intermediate_line_change_tether_via_new_line | GG**Y**GG | GGGGG |
| 8 | RED | intermediate_line_change_via_tether_loop | GBBYY | GBBYY |
| 9 | RED | lashing_2_hitches_to_identical-corkline_splice | GRRGG | GRRGG |
| 10 | GREEN | lashing_2_non-consecutive_hitches_to_identical-corkline_splice | GGRGG | GGRGG |
| 11 | GREEN | maximal_crossing_back_and_forth | GG**Y**GG | GGGGG |
| 12 | GREEN | maximal_time_crossing_splice | GG**Y**GG | GGGGG |
| 13 | RED (hitch MISMATCH) | prev_chain_…_non-twist_before_reaching_meet | RBRYR | RBRYR |
| 14 | RED (hitch MISMATCH) | prev_chain_…_NULL_before_reaching_meet | RBRYR | RBRYR |
| 15 | YELLOW (succession prev MISSING) | prev_chain_…_missing_prev_before_reaching_meet | RBRYR | RBRYR |
| 16 | VALID | corkline3_rigs_has_bogus_hoisting_quad | RBRYY | compile error: cycle |

## Findings

1. **The drop is a bug.** Only one checker notices it: toda-bb reports
   `rig-structure: INCOMPLETE` (yellow) on 9 rigs under A, and all 9 go
   green under B. 8 of them are declared GREEN. The other four checkers
   accept the rig with or without the post-rig entry, and no verdict moves
   anywhere else. By the plan's own rule, fix this in `../trdl`.
2. **#5 is declared RED, but B makes it green on all five checkers.** It
   was also green on 4 of 5 under A, so the "bad post" this fixture
   describes isn't present in the compiled bytes. Either the fixture or
   the compiler is wrong. This is a todatests question.
3. **#16 can't be checked under either build.** Under A, no checker says
   green (js MissingHoistError, bb CORKLINE-SUCCESSION-FAILED, rust
   hoist MISSING, rignet yellow). Under B it's a real hash cycle. Since
   it's declared VALID, the TRDL as written can't produce what it
   describes. It should throw rather than silently drop.
4. Unrelated to the drop, from the same runs:
   - The `clj · toda-rig-checker` server returns HTTP 400
     `AssertionError (pairtrie? p)` on #13–16.
   - Both server checkers hit a `StackOverflowError` on #8 (a tether loop).
   - On #13/#14, rustoda says yellow (hoist MISSING) where the fixture
     declares RED (MISMATCH).
