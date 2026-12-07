# LESSONS.md — Rubik's Cube solver, run 20261206

Base: v4 solver from the 20261129 run (never submitted), adapted to the
20261206 kit. The new practice set is a DIFFERENT set from the 20261129 run
(all 10 cubes differ). House baseline (two-phase 1.0.0) and v4 measured on
every set below with the kit's own checker.

## Baselines (score / 1,000,000; solution-length sum)

| set | house baseline | v4 (as shipped) | v4 lengths |
|---|---|---|---|
| practice (20261206) | 585,405 (sum 217) | 716,323 (sum 188) | 19,19,19,19,19,20,20,18,19,16 |
| fresh set A | 593,111 (sum 216) | 715,743 (sum 189) | 18,20,18,19,18,19,19,19,19,20 |
| fresh set B | 617,151 (sum 215) | 793,250 (sum 181) | 17,17,19,19,19,18,16,19,18,19 |
| fresh set C | 568,592 (sum 216) | 718,663 (sum 182) | 18,18,19,19,18,18,19,19,16,18 |

v4 beats the house baseline by ~131k (practice), ~123k (A), ~176k (B),
~150k (C). Mean v4 ~736k vs mean baseline ~591k. Wall time ~48-52s per
full run on this box (table generation only ~1.9s; search ~3.06M nodes/s;
150M-node pool). The 60s wall budget leaves ~9s of headroom here, so any
config that grows the pool must first buy speed or cut waste.

Practice pars: i001 16, i002 14, i003 15, i004 14, i005 16, i006 14,
i007 16, i008 15, i009 15, i010 15. One move better on a cube is worth
roughly +4.2k to +6.5k score (par 14: 20->19 is +4,230; par 16: 20->19 is
+5,530; par 15: 19->18 is +5,700).

## Practice-set pass flow (v4 config, SOLVER_DEBUG trace)

- Pass 0 breadth (d1<=12, 6 frames): 23.4M nodes. Solutions
  19,20,20,20,19,20,20,18,20,16 (sum 192).
- Pass 1 sweep (d1<=12, reserve 120M): 6.6M nodes, ZERO wins on this set.
  It stopped after i002/i003/i004 when the pool fell under the reserve.
- Pass 2 ord1 round (d1<=14, callCap 7M, 9 calls): 63.0M nodes. Wins:
  i002 20->19, i004 20->19, i009 20->19 (all at d1=13, p2=6). The other
  six calls burned 7M each for nothing.
- Pass 3 ord0 dive (d1<=15, callCap 20M): 56.9M nodes. Win: i003 20->19
  (d1=13, p2=6). i006 null, i007 null (pool exhausted mid-call).
- Pass 4 ord1 dive and pass 5 ord0 d1<=14 round NEVER RAN (pool empty).
- Final: 19,19,19,19,19,20,20,18,19,16 (sum 188), 716,323.

## Win-position instrumentation (callUsed = nodes used inside the call
## when the winning leaf was found)

Pass-2 wins landed at callUsed 3.56M, 0.77M, 2.19M — all by 3.6M
of the 7M cap, all at d1=13. (The 6.40M win in the same run was pass 3's
ord0-dive win, i003 at d1=13.) The post-win burn is the d1=14 enumeration:
for the 0.77M win, ~6.2M nodes of the call were spent after the win.
Levels d1<=12 cost under ~0.3M per call; d1=13 is the expensive level
(several M); d1=14 is ~10x d1=13 and never finishes inside a 7M cap.
Consequence: stopping a pass-2 call after its d1=13 level (d1Max=13, or
stop after the first improving level) keeps all four observed wins and
frees the d1=14 burn. No-win calls still pay the full d1=13 enumeration,
so the saving is bounded by the d1=14 share, roughly 10-25M across the
nine calls. (To be verified by experiment.)

## Scout map, new practice set (single-cube d1<=15 dives, 45M call cap)

