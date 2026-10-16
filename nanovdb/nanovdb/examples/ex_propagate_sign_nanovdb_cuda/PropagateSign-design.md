# PropagateSign design notes

Working design notes for `nanovdb/nanovdb/tools/cuda/PropagateSign.cuh` (PR 2361), kept next to the
planned example while the PR is in draft. To be removed before the PR leaves draft.

## Model

- **Active voxels** form the narrow band. Each has a value index, and so a sign in `deviceSigns`:
  - *negative* (inside): `sign == -1`;
  - *nonnegative* (outside): any other value. Zero is lumped in here.
- **Inactive voxels** are every other (i,j,k). Each has a ground-truth label, inside or outside, whether
  or not it is stored at the finest resolution. It can be represented as:
  1. an inactive voxel in an existing leaf (leaf mask bit);
  2. a childless slot of a lower node, i.e. an 8^3 block (lower mask bit);
  3. a childless slot of an upper node, i.e. a 128^3 block (upper mask bit);
  4. a root value tile or absent root space, i.e. a 4096^3 block (root-tile origin list).
- Every active value is a leaf voxel, and the root holds only child tiles (precondition 4). Childless
  slots of lower and upper nodes are still inactive tiles in NanoVDB's sense (in a `ValueOnIndex` grid
  their value is index 0, the background); those are exactly the inactive blocks of items 2 and 3.
- **Reference labeling.** The correct labels are those of a uniform flood fill over all of space at voxel
  resolution: start from the negative active voxels, treat nonnegative active voxels as walls, and spread
  across faces through inactive (and negative active) voxels. Inactive voxels reached are inside; all
  others are outside. Consequently, two face-adjacent inactive voxels always share a label. The
  hierarchical algorithm is correct iff it reproduces this labeling.

## Preconditions (contract with the caller)

None is checked by the operator; all must be guaranteed by how the input is built.

