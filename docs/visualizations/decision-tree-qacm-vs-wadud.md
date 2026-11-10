# Decision Trees: How QACM and Wadud et al. Choose the Output

Two decision trees for the same situation: two xApps request different values for
shared Input Control Parameters (ICPs). Each tree answers one question:

> **Given two conflicting requests `P1` and `P2`, which output point `p*` does
> the Conflict Mitigation Controller return?**

The trees are conceptual. They mirror the decision logic in
`surrogate_xapps/cmc.py` (QACM) and `surrogate_xapps/baselines.py` (Wadud et al.),
not the control-flow details of the Python functions.

---

## Terms used in both trees

| Term | Meaning |
|---|---|
| `P1` | Preferred point requested by conflicting xApp 1, e.g. `(p1, p2)` |
| `P2` | Preferred point requested by conflicting xApp 2, e.g. `(p1, p2)` |
| `p1`, `p2` | The two ICPs being bargained over |
| `g` | A candidate point on the joint `(p1, p2)` grid |
| `p*` | Output: the compromise point returned by the CMC |
| `k_i(g)` | Predicted KPI of xApp `i` at candidate `g` |
| `U_i(g)` | Utility of xApp `i` at `g` (predicted KPI, or its z-score) |
| `q'_i` | QoS threshold of xApp `i`, on the same scale as `U_i` |
| `w_i` | Priority weight of xApp `i` |
| `zeta` | QACM deviation scale, default `1000` |

