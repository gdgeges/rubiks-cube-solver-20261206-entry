# Rubik's Cube Solver - two-phase search with length reduction

A single-file Node program that solves every 3x3x3 cube in a set as shortly
as it can in the half-turn metric, inside one 60-second run for the whole
set of ten cubes.

## How to run

```sh
node main.ts
```

The program reads `<input>/<id>/cube.txt` for every id in the input
directory (a 54-letter facelet string in Kociemba order, faces U, R, F, D,
L, B) and writes `<output>/<id>/solution.txt` (moves separated by spaces,
each `U`, `U2`, `U'`, and so on). The directories default to `/input` and
`/output`; `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override them, as
the competition kit's starter does. Node 22 or later runs the file
directly (TypeScript types are stripped natively); plain JavaScript would
run as it is. Nothing is installed, nothing is read from the network, and
the program takes no input from the environment beyond those two directory
variables, so two runs on the same input write identical bytes.

## Approach

The solver is a two-phase (Kociemba) search in the style of min2phase,
with a length-reduction pass structure on top:

1. **Coordinates and pruning tables.** Each cube is held as corner/edge
   permutations and orientations. Phase 1 works in the twist (2187), flip
   (2048) and slice (495) coordinates, with pruning tables built by
   breadth-first search from the goal: twist x slice, flip x slice, and
   twist x flip. Phase 2 works in the subgroup G1 = <U, D, R2, F2, L2, B2>
   with corner permutation (40320), UD-edge permutation (40320) and slice
   permutation (24), pruned by corner x slice and edge x slice tables.
   All tables are built at startup in about two seconds; no table is
   shipped, so the repository stays small.
2. **Phase 1 + phase 2.** A depth-first search enumerates phase-1 paths
   of increasing length; at each phase-1 leaf, an iterative-deepening
   phase-2 search (bounded by the pruning tables) finishes the cube. The
   shortest total found wins. The phase-2 deepening is capped at four
   moves above the leaf's lower bound: measured wins never need more, and
   the cap stops the search from burning its budget on leaves whose
   phase-2 distance the tables badly underestimate.
3. **Frames.** The two-phase algorithm is tied to one axis, so the cube is
   also tried rotated (three axes) and inverted (solving the inverse cube
   and inverting the move sequence), six frames in all, ordered by their
   phase-1 lower bound. Solutions are mapped back to the original cube
   and merged (same-face neighbours combined).
4. **Passes over a shared node pool.** The whole run is budgeted by a
   counter of search nodes (never by the clock, so the run is
   deterministic). A quick breadth pass gives every cube a solution; a
   sweep and a single-frame round at phase-1 depth 13 then shave a move
   off the cubes that allow it; deep dives at phase-1 depth 15 spend the
   remaining pool on the cubes still longest. Later passes only touch
   cubes still above their threshold, and a pass stops as soon as a cube
   reaches its target length. The pool is 150,000,000 nodes.

## Local verification

Against the competition kit's practice set, scored with the kit's own
checker:

- Practice score 716,323 / 1,000,000 (house baseline two-phase 1.0.0:
  585,405). Solution lengths 19, 19, 19, 19, 19, 20, 20, 18, 19, 16.
- The same entry also beats the baseline on five freshly drawn sets
  (718,663-793,250 against baselines of 568,592-617,151).
- Two runs on the practice set write byte-identical outputs, all ten
  solutions verify as solving their cubes, and the run takes about
  50 seconds on one CPU, inside the 60-second budget.

## Files

- `main.ts` - the whole solver (entry point, run as `node main.ts`).
- `README.md` - this file.
- `LICENSE` - MIT.

## Attribution

The cubie model and the facelet tables follow the subject's own
definitions in the competition kit (`generator/subject/cube.mjs`,
cubejs-derived, MIT). The two-phase algorithm is Kociemba's; the
search structure follows the public min2phase approach of enumerating
phase-1 solutions and finishing each with a bounded phase-2 search. No
third-party code is copied into this file: the tables are computed at
startup and the search is written from scratch for this entry.
