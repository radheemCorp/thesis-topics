# QACM Implementation vs Paper: Divergence Register

Where `surrogate_xapps/cmc.py` and its callers differ from
**QACM, arXiv 2405.07324v2**. This is an implementation-fidelity register, not a
critique of the paper: every entry states what the paper specifies, what this
repository does instead, and whether the difference can change the returned
`p*`.

Companion documents:

- [`REPORT.md`](REPORT.md) §8–§9 — whether the paper's *published operating
  points* reproduce.
- [`ICP-MAPPING-AND-TESTBED-DATA.md`](ICP-MAPPING-AND-TESTBED-DATA.md) — the
  xApp/KPI mapping and data provenance problems.
- [`../usage/RUNNING_CMC.md`](../usage/RUNNING_CMC.md) — how the CMC is run.

Paper section numbers below refer to `2405.07324v2`.

---

## How to read this register

Each divergence has an **effect on `p*`** rating:

| Rating | Meaning |
|---|---|
| **High** | Can change the selected point or the satisfaction count under identical inputs |
| **Medium** | Changes the result only near ties, boundaries, or particular data |
| **Low** | Cannot change the method's answer in normal use |
| **N/A** | Not comparable: the paper has no corresponding mechanism |

A divergence is **behavioural** when it changes the mapping from
`(predictions, thresholds, weights, range)` to `p*`. It is **structural** when it
changes which inputs or scenarios exist at all.

---

## Summary

| ID | Area | Paper | This repository | Effect |
|---|---|---|---|---|
| D1 | Utility space | z-scored KPI `U_i`, z-scored `q'_i` | raw KPI and raw threshold | High |
| D2 | Range combination | union hull of xApp ranges | per-axis intersection, drop non-overlapping axes | High |
| D3 | Range provenance | xApp-declared *optimal configuration range* | observed training-data min/max | High |
| D4 | Solver | MILP (Eq. 3) with big-M binaries | discrete grid scan only (Alg. 1) | Medium |
| D5 | Candidate set | `N` unspecified discrete values | `linspace(lo, hi, resolution)`, default 128/300 | Medium |
| D6 | Decision variable | one scalar `p_l` | 1-D, joint 2-D, or n-D grid | N/A |
| D7 | Multi-KPI xApps | several KPIs combined into one `U_i` | one target KPI per xApp | High |
| D8 | Predictor | ANN 4×128, tanh, dropout 0.2, 10 epochs | sklearn MLP (64, 32), ReLU, or poly degree 3 | High |
| D9 | Weights | CS xApp assigns from policy and state | CLI/config, normalised, default equal | High |
| D10 | Minimum xApps | at least 2 xApps (Eq. 3j) | one xApp accepted | Low |
| D11 | Dynamics | iterative bargaining, recent + previous KPI | one-shot query against a frozen surrogate | Medium |
| D12 | Conflict scope | CDC detects direct, indirect, implicit | direct point mismatch only | N/A |
| D13 | Priority variant | QACM (equal) vs QACMP (weighted) named separately | one method, `--weights` | Low |
| D14 | Data substrate | 10 000-point Gaussian conflict tables | cmsORAN + synthetic CSVs; `data/QACM` unused by default | High |

---

## A. Behavioural divergences

### D1 — Utility space: z-score vs raw KPI

**Paper.** §VI-A converts every KPI to a utility `U_i(p)` by z-score
normalisation and z-scores the threshold `q'_i` on the same scale. The
optimisation in §VI-D is stated over `U_i` and `q'_i`, and the paper notes that
z-scored utilities usually fall in `[-3, +3]`.

**Repository.** `CMC.mitigate` never normalises. It compares the raw predicted
KPI to the raw `qos_threshold` and computes `d_i` in native KPI units
(`surrogate_xapps/cmc.py:315-331`). `normalize_utility(..., mode="zscore")`
exists in `surrogate_xapps/utility.py`, but only the Wadud baselines call it;
the QACM path does not.