ord0 / ord1 bests: i001 19/19, i002 20/19, i003 19/20, i004 20/19,
i005 19/19, i006 20/20, i007 20/20, i008 18/18, i009 19/19, i010 16/16.
No cube improves over the v4 incumbents at 45M on ord0/ord1: the
all-bests frontier at this budget IS the current sum 188. The remaining
headroom on this set needs deeper dives (>45M), other frames (ord2-ord5),
or more nodes per second. The v4 config already harvests everything a
45M dive finds here.

## Experiments (each: practice score, then fresh sets A/B/C/D/E)

Score table (practice / A / B / C / D / E; house baseline in brackets):

| config | practice | A | B | C | D | E | mean |
|---|---|---|---|---|---|---|---|
| v4 (E0) | 716,323 | 715,743 | 793,250 | 718,663 | - | - | 735,995 (4 sets) |
| GAP=4 | 716,323 | 715,743 | 793,250 | 718,663 | 719,772 | 730,561 | 732,385 |
| d1max13 | 716,323 | 720,604 | 793,250 | 718,663 | 719,772 | 730,561 | 733,196 |
| combo (d1max13+nopass1) | 716,323 | 720,604 | - | - | - | - | - |
| lean (combo, pass0 cap 600k) | 716,323 | 720,604 | 793,250 | 713,703 | - | - | REJECTED |
| L2 (lean, pass2 cap 5M) | 716,323 | 720,604 | 793,250 | 713,703 | - | - | REJECTED |
| pool 140M | 716,323 | 715,743 | - | - | - | - | REJECTED |

*Mean over all six sets (practice + A-E). GAP=4 and d1max13 were both
measured on all six and are identical on every one except set A, where
d1max13 gains +4,861 over GAP=4.
Baselines: practice 585,405; A 593,111; B 617,151; C 568,592; D 578,017;
E 599,531 (mean 590,301). Final entry mean 733,196 over six sets, +142,895
over the baseline mean.

### E0 — v4 as shipped (reference)
- Practice 716,323 (sum 188), A 715,743, B 793,250, C 718,663.
- Wall 51.3s / 51.9s / 49.0s / 47.5s. Byte-identical double run on
  practice: yes. All solved and valid: yes.

### E1 — phase-2 gap cap (GAPCAP 4 vs 12)
- Finding: on the ord2/ord3 frames a 45M dive burns its whole budget in
  phase 2 at d1=10-11 (p2used 18-26M per level, p1used ~3k) and finds
  NOTHING, while the same dive on ord0 finds 20 in ~560k nodes. The
  phase-2 iterative deepening (lim up to lb2+12) is a black hole on bad
  frames: leaves whose true phase-2 distance exceeds the lower bound by
  more than the cap can never be solved, but each still burns up to
  leafCap nodes.
- Measured win gaps (p2 - lb2) over 40 wins in a full run: 12x0, 11x2,
  6x3, 6x4, 4x5, 1x6; max 6. All gap>=4 wins are pass-0 intermediate wins
  (totals 19-25, improved later in the same call); every round/dive win
  has gap <=3.
- Result: GAP=4 is EXACTLY NEUTRAL on all six sets (identical lengths
  everywhere). KEPT as cheap insurance against the black hole on bad
  frames; it changes no measured trajectory.
- Note: the cap does not free nodes in pass 0 (the per-attempt callCap
  binds there), it only changes what the nodes are spent on.

### E2 — ord1 round d1Max 14 -> 13
- Rationale: all observed round wins land at d1=13; the d1=14 enumeration
  inside a 7M cap explores a negligible fraction of the level and never
  produced a win on any measured set.
- Result: practice/B/C/D/E identical, set A +4,861 (i010 20->19, funded
  by the freed nodes reaching the ord0 dive). KEPT. Mean +1,215 over v4
  on the four sets both were measured on.