**Scope note.** The QACM paper negotiates one scalar parameter per conflict. This
testbed extends the sweep to the joint `(p1, p2)` grid; the Wadud baselines are
run over the same grid for a like-for-like comparison. When the xApps' ranges on
an axis do not overlap (for example, cmsORAN `p2` is `20` for CCO and `60` for
ES), that axis is dropped and only the overlapping axis is swept. If **no** axis
overlaps, there is no shared range left to sweep; see
[If the ranges do not overlap at all](#if-the-ranges-do-not-overlap-at-all).

**Fidelity note.** The QACM paper expresses `U_i` and `q'_i` in z-score space.
The repository CMC applies the same satisfaction and deviation rules directly to
the predicted KPI. The branches below are unchanged, but the scale change is
**per xApp**: z-scoring divides each `d_i` by that xApp's `σ_i`, so the relative
weight of the xApps in the cost — and therefore `p*` — can differ. See
[`QACM-DIVERGENCES.md`](../reproduction/QACM-DIVERGENCES.md) D1.

---

## 1. QACM — compliance-first decision tree

QACM asks *"which point maximises the number of xApps that meet their own QoS
threshold, and only then minimises weighted deviation?"*

```mermaid
flowchart TD
    Start(["Conflict detected:<br/>P1 != P2"]) --> Agree{"P1 and P2 agree<br/>on both ICPs?"}

    Agree -->|"Yes"| NoConflict(["No conflict:<br/>output P1"])
    Agree -->|"No"| Overlap{"How much of the joint<br/>range overlaps?"}

    Overlap -->|"Both axes overlap"| TwoD["Sweep the joint (p1, p2) grid<br/>over the shared ranges"]
    Overlap -->|"One axis overlaps"| OneD["Sweep the overlapping axis only;<br/>hold the other axis at each<br/>xApp's preferred value"]
    Overlap -->|"Neither axis overlaps"| NoRange["No shared range:<br/>the caller raises instead<br/>of bargaining"]

    OneD --> Score
    TwoD --> Score
    NoRange --> Halt(["No p* returned"])

    Score["For each candidate g:<br/>predict k_i(g) with each<br/>xApp's surrogate model"] --> Util["Express U_i(g) on the<br/>QoS scale (KPI or z-score)"]

    Util --> Sat{"Does U_i(g) meet q'_i?<br/>max: U >= q'<br/>min: U <= q'"}
    Sat -->|"Yes"| Met["s_i = 1<br/>deviation d_i = 0"]
    Sat -->|"No"| Miss["s_i = 0<br/>d_i = distance from q'_i"]

    Met --> Cost["cost(g) = sum_i w_i * d_i * zeta<br/>- (sum_i s_i)^2"]
    Miss --> Cost

    Cost --> More{"Every candidate<br/>scored?"}
    More -->|"No"| Score
    More -->|"Yes"| BestCount["Best count =<br/>max over g of sum_i s_i(g)"]

    BestCount --> AllSat{"Best count equals the<br/>number of conflicting xApps?"}
    AllSat -->|"Yes"| PickAll["Pick the all-satisfying candidate<br/>with the smallest weighted deviation"]
    AllSat -->|"No"| TwoPlus{"Best count >= 2?"}

    TwoPlus -->|"Yes"| PickCount["Pick the highest satisfied count;<br/>tie -> smallest weighted deviation"]
    TwoPlus -->|"No"| PickCost["Pick the minimum-cost candidate;<br/>a single satisfaction may not<br/>outweigh a large deviation"]

    PickAll --> Tie{"Several candidates have<br/>the same cost?"}
    PickCount --> Tie
    PickCost --> Tie

    Tie -->|"Yes"| Lex["Break the tie lexicographically:<br/>smallest (p1, p2)"]
    Tie -->|"No"| Out(["Output p* = (p1*, p2*)"])

    Lex --> Out

    classDef start fill:#dbeafe,stroke:#1e40af,stroke-width:2px,color:#111827
    classDef decision fill:#fef3c7,stroke:#92400e,stroke-width:2px,color:#111827
    classDef compute fill:#e0e7ff,stroke:#3730a3,stroke-width:1px,color:#111827
    classDef output fill:#dcfce7,stroke:#166534,stroke-width:2px,color:#111827
    classDef halt fill:#fee2e2,stroke:#991b1b,stroke-width:2px,color:#111827

    class Start,NoConflict start
    class Agree,Overlap,Sat,More,AllSat,TwoPlus,Tie decision
    class OneD,TwoD,Score,Util,Met,Miss,Cost,BestCount,PickAll,PickCount,PickCost,Lex compute
    class NoRange halt
    class Out output
    class Halt halt
```

### Why the count branch exists

The cost combines two terms: weighted QoS deviation and the squared number of
satisfied xApps. Adding one satisfied xApp changes `(sum s_i)^2` by `2k + 1`,
worth `1000 * (2k + 1)`, while the weighted deviation can swing by at most about
`3000`. From the second satisfied xApp onward, the count dominates; at zero or
one satisfied xApp, a large deviation can still outweigh a single satisfaction.
That is why the tree has a separate branch for `best count >= 2`.

### Reading the tree on the synthetic direct pair

For `app1` (peak `(-50, 20)`) and `app2` (peak `(-120, 60)`), the two requests
span a box in `(p1, p2)` space. The tree does not return `P1` or `P2`; it returns
a new point inside that box. At `--cmc-resolution 32` the documented output is
`p* = (-91.94, 46.45)`.

### If the ranges do not overlap at all

The two sources of truth disagree here, and the disagreement matters.

**QACM paper (`2405.07324v2`, §VI-C).** The paper never intersects the ranges.
It builds the overall range as the **union hull** of the individual ranges:

```text
p_min,opt = min(p_min,x'1, p_min,x'2)
p_max,opt = max(p_max,x'1, p_max,x'2)
```

So disjoint individual ranges do not block the method. If xApp 1 wants
`[10, 20]` and xApp 2 wants `[40, 50]`, the CMC bargains over `[10, 50]`. The gap
`(20, 40)` is inside the search space, so the output `p*` may land on a value
**neither xApp requested**. The paper's justification is that the surrogate
models are queried across the hull, and the QACM cost then picks the least-bad
compromise. There is no "no overlap" error path in the paper, because the hull is
always a valid interval.

**This repository.** The callers use the **intersection**, not the union:
`lo = max(los)`, `hi = min(his)`. A negative-width axis is dropped, and the
remaining axis is swept. That gives three outcomes:

| Overlapping axes | Behaviour |
|---|---|
| Both `p1` and `p2` | Joint 2-D grid over the shared box |
| Exactly one | 1-D sweep; the other axis stays at each xApp's preferred value |
| None | No feasible shared range — the caller raises |

Concretely, with no overlap at all:

| Entry point | Result |
|---|---|
| `run_cmc_demo` (`surrogate_xapps/runner.py`) | `ValueError("CCO and ES xApps share no overlapping ICP range")` |
| `cli/cli.py` | `SystemExit("xApp p1 ranges do not overlap")`, or for a non-overlapping `p2` in joint/`p2` mode, `SystemExit("xApp p2 ranges do not overlap; use --optimize-over p1")` |
| `surrogate_xapps/evaluate.py` | `SystemExit("scenario xApp p1 ranges do not overlap")` |
| `CMC` class itself | No overlap check — it only validates `lo <= hi`. Pass an explicit range and it sweeps it; pass the reversed intersection and it raises `ValueError("invalid range ...: lo > hi")` |

The `CMC` class never sees the individual xApp ranges, only
`preferred_point` and `predict_at`, so overlap policy necessarily lives in the
caller. This is the key structural difference: the paper's CMC owns the range
estimate and therefore can widen it to the hull, while this testbed's CMC is
handed an already-intersected range.

> **Fidelity gap.** To mirror the paper's no-overlap behaviour, the caller would
> have to use the union hull instead of the intersection. That change is not
> implemented; the current code fails fast instead. Any thesis claim about
> disjoint ranges should state which convention it uses.

---

## 2. Wadud et al. — welfare-first decision tree

Wadud et al. ask *"which point maximises aggregate utility?"* and offer three
selectors: arithmetic mean (AM), Nash Social Welfare (NSWF), and Eisenberg-Gale
(EG). QoS thresholds do not enter the objective.

```mermaid
flowchart TD
    WStart(["Conflict detected:<br/>P1 != P2"]) --> WMethod{"Which Wadud et al.<br/>selection rule?"}

    WMethod -->|"AM<br/>arithmetic mean"| WAM["p* = mean of P1 and P2,<br/>clipped to the allowed range"]
    WMethod -->|"NSWF<br/>Nash social welfare"| WUtilN["For each candidate g:<br/>compute utility u_i(g)<br/>with min-max scaling x10"]
    WMethod -->|"EG<br/>Eisenberg-Gale"| WUtilE["For each candidate g:<br/>compute utility u_i(g)<br/>with min-max scaling x10"]

    WUtilN --> WProd["Objective(g) =<br/>sum_i log(max(u_i(g), epsilon))<br/>(maximise the product)"]
    WUtilE --> WSum["Objective(g) =<br/>sum_i w_i * u_i(g)<br/>with sum_i w_i = 1"]

    WProd --> WArgN["Pick argmax Objective(g)<br/>over the candidate grid"]
    WSum --> WArgE["Pick argmax Objective(g)<br/>over the candidate grid"]

    WAM --> WOut(["Output p* = (p1*, p2*)"])
    WArgN --> WOut
    WArgE --> WOut

    classDef start fill:#dbeafe,stroke:#1e40af,stroke-width:2px,color:#111827
    classDef decision fill:#fef3c7,stroke:#92400e,stroke-width:2px,color:#111827
    classDef compute fill:#e0e7ff,stroke:#3730a3,stroke-width:1px,color:#111827
    classDef output fill:#dcfce7,stroke:#166534,stroke-width:2px,color:#111827

    class WStart start
    class WMethod decision
    class WAM,WUtilN,WUtilE,WProd,WSum,WArgN,WArgE compute
    class WOut output
```

**Paper vs testbed.** In `2311.13389v1`, `P1` and `P2` are the two scalar `p1`
requests and `p*` is a scalar compromise. In this repository the same three rules
are applied to the joint `(p1, p2)` grid when both axes overlap, so the output is
a point rather than a scalar. That 2-D run is a testbed extension for comparison
with QACM, not a claim about the paper.

---

## Decision rules at a glance

| Question | QACM (`2405.07324v2`) | Wadud et al. (`2311.13389v1`) |
|---|---|---|
| Is `P1 == P2`? | No conflict; output `P1` | No conflict; output `P1` |
| What is optimised? | Satisfied QoS count, then weighted deviation | Aggregate utility (mean, product, or weighted sum) |
| Is `q'_i` used? | Yes; defines `d_i` and `s_i` | No; thresholds are absent from the objective |
| Utility scale | Predicted KPI or z-score | Min-max `[0, 10]` |
| Output selection | `argmin` of `sum w_i d_i zeta - (sum s_i)^2` | AM: mean; NSWF: `argmax` product; EG: `argmax` weighted sum |
| Cost tie-break | Lexicographically smallest `(p1, p2)` | Lexicographic grid order |
| Conflict scope | Joint `(p1, p2)` in this testbed; scalar in the paper | Scalar `p1` in the paper; joint `(p1, p2)` in the testbed |
| Disjoint ranges | Paper: union hull, so bargaining continues across the gap. Testbed: intersection, drop non-overlapping axes, raise if none remain | Not specified; the mean/product/weighted sum needs a shared grid, so the testbed raises |

---

## Source of truth

| File | What it defines |
|---|---|
| [`surrogate_xapps/cmc.py`](../../surrogate_xapps/cmc.py) | QACM cost, candidate grid, satisfaction semantics, tie-break |
| [`surrogate_xapps/baselines.py`](../../surrogate_xapps/baselines.py) | AM, NSWF, and EG selectors |
| [`docs/usage/RUNNING_CMC.md`](../usage/RUNNING_CMC.md) | Joint 2-D bargaining and the `optimize_over` options |
| [`docs/usage/BASELINES.md`](../usage/BASELINES.md) | Baseline policy differences and utility modes |
| [`docs/reproduction/REPORT.md`](../reproduction/REPORT.md) | Objective-level comparison of the two papers |