**Effect on `p*` — High.** For a single xApp, z-scoring is a positive affine
map (when `σ > 0`), so the satisfaction test `k >= q` is preserved. The
deviation term is **not** preserved across xApps: the paper divides each
`d_i` by `σ_i`, the repository does not. A one-unit raw deviation is `10σ` for
an xApp with `σ = 0.1` and `0.1σ` for one with `σ = 10`. Under the paper's
objective those two xApps carry equal weight per σ; here the low-variance xApp
dominates. With identical predictions and weights, the two objectives can select
different points. The choice of `ζ` is also calibrated to the KPI's unit rather
than to σ.

**Status.** Accepted for the testbed and disclosed in
[`../visualizations/decision-tree-qacm-vs-wadud.md`](../visualizations/decision-tree-qacm-vs-wadud.md).
Do not describe the current cost as "the paper's objective up to scale": it is
the paper's objective up to a **per-xApp** scale factor, which is not the same
thing.

### D2 — Range combination: union hull vs intersection

**Paper.** §VI-C estimates the overall range as the **union hull**:

```text
p_min,opt = min(p_min,x'1, p_min,x'2)
p_max,opt = max(p_max,x'1, p_max,x'2)
```

Disjoint individual ranges therefore still produce a valid search interval that
spans the gap between them.

**Repository.** Callers intersect per axis: `lo = max(los)`, `hi = min(his)`.
A negative-width axis is dropped and held at each xApp's preferred value. If no
axis overlaps, the caller raises (`surrogate_xapps/runner.py:101-113`;
`cli/cli.py:92-106`).

**Effect on `p*` — High.** The two rules return different feasible sets whenever
the ranges differ, not only when they are disjoint. Example: xApp 1 accepts
`[0, 100]`, xApp 2 accepts `[60, 80]`. The paper searches `[0, 100]`; the
repository searches `[60, 80]`. The paper can select a point that xApp 2's own
range excludes, because the objective, not the range, decides.

**Status.** Open fidelity gap. Mirroring the paper requires replacing the
intersection with the union hull in the callers.

### D3 — Range provenance: declared optimum vs training support

**Paper.** The range in §VI-C is the xApp's **individual optimal configuration
range** `{p_min, p_max}`, supplied by the xApp in response to a CMC request. It
is a statement about where the xApp is willing to operate, not about where data
happens to exist.

**Repository.** `BaseXApp.train` records `ranges_` as the observed min/max of
each feature column (`surrogate_xapps/xapps.py:153-156`) and emits it as
`parameter_range` in the action. `preferred_point` is the argmax/argmin of the
surrogate over that observed grid (`surrogate_xapps/xapps.py:123-136`,
`202-225`). There is no separate "submit your optimal range" step.

**Effect on `p*` — High.** The feasible set is the convex hull of the training
data, which may be wider or narrower than the xApp's true operating envelope.
For cmsORAN the ranges are `[-46.97, 20]` and `[-137.88, 60]`; the paper's
case-study ranges are declared independently of any dataset. A model trained on
a truncated sample silently narrows the bargain.

**Status.** Structural. The protocol field exists but carries different
semantics; do not read `parameter_range` as the paper's optimal range.

### D4 — Solver: MILP vs discrete scan

**Paper.** §VI-D defines a mixed-integer program (Eq. 3a–3j): continuous `p_l`,
binary `s_i` enforced by big-M constraints, non-negative `d_i`, binary `δ_i`,
and `Σ w_i = 1`. §VI-E introduces Algorithm 1 as a **heuristic for large
instances** when the MILP is not tractable.

**Repository.** Only the heuristic exists. `CMC.mitigate` evaluates a fixed
candidate grid and takes the argmin (`surrogate_xapps/cmc.py:289-339`).
`exact_mitigate` is a brute-force scan over the same grid, not a MILP and not an
optimality certificate (`surrogate_xapps/cmc.py:341-405`).

**Effect on `p*` — Medium.** The grid scan can miss the true continuous optimum,
and the answer depends on `resolution`. The paper's own complexity analysis
predicts this; the repository simply never exercises the exact formulation.

**Status.** Documented as an intentional choice (the paper sanctions the
heuristic). The word "optimal" in `optimal_point` means "best on the grid".

### D5 — Candidate discretisation

**Paper.** Algorithm 1 iterates `p_l ∈ [p_min,opt, p_max,opt]` and its
complexity is `O(N · |X'|)`, but `N` and the spacing are not specified.