1. **No empty nodes.** Every leaf contains at least one active voxel, every lower node has at least one
   leaf child, and every upper node has at least one lower child. (With no active tiles, this is the same
   as: every node has at least one active voxel below it, i.e. the tree is pruned.)

   *If a leaf is empty:* its mask stays all zeros: the leaf fill only seeds from the leaf's own active
   voxels, and no later stage writes leaf masks. In its parent lower node the leaf is a child slot, so it
   is also a wall for the lower fill. An empty leaf therefore acts as a solid block of outside, even when
   it lies entirely inside.

   *If a lower (or upper) node is empty:* its childless slots form one region that borders no child, so
   it can only be seeded by finer nodes of *neighboring* nodes across its faces. If those neighbors offer
   only childless slots, nothing seeds it; its parent treats it as a wall, so its slots stay unlabeled.
   `needsRootPropagation` (`mRootMask.size() > mUpperInteriorMasks.size()`) also assumes every upper node
   lies inside the active bbox, which holds when no upper node is empty.

   *Which builders guarantee it:*
   - `TopologyBuilder` alone does **not**. It drops upper nodes with no lower child (`countNodes`), but
     creates a lower node for every bit set in the densified upper masks, even when that node's leaf mask
     is all zeros (`EnumerateNodesFunctor`, `util/cuda/Morphology.cuh`), and creates a leaf for every bit
     set in the densified lower masks without checking that its voxel mask, filled in later by the caller,
     ends up non-empty. Whether a given caller (`DilateGrid`, `RefineGrid`, ...) can produce empty nodes
     depends on how it sets those masks.
   - **`PruneGrid` output does.** `PruneInternalNodesFunctor` keeps a leaf only if its active mask
     intersected with the retain mask is non-empty, and only then sets the leaf's bit in its lower mask
     and the lower node's bit in its upper mask. `PruneLeafMasksFunctor` sets the output leaf mask to that
     same non-empty intersection. So every leaf has an active voxel, every lower node has a leaf, and (by
     `TopologyBuilder`'s rule) every upper node has a lower node.
   - `MeshToGrid` ends with exactly such a `PruneGrid` pass ("Pruning empty leaves", with an all-ones
     retain mask), so narrow bands from `MeshToGrid` satisfy precondition 1.
   - Any `TopologyBuilder`-based output has only child tiles at the root (`root.mTableSize =
     nodeCount[2]`, each tile `setChild`), so it never contains root value tiles.

2. **Two-sided shielding.** Over face-connected paths (which may pass through any voxels):
   - (a) any path from an inactive *outside* voxel to a negative active voxel transits through at least
     one nonnegative active voxel;
   - (b) any path from an inactive *inside* voxel to a nonnegative active voxel transits through at least
     one negative active voxel.

   That is, each inactive region is walled off by active voxels of its own sign. Under the reference
   labeling (adjacent inactive voxels share a label) these reduce to local conditions: no negative active
   voxel is face-adjacent to an inactive outside voxel, and no nonnegative active voxel is face-adjacent
   to an inactive inside voxel. A symmetric narrow band (at least one active voxel on each side of the
   zero crossing) satisfies both.

   *If (a) is violated:* the flood leaks into the exterior and spreads through it, up through the
   coarser levels, possibly marking large parts of the outside as inside. (This matters if the labels are
   meant to match the geometry; under the reference labeling it is what makes the two agree.)

   *If (b) is violated:* inside voxels can be missed. Example: a leaf with a full plane of nonnegative
   active voxels at local x = 4, outside for x < 4, inactive inside for x > 4, reached only through the
   leaf's +x face. The leaf has no negative voxels, so a leaf-local fill leaves x > 4 unmarked.

   Neither side can be checked by the operator, since both refer to the labels of inactive voxels,
   which are what the operator computes.

3. **The unbounded region is outside.** No negative active voxel is face-connected, through inactive
   voxels, to the inactive space outside the bbox of the active voxels (this is 2(a) with "infinity"
   counted as outside). Then every inside voxel lies within the active bbox: anything outside it is
   inactive and connected to infinity. This justifies restricting the root flood to the root tiles that
   cover the active bbox, and it means an inside root region never touches the boundary of that array.

4. **Active values are voxels only, and the root holds only child tiles.**
   - (a) No active tiles at any level: every active domain is a leaf voxel. *If violated:* an active tile
     carries a sign that the code never reads; at the lower/upper levels it is a childless slot and at the
     root a non-child tile, so the fills treat it as passable inactive space. A nonnegative active tile
     then fails to block the flood, breaking 2(a).
   - (b) Every root tile is a child tile (no root value tiles, active or inactive). *If violated:* see the
     root value-tile seeding gap under Open points.

   Both hold for any `TopologyBuilder`-based output (including `PruneGrid` and `MeshToGrid`), whose root
   has only child tiles and whose active values are leaf voxels.

## Results

- **Leaf locality.** Under preconditions 1 and 2(b), flood filling each leaf in isolation (seeds: its
  negative active voxels; walls: its nonnegative active voxels) gives exactly the reference labels of
  the leaf's inactive voxels. No leaf-to-leaf propagation is needed.

  *Sound:* a path inside the leaf is a path in space, so anything reached locally is reached globally.

  *Complete:* let v be an inactive inside voxel of leaf L, and C its component in L after removing the
  nonnegative active voxels. If C contains a negative active voxel, v is reached. Otherwise C is all
  inactive, hence all inside, and every voxel of L adjacent to C but not in C is nonnegative active,
  which 2(b) forbids. So nothing in L borders C; since the leaf is connected, C = L, so L has no active
  voxels, contradicting precondition 1.

- **Leaf sweep bound.** Under preconditions 1 and 2(b), a Jacobi leaf fill needs at most 21 sweeps that
  turn voxels on, plus one that confirms convergence (22 loop iterations).

  An inactive inside voxel is reached after exactly its Manhattan distance to the nearest negative active
  voxel of its leaf: walls (nonnegative active voxels) never border the inside region, since 2(b) means
  any wall facing it is lined with negative active voxels, which are seeds at sweep 0. So no wall forces
  a detour, and no serpentine path is possible. The maximum Manhattan distance in an 8^3 leaf is
  7 + 7 + 7 = 21, reached by a single negative active voxel at (0,0,0) with the other 511 voxels inactive
  and inside (consistent with all preconditions).

  Without 2(b), walls could force serpentine paths of hundreds of voxels; the only hard bound would be
  the 511 inactive voxels, which is what the current code's `MaxPropagationSweeps = 512` covers.

- **Hierarchy completeness.** Under preconditions 1-4, propagating only upward, level by level (leaf -> lower -> upper -> root), labels every
  inside childless slot. No downward or same-level propagation is needed.

  *Lemma (inside faces).* If a child node C is face-adjacent to an inside childless slot s, every voxel
  on C's face toward s is inside: an inactive face voxel touches an inactive inside voxel of s, so it
  shares the label; an active face voxel must be negative, by 2(b).

  *Lower slots.* Let K be a connected set of inside childless slots of a lower node N (child slots
  are walls). N has a leaf (precondition 1), so K is not all of N; N's slot grid is connected, so some
  slot bordering K is outside K, i.e. holds a leaf L. By the lemma, L's face toward K is all inside, and
  by leaf locality L's mask has those bits on. `FaceSeedFunctor<0>` probes the block across that face,
  which is a slot of K, and seeds it. The lower fill spreads from that seed over all of K.

  *Upper slots.* Same argument: K borders a lower child N of U, and N's face toward K is all inside.
  That face is a 16x16 grid of 8^3 patches. A leaf patch seeds K directly (its `FaceSeedFunctor<0>`
  probe returns level 2); a childless lower-slot patch is inside, so it was already labeled at the lower
  level, and `FaceSeedFunctor<1>` seeds K from it. This is why leaves seed every coarser level directly:
  `FaceSeedFunctor<1>` skips N's child slots, so a lower face covered entirely by leaves would otherwise
  seed nothing.

  *Root.* Same argument one level up. An inside root region K borders some upper node U (precondition 3:
  K never reaches the boundary of the root array, so it is not all of it); U's face toward K is all
  inside, and each of its patches (childless upper slot, childless lower slot, or leaf) seeds K in
  stage 6, 4 or 2 respectively.

  *Soundness.* A slot is seeded only when it touches an inside voxel, and the slots joined during a fill
  share faces, so every labeled slot is truly inside.

  *Stage order.* Each level's seeds come only from finer levels that are already final, and each fill
  runs after all its seeds have been written (seeds in stages 2 and 4, upper fill in stage 5, root fill in
  stage 7).

## Unified node-local propagator (proposed)

### Current code

There are three separate fill implementations:

| | threads | state | updates | seeds | walls |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `LeafPropagationFunctor` | 1 per voxel (512) | 1 byte/voxel, shared | Jacobi (barrier between read and write) | active, sign -1 | active, sign >= 0 |
| `InternalPropagationFunctor<1/2>` | 512, each looping over 8 or 64 slots | bitmask words, shared, `setOnAtomic` | asynchronous (no barrier within a sweep) | slots seeded by `FaceSeedFunctor` | `childMask()` |
| `RootPropagationFunctor` | 1 block of 256 | 1 byte/position, global | asynchronous, plain byte stores | slots seeded by `FaceSeedFunctor` | `RootWallFunctor` (upper children) |

The asynchronous fills still converge to the same fixed point (updates only turn bits on, so every
order reaches the same reachable set), and their stopping test is sound (a sweep that writes nothing
reads a consistent state). Only the sweep count is nondeterministic. But the inconsistency with the
leaf fill, the atomics, and the formal races (plain loads of words updated with `atomicOr`; plain byte
stores at the root) are avoidable.

### Proposal

The leaf and internal fills solve the same problem: given `Mask<Log2Dim>`-shaped seeds and walls, compute
everything reachable from the seeds without crossing a wall. Only the setup differs per level. So:

- **One fill, templated on `Log2Dim`**, shared by leaf (3), lower (4) and upper (5) nodes.
- **State: one byte per slot in shared memory** (inside / not inside): 512 B for a leaf, 4 KB for a lower
  node, 32 KB for an upper node. This is the only shared array.
- **Thread per slot.** At most 1024 threads fit in a block, so internal nodes cannot be one thread per
  slot; each thread owns a fixed set of slots (1, 8 or 64), strided by the block size.
- **Walls stay in registers.** A slot's update needs only its own wall bit and whether any neighbor is
  inside; it never asks whether a neighbor is a wall. So a thread holds the wall bits of the slots it owns
  in one `uint64_t` register (leaf: a single flag, as `isActive` today; lower/upper: read straight from
  `childMask().words()`).
- **Deterministic Jacobi sweeps.** Each thread records the decisions for its slots in a `uint64_t`
  register, then a barrier, then it writes the bytes it owns. No atomics, since every byte has a single
  owner. Stop on a sweep with no change, as today.
- **Output** packed into the `Mask` words with `__ballot_sync`, as the leaf does today.
- **Per-level setup**, done in the same launch with the same thread-to-slot mapping:
  - leaf: thread n reads `signs[leaf.getValue(n)]` and sets its seed byte and wall flag directly (no
    separate pass to build masks);
  - lower/upper: seed bytes from the bits `FaceSeedFunctor` set, wall bits from `childMask()`.

The root keeps its own fill: it is a dense array of arbitrary size, not a `Mask<n>`. It could adopt the
same Jacobi-with-register-decisions pattern to remove its races.

### Alternative considered: word-parallel bitwise fill

Each thread owns whole 64-bit mask words and spreads them with shifts: since `n = (x << 2L) | (y << L) | z`,
a word is a contiguous slab (`Mask<3>`: word = x, ±y = shift by 8; `Mask<4>`: word = 4x + y/4, ±y = shift
by 16 with carry from word ±1, ±x = word ±4; `Mask<5>`: word = 16x + y/2, ±y = shift by 32 with carry,
±x = word ±16; ±z = shift by 1 with the wrap masked out). One sweep is `new = (I | spread(I)) & ~walls`,
with 64 slots per instruction, no atomics, deterministic.

Not pursued for now:
- the fills are probably not the bottleneck: the leaf stage is likely dominated by the per-voxel global
  reads `leaf.getValue(n)` / `signs[...]`, and lower/upper nodes are few;
- a leaf has only 8 words, so leaves would need packing several per warp or block, while the sign lookup
  is inherently per voxel: setup and fill would need different thread mappings and an extra mask-building
  step;
- more complex shift/carry logic per level.

Measure first (`setVerbose(1)` times each stage). If the lower/upper fills ever matter, the word-parallel
fill can replace the shared fill function without changing its interface.

### Measurements

Three implementations, run on the grid and signs produced by `MeshToSDF` for 9 meshes (bunny, armadillo, cow, dragon,
house, tree, sportsCar, oilrig at resolution 2048; hairball at 1024), RTX PRO 3000 Blackwell laptop GPU at a 60 W
power limit, median of 7 runs. All three produce identical masks at every level in all cases.

- **Current code** (this PR).
- **Unified**: the proposal above, implemented as one `NodePropagationFunctor<Level>` for leaf, lower and upper.
- **Word-parallel**: a variant of the alternative above, with one warp per node at every level. Lane x holds x-slice x
  of the mask in registers (`Dim²/64` words: 1, 4 or 16). ±z and ±y are shifts within a lane, and ±x is
  `__shfl_up/down_sync`. Leaf seeds come from the per-voxel sign reads, spread over all 32 lanes and packed with
  `__ballot_sync`. Termination uses `__any_sync`. The same warp then tests the 6 faces and seeds the coarser level,
  so each level is a single kernel.

Stage times of the current code, as a share of `propagate()`:

| stage | share |
| :-- | :-- |
| leaf fill | 63–77% |
| seeding from leaf faces | 16–32% |
| lower + upper fills | 1–6% |

`propagate()` in ms:

| | bunny | armadillo | cow | dragon | house | tree | sportsCar | oilrig | hairball |
| :-- | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| current | 10.82 | 7.64 | 4.86 | 8.27 | 22.75 | 2.80 | 8.64 | 11.06 | 12.18 |
| unified | 11.43 | 8.07 | 5.26 | 8.80 | 23.50 | 2.99 | 9.01 | 11.53 | 12.12 |
| word-parallel | 1.21 | 0.84 | 0.61 | 0.98 | 3.26 | 0.53 | 1.54 | 1.82 | 2.18 |

How the results bear on the points above:

- **The leaf fill is the bottleneck, not the global reads.** The word-parallel leaf kernel performs the same per-voxel
  reads and also seeds the coarser level, yet takes 1.16 ms on bunny, against 8.28 ms for the current leaf fill
  alone. So the reads account for at most about 14% of the current leaf fill.
- **The unified fill is 0–8% slower overall.** Its leaf fill is 7–22% slower than the current one. Its lower fill
  is 13–29% faster on 6 of the 9 meshes. A byte per slot and Jacobi updates remove the atomics and the races, but not
  the per-slot work.
- **The word-parallel fill is 5–9× faster overall.** Leaf packing and the different mappings are handled inside one
  kernel: one warp per leaf, all 32 lanes for the sign reads, and `__ballot_sync` to build the words. A single
  template on `Log2Dim` covers all three levels.

### Comparison with SignedFloodFill

`tools::cuda::SignedFloodFill` solves the same problem for float grids, by writing ±background into the grid's own
inactive values. The three operators below were run on the grid and signs that `MeshToSDF` produces for 10 meshes,
on the same GPU at the same 60 W power limit. Each time is the median of 7 runs, averaged over 2 passes.

- **PropagateSign, one byte per slot**: the code in this PR.
- **PropagateSign, one bit per slot**: the same stages, inputs and outputs; only how a node is stored and updated
  changes. One warp handles one node and keeps its mask in registers, one bit per slot: lane x holds x-slice x
  (1, 4 or 16 64-bit words for a leaf, lower or upper node). A sweep updates all slots at once with word
  operations: neighbors along y and z are bit shifts within a lane, and neighbors along x come from the adjacent
  lanes through warp shuffles. A warp vote detects a sweep that changes nothing. The same warp then checks the
  node's six faces and seeds the coarser level, so each level takes a single kernel. This is the word-parallel
  variant above.
- **SignedFloodFill**: `tools::cuda::SignedFloodFill<float>` with the fix of PR 2358, on a float grid with the
  same topology whose active values are -1 or +1 from the signs. The time covers its `operator()` on that float
  grid; building the float grid from the index grid (`indexToGrid`) is not included.

All three label every inactive leaf voxel and every childless lower and upper slot the same way. On the sphere (a
convex mesh), PropagateSign and SignedFloodFill both match the exact inside/outside at all 133 M inactive leaf
voxels that can be judged. Resolution is the number of voxels along the longest side of the mesh's bounding box.

| mesh | resolution | active voxels | PropagateSign, byte (ms) | PropagateSign, bit (ms) | SignedFloodFill (ms) |
| :-- | --: | --: | --: | --: | --: |
| bunny | 2048 | 59.2 M | 10.86 | 1.20 | 6.21 |
| armadillo | 2048 | 40.6 M | 7.68 | 0.83 | 4.44 |
| cow | 2048 | 27.2 M | 4.75 | 0.61 | 2.90 |
| dragon | 2048 | 43.5 M | 7.96 | 0.95 | 4.58 |
| house | 2048 | 144.6 M | 23.51 | 2.66 | 26.3 \* |
| tree | 2048 | 28.8 M | 2.73 | 0.53 | 3.24 |
| sportsCar | 2048 | 107.1 M | 8.64 | 1.56 | 7.52 |
| oilrig | 2048 | 125.2 M | 11.19 | 1.83 | 9.66 |
| hairball | 1024 | 146.4 M | 12.89 | 2.34 | 13.64 |
| sphere | 2048 | 78.7 M | 15.65 | 1.67 | 8.14 |

\* SignedFloodFill on house ranged from 15 to 30 ms across 10 runs; the median is shown. Every other entry differs
by at most 7% between the two passes.

- **One bit per slot** is 4.8–6.2× faster than SignedFloodFill (house: 6–11× over its range), and 5–9× faster
  than one byte per slot.
- **One byte per slot** is 1.2–1.9× slower than SignedFloodFill on 7 of the 10 meshes, faster on tree, and about
  the same on hairball; on house the range of SignedFloodFill decides neither way.

## Open points

- **Root value tiles are never seeded (excluded by precondition 4(b)).** `probeChildlessSlot` returns 0
  for a root tile that is not a child, so no face seeds it; but `RootWallFunctor` does not treat it as a
  wall either. An inside value tile is then labeled only if the root fill reaches it from another seeded
  position; one that can only be seeded directly by an upper face (e.g. a single value tile enclosed by
  upper nodes) stays unlabeled, although absent space in the same place would be labeled. With 4(b) in
  the contract this branch is unreachable: replace it with an assert (or, to support root value tiles
  later, return 3 for any non-child root tile; the level-3 branch of `seedAcrossFace` already derives
  the array position from `ijk`).
- **Sweep counts at the coarser levels.** In lower and upper nodes the walls are child slots, which are
  not lined with seeds (seeds arrive only through faces from finer levels), so the leaf sweep-bound
  argument does not carry over. Without detours a Jacobi fill needs up to 45 (lower) or 93 (upper)
  sweeps; detours around children could add more.

## Code-level review findings

Smaller items noted against `PropagateSign.cuh` as of commit `668691585`:

- **Sign convention docs.** The constructor's `@param deviceSigns` says "-1 inside and +1 outside", but
  the code tests `== int8_t(-1)`, so any other value (including 0) is outside. Document it as "-1 for
  inside (negative), anything else for outside (nonnegative)", and that mapping zero to nonnegative is
  the caller's job.
- **Preconditions undocumented.** None of preconditions 1-4 appear in the header; the class `@details`
  should state them as the caller contract.
- **Leaf sweep limit.** `MaxPropagationSweeps = 512` (leaf) could be 22 under the preconditions; the
  `NANOVDB_ASSERT` after the loop would then also catch inputs whose detours violate 2(b).
- **Stale comments.**
  - The leaf-fill comment weighs a scanline fill against Jacobi for "long corridors"; under the
    preconditions corridors cannot occur inside a leaf.
  - The stage 3/5 section comment says the lower/upper fills use "sweeps like those of the leaf fill",
    but the leaf fill is Jacobi (barrier between read and write) while the lower/upper and root fills are
    asynchronous (no barrier within a sweep).
- **Formal races.** The asynchronous fills read words that other threads update in the same sweep
  (plain loads against `setOnAtomic`; plain byte loads/stores in the root fill). Benign, since every
  racing writer stores 1, but avoidable with the proposed unified fill.
- **Open `todo`s:** naming of the interior / invert masks, `probeChildlessSlot`'s name, and renaming
  `signs` to `signSidecar`.
- **Packaging.**
  - `tools/cuda/PropagateSign.cuh` is not in the install list in `nanovdb/nanovdb/CMakeLists.txt` (unlike
    `tools/cuda/SignedFloodFill.cuh`), so it will not be installed.
  - No unit test. A GPU regression test from the earlier draft exists
    (`examples/propagate_sign_test/propagate_sign_test.cu` in commit `4e2e13a41` on `sifakis/mesh-to-sdf`).
  - No example yet; this directory is reserved for it (needs a `nanovdb_example(NAME ...)` entry).

## Update 2026-10-15: one bit per slot

`PropagateSign.cuh` now uses the one-bit-per-slot fill measured above ("word-parallel" under Measurements,
"PropagateSign, one bit per slot" under Comparison with SignedFloodFill), as changes on top of commit `d28a38843`.
The sections above are left as written and still describe the one-byte-per-slot code with seven stages; this
section lists what differs.

### Stages

Each fill and the seeding from the faces of the same nodes now run in one kernel, so the seven stages become four:

| new stage | function | old stages |
| :-- | :-- | :-- |
| 1: fill leaves, then seed coarser slots from their faces | `fillLeafAndSeedCoarserLevels` | 1, 2 |
| 2: fill lower nodes, then seed coarser slots from their faces | `fillLowerAndSeedCoarserLevels` | 3, 4 |
| 3: fill upper nodes, then seed root positions from their faces | `fillUpperAndSeedCoarserLevels` | 5, 6 |
| 4: fill root positions | `fillRootInteriorMasks` (unchanged) | 7 |

Stage 4 still runs only when `needsRootPropagation`. Stage 3 always seeds, unlike old stage 6; when every root
position in the active bbox has an upper node, no childless root position is left for it to seed, so it writes
nothing. The argument under Results carries over: seeds still come only from finer levels finished in earlier
kernels, through the same `seedAcrossFace` call; `FaceSeedFunctor<L>` there is now the seeding at the end of
`BitFloodFunctor<L>`.

### Code

- `WarpSlicedMask<Log2Dim>`: a node mask (`Mask<Log2Dim>`) held in registers by one warp. Lane x holds x-slice x
  (1, 4 or 16 64-bit words for a leaf, lower or upper node); bit `(x * Dim + y) * Dim + z` is slot (x, y, z).
  `faceNeighbors()` gives every slot that has an on face neighbor: ±z and ±y are shifts within a lane (with the
  wrap between rows masked out, and carries between a lane's words), and ±x comes from lanes x ± 1 through
  `__shfl_up/down_sync`. `fromSlots` builds a mask from a per-slot test with `__ballot_sync`; `facesWithBits` and
  `differsAnywhere` are warp votes (`__any_sync`).
- `BitFloodFunctor<BuildT, Level>`: one warp per node, four nodes per 128-thread block, for all three levels.
  - Setup: in a leaf, the seeds are the active voxels with sign -1 (the sign reads are spread over all 32 lanes)
    and the inactive voxels are open; in a lower or upper node, the seeds are the bits finer levels set in its
    mask and the childless slots are open.
  - Fill: Jacobi sweeps `interior |= open & interior.faceNeighbors()` until a sweep changes nothing.
  - Seeding: lanes 0-5 each take one face and call `seedAcrossFace` if that face has an inside slot.
- Removed: `LeafPropagationFunctor`, `InternalPropagationFunctor`, `FaceSeedFunctor`, `faceSlotIndex`,
  `emitSeedsToCoarserLevels`, and `fillLeafInteriorMasks` / `fillLowerInteriorMasks` / `fillUpperInteriorMasks`.
- Unchanged: the class interface and outputs, `initializeMasks`, the root stage, `Face`, `faceNeighbor`,
  `probeChildlessSlot`, `seedAcrossFace`, `rootTilePosition` and `rootTileIndex`.
- Sweep bound: `SlotCount + 1` sweeps (513, 4097 or 32769), with a `NANOVDB_ASSERT` after the loop as a backstop.
  Every sweep but the last turns on at least one slot, so the loop always stops on a sweep that changes nothing.
  The tighter bounds discussed above (22, 45, 93) are not used.

### Effect on the points above

- **Unified node-local propagator.** Superseded by this fill rather than by the one-byte-per-slot proposal: one
  template covers leaf, lower and upper nodes, every fill is Jacobi and deterministic, and no fill uses atomics.
  Atomics remain only where several nodes seed the same coarser slot (`setOnAtomic` in `seedAcrossFace`).
- **Formal races.** Gone from the leaf, lower and upper fills. The root fill is unchanged and keeps its plain byte
  loads and stores.
- **Stale comments.** The stage 3/5 comment is gone. The section comment above the new fills still weighs a
  scanline fill against Jacobi.
- **Leaf sweep limit** and **Sweep counts at the coarser levels.** Still open; they now concern the one loop in
  `BitFloodFunctor`, whose bound is `SlotCount + 1`.
- Open points on root value tiles, the other review findings, the open `todo`s and packaging are unchanged.

### Verification

On the same GPU at the same 60 W power limit:

- Masks at every level are identical to those of the one-byte-per-slot code on the 10 meshes of the table above.
- Run back to back in the same program with the one-bit-per-slot code measured above, `propagate()` times differ
  by at most 10% either way with no consistent direction (bunny 1.21 vs 1.18 ms, house 2.68 vs 2.61 ms, hairball
  2.18 vs 2.18 ms), apart from one slow run of the earlier code on oilrig.
- The GPU regression test from the earlier draft (`propagate_sign_test.cu`, 14 cases) passes, also with asserts
  enabled.
- The header compiles on its own against this branch with `--Werror=all-warnings`, with and without optimization,
  and without register spills.