### E3 — drop pass 1 (sweep)
- Practice/A/B neutral (identical scores). The sweep found zero wins on
  any measured set. DROPPED from the combo test, but the final entry
  KEEPS pass 1: d1max13 alone matches the combo everywhere, and the sweep
  is cheap insurance for sets where a d1<=12 win survives pass 0's
  callCap truncation. No measured cost to keeping it.

### E4 — pass 0 callCap 1.2M -> 600k ("lean")
- Rationale: all pass-0 wins on practice land by callUsed 346k; bad-frame
  attempts burn the full 1.2M on the p2 black hole.
- Result: practice/A/B identical, set C REGRESSED 718,663 -> 713,703
  (i002 18->19: a pass-0 win on set C lands after 600k). REJECTED.
  Lesson: per-call win positions measured on one set do not transfer to
  fresh sets; cap cuts need multi-set validation.

### E5 — ord1 round callCap 7M -> 5M (L2)
- Rationale: practice round wins land by 3.56M.
- Result: practice/A/B identical, set C REGRESSED 718,663 -> 713,703
  (a set-C round win lands in the 5-7M band). REJECTED. Same lesson as E4.

### E6 — pool 150M -> 140M (wall-time safety)
- Result: practice identical, set A REGRESSED 720,604 -> 715,743 (the
  last 10M nodes fund i010's crack in the ord0 dive). REJECTED: the
  marginal nodes are productive, and wall time on this box is dominated
  by load noise (47-60s across runs at either pool size), so the cut buys
  no reliable wall margin. Pool stays 150M. Wall times observed for the
  final entry: 47-58s; the grader's clean container is expected to be at
  the fast end, but this is the main residual risk (a >60s run scores 0).

### E7 — ord2/ord3 frames in dives
- Scout: 45M dives on ord2/ord3 find NO solution at all (best=0) for
  i001/i006/i007 — the p2 black hole (see E1). REJECTED; dives stay on
  ord0/ord1 only.

### E8 — fallback bug (found while scouting E7)
- `solveState`'s good-enough break (`bestLen <= targetLen`) fires before
  any solution exists when initBestLen == targetLen (99 == 99), so the
  fallback path could never search. Fixed with a `best !== null` guard.
  The fallback never triggers in any measured run (pass 0 always finds
  solutions), so the fix changes no measured trajectory; it is included
  because it is clearly correct.

### Rejected without a full test (prior rounds' evidence, re-confirmed)
- Speed work on the phase-1 hot loop: rounds 3-5 already tried prune
  reordering, unconditional lookups, depth-2 unroll, block-min summaries;
  all slower or neutral. Table generation is only ~1.9s of ~50s.
- Deeper single-cube cracks (i006/i007 at 20): 45M dives on ord0/ord1
  find nothing better; a crack needs ~68M+ nodes for one cube, which the
  150M pool cannot fund alongside everything else.
- Reordering dives before the round, or dropping the ord0 dive: the
  ord0 dive is the only pass that finds i003's 19 on practice (ord1
  dives find 20 there), so it stays.

## Final entry (shipped)
- `entry/main.ts`: v4 + d1Max 13 in the ord1 round + GAPCAP 4 (hardcoded)
  + fallback guard. All experiment env overrides removed (the shipped
  file reads only MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR, as the kit's
  starter does). 32,793 bytes.
- `entry/README.md`, `entry/LICENSE` (MIT).
- Verified: practice 716,323 (lengths 19,19,19,19,19,20,20,18,19,16);
  setD 719,772; setE 730,561 (reproduces the experiment configs exactly);
  all solutions valid per the kit checker; two runs byte-identical;
  entry total 38,153 bytes (grader-style 38,176, limit 1,048,576);
  non-ASCII scan over the entry: zero hits.
- Docker grade-local was NOT run (no docker on this machine); grading
  used plain node plus the kit's own checker (`program/scorer/checker/
  check.mjs`) and manifest pars, which is the same scoring code path.