**Repository.** `np.linspace(lo, hi, resolution)` including both endpoints, with
per-axis resolutions (`surrogate_xapps/cmc.py:269-281`). Defaults: `128` in the
class, `300` in `run_cmc_demo`, `300` on the CLI.

**Effect on `p*` — Medium.** Coarse grids quantise the answer and can flip a
satisfaction count at a threshold boundary. The default is a repo choice with no
paper counterpart.

**Status.** Unspecified in the paper; recorded here so results are not presented
as resolution-independent.

### D6 — Decision-variable arity

**Paper.** One conflicting parameter `p_l` per mitigation.

**Repository.** The CMC is dimension-aware: a 1-D pair, a joint `(p1, p2)` grid,
or n-D via `predict_many` (`surrogate_xapps/cmc.py:164-190`,
`437-468`). `optimize_over` restricts the sweep to a subset of axes.

**Effect on `p*` — N/A.** This is an extension, not a contradiction. The scalar
case remains available and is the default for the cmsORAN pair.

**Status.** Explicitly claimed as a testbed extension in
[`../usage/RUNNING_CMC.md`](../usage/RUNNING_CMC.md).

### D7 — Multi-KPI xApps

**Paper.** An xApp may have several KPIs (the running example's `x4` has `k41`
and `k42`). §VI-A combines them into a single utility by z-score normalisation
and a statistical aggregation step.

**Repository.** `DatasetSpec` has exactly one `target_col`; each `BaseXApp`
predicts one KPI. There is no multi-KPI aggregation in the CMC or the xApp
(`surrogate_xapps/config.py:22-48`).

**Effect on `p*` — High** for any xApp that the paper models with more than one
KPI. The repo either drops a KPI or pre-averages it in the dataset (the Wadud
projections use `mean(k41, k42)`), which changes both the surface and the
threshold comparison.

**Status.** Structural. Reproducing `x4` requires a multi-output design that
does not exist here.

### D8 — Predictor architecture and training

**Paper.** §VI-B: ANN with four hidden layers of 128 neurons, `tanh`
activation, dropout `0.2` after each hidden layer, linear output, Adam, MSE,
10 epochs, batch size 10.

**Repository.** `ANNSurrogate` is `sklearn.neural_network.MLPRegressor` with
`hidden_layer_sizes=(64, 32)`, default ReLU, no dropout, `max_iter=2000`
(`surrogate_xapps/surrogates.py:74-98`). `PolyRegSurrogate` is degree-3
polynomial regression. `build_model` selects between them by
`XAppConfig.model_kind`.

**Effect on `p*` — High.** Different function classes produce different
predicted surfaces, hence different deviations and possibly different
satisfaction counts. The method is predictor-agnostic in principle, but a
fidelity claim about a specific `p*` depends on the predictor.

**Status.** Accepted as a substitute. The paper's own Table III already shows
ANN vs PR disagreement, so the sensitivity is not hypothetical.

### D9 — Weights: CS xApp vs exogenous input

**Paper.** §IV-9 and §VI-C: a Conflict Supervision (CS) xApp assigns `w_i` from
the current network state and the MNO policy, with `Σ w_i = 1`. The paper
states the CS xApp is future work.

**Repository.** Weights come from `XAppConfig.priority_weight` or `--weights`,
are normalised in `_validate_xapps`, and default to equal
(`surrogate_xapps/cmc.py:408-419`). There is no policy source.

**Effect on `p*` — High** in every priority scenario. The paper's QACMP results
(`w = 0.7/0.3`, `0.1/0.2/0.7`, etc.) are reproduced only if the same weights are
passed manually.

**Status.** Unavoidable: the paper does not define the CS xApp. Priority results
are conditional on the chosen weights and should be reported as such.

### D10 — Minimum number of conflicting xApps

**Paper.** Eq. 3j requires at least two xApps.

**Repository.** `_validate_xapps` rejects an empty sequence but accepts a single
xApp (`surrogate_xapps/cmc.py:408-419`).

