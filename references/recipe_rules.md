# Paper Structure & Reader Expectations

## 1. Writing for Three Critical Readers

A research paper is not a chronological lab log or software manual. It is a structured argument written to satisfy three distinct readers simultaneously:
1. **The Skeptical Reviewer**: Tests whether the problem is genuinely non-trivial, whether the claims are supported, and whether simpler baselines would suffice.
2. **The Domain Specialist**: Checks mathematical rigor, edge cases, experimental controls, and accurate positioning relative to closely related literature.
3. **The Generalist / Meta-Reviewer**: Looks for why the problem matters to the wider community, what core insight was gained, and whether the conclusions are trustworthy.

Every section of the paper addresses these readers deliberately.

---

## 2. The Four Parts of the Introduction

Establish the complete narrative arc in roughly 1.5 to 2 columns before introducing formal notation.

```text
+--------------------------------------------------------------+
| 1. MOTIVATION (The Funnel)                                   |
|    - Start broad: Why does this general domain matter?       |
|    - Narrow down: Standard paradigms in the sub-field.       |
|    - The Gap: "However, [unsolved limitation]..."            |
+--------------------------------------------------------------+
                               │
                               ▼
+--------------------------------------------------------------+
| 2. GOAL (Pure Objective)                                     |
|    - Explicit: "Our goal is to [high-level objective]..."    |
|    - Pure intent: Do not name the method or solver here.     |
+--------------------------------------------------------------+
                               │
                               ▼
+--------------------------------------------------------------+
| 3. CHALLENGE (Preempting Dismissal)                          |
|    - "The challenge lies in..." / Why is it non-trivial?     |
|    - Explain why standard tools fail (scaling, non-uniqueness|
|      coupled physics, latency, or geometric constraints).    |
+--------------------------------------------------------------+
                               │
                               ▼
+--------------------------------------------------------------+
| 4. APPROACH (Direct Solution)                                |
|    - "To this end, we propose / develop / introduce..."      |
|    - Clear conceptual insight without notation clutter.      |
+--------------------------------------------------------------+
                               │
                               ▼
+--------------------------------------------------------------+
| 5. CONTRIBUTIONS (Focused Trio)                              |
|    - Item 1: Foundational model / formulation / system.      |
|    - Item 2: Algorithmic / optimization / study pipeline.    |
|    - Item 3: Empirical validation / physical demonstrations. |
+--------------------------------------------------------------+
                               │
                               ▼
+--------------------------------------------------------------+
| 6. PREVIEW / CLOSING                                         |
|    - Brief summary of empirical evidence and broader scope.  |
+--------------------------------------------------------------+
```

### Common Introduction Pitfalls

1. **Drafting without an explicit arc**:
   - Writing chronologically or starting from implementation details obscures the main thesis. Drafting the Motivation $\to$ Goal $\to$ Challenge $\to$ Approach skeleton first forces conceptual clarity.

2. **Mixing the goal with the approach**:
   - *Pitfall*: *"Our goal is to use deep reinforcement learning to control a robotic hand."*
   - *Why it fails*: Deep RL is a tool, not an objective. The goal is reliable, adaptive manipulation under uncertainty. Conflating tool and target leaves nothing fresh to say in the Approach paragraph.

3. **Skipping the motivation**:
   - Authors sometimes assume every reader already appreciates the sub-problem. Building clear context from the wider field brings generalists and meta-reviewers on board immediately.

4. **Including a roadmap paragraph**:
   - *"In Section 2 we discuss previous work. In Section 3 we describe our method..."* consumes space while offering no insight beyond the section headings already visible to the reader.

---

## 3. Related Work: Thematic Funnel & Community Positioning

### Primary Goals
1. Establish clearly what is new in the paper.
2. Offer a concise, accurate map of the relevant literature.
3. Define clean boundaries around what the paper does and does not claim.

### Community-Facing Goals
1. **Choose relevant sources.** Cite the work that introduced the ideas you use and the closest alternatives. Check that each source supports the claim you attach to it.
2. **Engage prior work fairly**: Treat prior art respectfully. Frame your contribution as addressing a specific limitation or next step rather than dismissing earlier methods.

### Structure
1. **Cohesive thematic paragraphs (no subsections)**: Group related papers into logical paragraphs that progress from broad background down to immediate predecessors.
2. **Explicit closest-work comparison**:
   - Never leave readers guessing how your method differs from the closest published work. Name it directly:
     - *"Two recent works [A, B] are closest to ours."*
   - Spell out the concrete difference: what prior methods handle well, where their assumptions end, and how your formulation addresses that boundary.

---

## 4. Method: Clear Progression from Intuition to Formalism

### Structure
1. **Overview (`\subsection{Overview}`)**:
   - Describe the physical or mathematical setting in plain terms before introducing symbols.
   - State inputs, outputs, and high-level pipeline stages.
   - Reference the overview or pipeline figure.

2. **Pedagogical Build-Up**:
   - Start with a minimal toy case (such as a 1D bar, a single triangle pair, or a 2-link planar arm).
   - Pair the toy case with a small schematic or inline inset.
   - Introduce notation incrementally:
     - Define state and control variables ($x$ and $u$) first.
     - State the governing physical or geometric relation next.
     - Formulate the full optimization problem last.

3. **Explicit Rationales for Design Choices**:
   - Whenever a heuristic, threshold, or architectural parameter appears, justify it directly with numbered grounds:
     - *"Why set $k = 12\,\text{N/m}$? We fixed this stiffness before the study on three grounds. First,... Second,... Third,..."*

---

## 5. Results: Order of Increasing Complexity

Structure experimental evaluation as a progression from controlled verification to demanding real-world tests.

```text
[ Implementation & Experimental Setup ]
  Hardware, solvers, key parameters, code release plan
                    │
                    ▼
[ Sanity Checks & Baseline Verification ]
  Simple 1D/2D cases; verification against analytical solutions
                    │
                    ▼
[ Ablations & Parameter Sensitivity ]
  Isolating the effect of each term, weight, or design choice
                    │
                    ▼
[ Comparative Benchmarks ]
  Quantitative evaluation against prior baselines
                    │
                    ▼
[ Complex / Real-World Demonstrations ]
  Physical hardware, demanding geometries, or user studies
```

### Core Elements of Results
1. **At least one quantitative table** (mean $\pm$ SD, statistical tests, solve times, or parameter counts).
2. **At least one plot** (convergence curves, scaling behavior, or error distributions).
3. **Clear visual figures** (renderings, fabricated hardware photos, side-by-side comparisons).

---

## 6. Discussion & Conclusion

### Discussion
- Isolate the mechanisms explaining the observed results (e.g., why error decreased along one axis while remaining unchanged along another).
- Examine residual errors or unexpected patterns openly (*"Where does the systematic offset come from?"*).
- Distill practical design implications for researchers and engineers.

### Conclusion
- **No past-tense summary**: Avoid rewriting the introduction in past tense (*"In this paper we presented..."*). Keep any wrap-up to 1–2 direct sentences.
- **Future Directions**: Point to concrete, technically grounded next steps.
- **Candid Limitations (Mandatory)**:
  - Document runtime bottlenecks, hardware limits, sample-size constraints, and unmodeled effects directly.
  - Addressing limitations transparently demonstrates scientific rigor and builds reader trust.
