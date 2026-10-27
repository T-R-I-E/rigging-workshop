# Post-rig drop: check 16 rigs both ways

`../trdl` compiles every hitch's post with a rigging entry `{lead → hoist}`.
`twist_deps` (`trdl/js/compile.js:94`) does not list the hoist as a dependency
of the post, so when the topo sort happens to build the hoist later,
`build_rig_lat` (`trdl/js/compile.js:64`) drops the entry silently. This
matches the Clojure `twist-maker` (`twist-deps` / `build-rig`). We suspect
it's a bug, but we haven't decided yet. These checker runs are what we need
to decide.

## The two builds
- **A, as shipped:** the current `../trdl`.
- **B, complete graph:** a scratch copy of `../trdl/js` with
  `compile.js:121` `if (pk.tag !== 'id') add(pv.id)` → `add(pv.id)`. Don't
  commit this to `../trdl`.

For each rig, compile both ways, run all four checker rows on each build,
and record the verdicts next to the declared colour.

## The 16 rigs (paths under `todatests/v1-tests/`)
Declared colour, then path. Under B, the first 15 gain the post-rig entry
and #16 becomes a genuine hash cycle, so it won't compile under B.

1. GREEN — `Complex_rigs/no_specific_property/attempt-to-trigger-tether-loop-false-positive.trdl`
2. GREEN — `Complex_rigs/no_specific_property/example_rig_from_spec.trdl` (drops 4 entries)
3. GREEN — `Complex_rigs/no_specific_property/fast_line_multiply_lashed_up_to_slow_line.trdl`
4. GREEN — `Complex_rigs/no_specific_property/indirect_tether_spliced_to_direct_tether.trdl`
5. RED — `Complex_rigs/no_specific_property/indirect_tether_spliced_to_direct_tether_bad_post.trdl`
6. GREEN — `Complex_rigs/no_specific_property/intermediate_line_change_tether_via_corkline.trdl`
7. GREEN — `Complex_rigs/no_specific_property/intermediate_line_change_tether_via_new_line.trdl`
8. RED — `Complex_rigs/no_specific_property/intermediate_line_change_via_tether_loop.trdl`
9. RED — `Complex_rigs/no_specific_property/lashing_2_hitches_to_identical-corkline_splice.trdl`
10. GREEN — `Complex_rigs/no_specific_property/lashing_2_non-consecutive_hitches_to_identical-corkline_splice.trdl`
11. GREEN — `Complex_rigs/no_specific_property/maximal_crossing_back_and_forth.trdl`
12. GREEN — `Complex_rigs/no_specific_property/maximal_time_crossing_splice.trdl`
13. RED (hitch MISMATCH) — `Hitch/meet_is_fast-prev_of_post/prev_chain_from_post_terminates_on_non-twist_before_reaching_meet.trdl`
14. RED (hitch MISMATCH) — `Hitch/meet_is_fast-prev_of_post/prev_chain_from_post_terminates_with_NULL_before_reaching_meet.trdl`
15. YELLOW (hitch.succession[n].prev MISSING) — `Hitch/meet_is_fast-prev_of_post/prev_chain_from_post_terminates_with_missing_prev_before_reaching_meet.trdl`
16. VALID — `Invariance/two_hitch_splice/corkline3_rigs_has_bogus_hoisting_quad.trdl` (cycle under B)

## What would settle it
- If B moves GREEN rigs to green on the checkers where A doesn't, the drop is
  a bug. Fix it in `../trdl`, and decide what #16 should do (throw, or drop
  with a warning).
- If A and B agree everywhere, the post-rig entry doesn't affect the verdict
  for these rigs. Fixing it is still spec-correct, but there's no urgency.

## Not in scope
Two other fixtures also drop rig entries, but for a different reason: their
hoisting-quad key names a non-twist (`s:null`, `s:symbol(ed25519)`), so these
are deliberately bad rigs, not an ordering issue:
`Basic_Lash_mechanics/bottom_corkline_is_a_subline_of_top_leadline/bottom_fastener_precedes_top_lead_and_has_NULL_prev.trdl`,
`Line_Segment/segment_begins_and_ends_with_fast_twists/provided_start_is_not_a_twist.trdl`.