**Effect on `p*` — Low.** A one-xApp run is degenerate (it can only reproduce
that xApp's preference subject to the grid). It is outside the paper's domain,
not a wrong answer.

**Status.** Permissive. Consider rejecting `< 2` in a paper-fidelity mode.

### D11 — Dynamic bargaining and KPI history

**Paper.** §IV-9 says the CMC considers "both the most recent and the previous
KPI values", and §IV-A describes iterative back-and-forth bargaining. §VI-E
frames Algorithm 1 as the dynamic-environment variant.

**Repository.** One shot: predict on a frozen surrogate grid, select, return.
There is no iteration, no message exchange, and no previous-KPI term
(`surrogate_xapps/cmc.py:289-339`). The cost function has no history term either,
so this is a prose-level gap in the paper as much as in the code.

**Effect on `p*` — Medium.** A repeated or hysteretic controller can settle on a
different point than a memoryless argmin when two points are near-tied.

**Status.** Out of scope for the current testbed; do not claim dynamic behaviour.

### D12 — Conflict detection scope

**Paper.** The CDC detects direct, indirect, and implicit conflicts using the
CMS database components (PKR, DCKD, KDO, RCPG), and the CMC then mitigates the
reported conflict.

**Repository.** `detect_conflict` compares the two xApps' requested values on
shared target parameters and returns `True` on any mismatch
(`surrogate_xapps/runner.py:25-40`). There is no KPI-degradation signal, no
parameter-group model, and no implicit-conflict path.

**Effect on `p*` — N/A** for the mitigation itself, but it changes which
scenarios can reach the CMC. Indirect and implicit conflicts from §VII-C/§VII-D
cannot be constructed end-to-end here.

**Status.** Structural. The mitigation is direct-conflict-only in practice.

### D13 — QACM vs QACMP naming

**Paper.** Distinguishes QACM (equal weights) from QACMP (priority weights) as
two reported variants of the same method.

**Repository.** One method; priority is expressed by `--weights`. There is no
`qacmp` CLI value.

**Effect on `p*` — Low.** Semantics match; only the label differs. A result
table that says "QACMP" must state the weights used.

**Status.** Cosmetic.

### D14 — Data substrate

**Paper.** Five 10 000-point Gaussian conflict tables, one per xApp, with
`ICPs, KPI, normalisedKPI, normalised_threshold` columns, generated from the
closed forms in §III.

**Repository.** `run_cmc_demo` defaults to `data/cmsORAN/data1.csv` and
`data2.csv` (`CMSORAN_SPEC`). The QACM tables exist under `data/QACM/` and load
through `QACM_SPEC`, but they are not the default path and carry the mapping
problems documented in
[`ICP-MAPPING-AND-TESTBED-DATA.md`](ICP-MAPPING-AND-TESTBED-DATA.md). Synthetic
2-D data is used for the joint demo.

**Effect on `p*` — High.** The selected point is a property of the surface. A
cmsORAN result is not a QACM-paper result, even when the CMC code is identical.

**Status.** Disclosed. Any reproduction claim must name the dataset.

---

## B. Equivalent in effect (recorded for completeness)

These look different in code but implement the same rule.

| ID | Element | Paper | Repository | Why equivalent |
|---|---|---|---|---|
| E1 | Cost function | `min Σ w_i d_i ζ − (Σ s_i)²` | `costs += w·d·ζ`, then `costs -= n_satisfied**2` | Same expression, same sign |
| E2 | Deviation | `d_i = q'_i − U_i` if below threshold (max), else `0` | `max(0, threshold − kpi)` | Same hinge, different scale (see D1) |
| E3 | Satisfaction | `s_i ∈ {0,1}` via big-M | boolean `kpi >= threshold` | Exact comparison gives the same 0/1 |
| E4 | Direction flag | `δ_i = 0` max, `1` min | `objective ∈ {"max", "min"}` | Same semantics, different encoding |
| E5 | Weight normalisation | `Σ w_i = 1` | `_validate_xapps` divides by the sum | Same constraint |
| E6 | ζ | `10³` | default `1e3` | Same constant |
| E7 | Search shape | `O(N · xApps)` scan (Alg. 1) | grid scan over all xApps | Same algorithm class |
| E8 | No data sharing | CMC queries xApps, not their data | `IQueryableXApp` exposes only `predict_at`/metadata | Same interface boundary |

E2 and E3 are equivalent only because D1 is a monotone per-xApp transform;
the equivalence does **not** extend to the weighted deviation ranking.

---

## C. Repository extensions (not in the paper)

| ID | Extension | Where |
|---|---|---|
| X1 | Joint `(p1, p2)` and n-D bargaining | `cmc.py:437-468`, `RUNNING_CMC.md` |
| X2 | `optimize_over` restricts the sweep; other axes held at each xApp's preferred value | `cmc.py:234-252`, `481-498` |
| X3 | `MitigationResult` carries `per_xapp`, `n_satisfied_before`, `n_satisfied_after` | `cmc.py:71-127` |
| X4 | `MAX_GRID_POINTS = 1_000_000` allocation guard | `cmc.py:162`, `254-262` |
| X5 | Measured latency inside the Near-RT budget | `RUNNING_CMC.md` |
| X6 | `exact_mitigate` brute-force oracle for tests | `cmc.py:341-405` |
| X7 | Deprecated 1-D views (`optimal_value`, `preferred_value`) for backward compatibility | `cmc.py:119-122`, `xapps.py:138-141` |

---

## D. Unspecified in the paper, decided here

| ID | Question | Repository decision |
|---|---|---|
| U1 | How to break exact cost ties | Lexicographically smallest `(p1, p2)`, via grid order and `_select_best` (`cmc.py:470-479`) |
| U2 | Candidate spacing | Uniform `linspace`, endpoints included (`cmc.py:269-281`) |
| U3 | Value reported for a non-optimized axis | Weighted mean of the xApps' preferred coordinates; it is representative, not applied to any xApp (`cmc.py:481-498`) |
| U4 | Behaviour on non-overlapping axes | Drop the axis; raise if none remain (D2) |
| U5 | Empty/negative inputs | Explicit `ValueError`/`SystemExit` (see D2) |

U1 and U3 are repo inventions. If a thesis reports `p*` to more than a few
decimals, state the tie-break; a plateau can move the printed point without
changing the cost.

---

## E. What this means for thesis claims

1. **Do not call the current cost "the QACM objective".** Call it "the QACM
   objective with raw-KPI deviation". D1 changes the relative weighting between
   xApps.
2. **Do not call `p*` globally optimal.** It is grid-optimal (D4, D5).
3. **Do not present a cmsORAN or synthetic result as a paper reproduction.**
   D14 and D3 change the surface and the feasible set.
4. **Priority results are conditional on manually supplied weights** (D9).
5. **Joint 2-D results are extensions** (D6), not paper behaviour.
6. **The faithful parts are real and worth stating:** the cost form, the
   satisfaction/deviation semantics, `ζ`, weight normalisation, the discrete
   scan, and the no-data-sharing interface (E1–E8).

If a stricter fidelity mode is wanted later, the smallest set of changes is:

- z-score `U_i` and `q'_i` before scoring (D1);
- union-hull range in the callers (D2);
- a `min_xapps=2` guard (D10);
- per-xApp declared ranges instead of `ranges_` (D3).

None of these requires changing the `IQueryableXApp` boundary.

---

## Source of truth

| File | What it defines |
|---|---|
| [`../../surrogate_xapps/cmc.py`](../../surrogate_xapps/cmc.py) | Cost, grid, satisfaction, tie-break, `optimize_over` |
| [`../../surrogate_xapps/xapps.py`](../../surrogate_xapps/xapps.py) | `preferred_point`, `ranges_`, action payload |
| [`../../surrogate_xapps/surrogates.py`](../../surrogate_xapps/surrogates.py) | ANN and polynomial backends |
| [`../../surrogate_xapps/runner.py`](../../surrogate_xapps/runner.py) | Range intersection, conflict detection |
| [`../../cli/cli.py`](../../cli/cli.py) | CLI intersection, weights, resolutions |
| [`2405.07324v2.md`](<../../thesis-proposal/literature/Rule-Based & SLA Constraint Projection/2405.07324v2.md>) | §VI-A utility, §VI-B predictor, §VI-C range, §VI-D MILP, §VI-E Algorithm 1 |
| [`REPORT.md`](REPORT.md) | Whether published operating points reproduce |
| [`ICP-MAPPING-AND-TESTBED-DATA.md`](ICP-MAPPING-AND-TESTBED-DATA.md) | xApp/KPI mapping and data provenance |
