---
name: rois-paper-recipe
description: >-
  Drafts, reviews, and refines academic research papers in robotics, computer graphics, geometry processing,
  and optimization. Enforces a clear narrative structure (Motivation funnel, pure Goal, Challenge, Approach,
  focused Contributions), funnel Related Work with explicit closest-work comparisons, toy-to-formal Method
  exposition, complexity-ordered Results, candid Limitations, visual storytelling (hybrid raster+vector overview
  figures and 1/4–1/3 width inline insets), and sentence-level editing rules (hedging inferences, SVO order,
  literal verbs, concise sentences, term-first definitions, and one sentence per line in TeX).
---

# Roi's Paper Recipe

This skill guides the preparation, drafting, reviewing, and refining of scientific papers in robotics, computer graphics, geometry processing, vision, and optimization. It compiles widely shared structural conventions, pedagogical patterns, visual storytelling practices, and sentence-level editing heuristics into an actionable workflow and audit checklist.

---

## Core Philosophy & Voice

1. **Storytelling Over Jargon**: A paper is not an inventory of code or derivations. It is a clear, persuasive argument that sets up context, states an ambitious goal, explains why the problem is non-trivial, and presents the solution with precision.
2. **Pedagogical Cadence**:
   - Short, clear declarations followed by measured explanations.
   - Socratic questions to lead the reader naturally through the reasoning (*"How can we check whether two curved regions intersect?"*, *"Why set $k = 12\,\text{N/m}$? We fixed this stiffness before the study on three grounds."*, *"Where does the residual offset come from?"*).
   - Concrete toy examples and physical analogies (such as a bimetallic strip in a thermostat when introducing thermal actuators) before full mathematical formalization.
3. **The Rule of Three**:
   - Aim for **three focused contributions** in the introduction (typically foundational, algorithmic, and empirical).
   - Group design rationales, future directions, and limitations into tight trios when natural.
4. **Zero Fluff & No Roadmap Paragraphs**:
   - Omit paper outline paragraphs (*"In Section 2 we discuss... In Section 3 we present..."*).
   - Cut filler adjectives, vague buzzwords, and unsubstantiated hype.
5. **Intellectual Honesty**:
   - Never invent results, citations, hypotheses, design rationales, or commitments to release code or data. Use the examples for style only. Flag missing evidence for the author and preserve reported uncertainty.
   - Never hide limitations. State failure modes, computational costs, sample-size limits, and boundary assumptions transparently in a dedicated limitations section.

---

## Sentence-Level Style Guide & AI Anti-Patterns

When drafting or refining prose, apply these 10 stylistic rules:

### 1. Hedge Inferences, Never Data
* **Rule**: A reviewer needs only one counterexample to overturn an unhedged universal claim. Interpretations of data must read as interpretations (*"appears to be"*, *"seems to have"*, *"may be"*, *"should matter most"*, *"might therefore perform better"*, *"largely"*).
* **Exception (Measured Data)**: State experimental and statistical measurements flat (*"Mean clearance error fell from 4.6 to 2.1 cm"*). Report the precision and uncertainty of each estimate as given.
* *Maxim*: **Hedge the author's interpretation of the data, never the data.**

### 2. Write in Subject–Verb–Object (SVO) Order
* **Rule**: Inversions and cleft constructions (*"What X does is Y"*, *"An A, not B, is what..."*) burden working memory before the reader knows the sentence topic.
* Put the **subject first**, the verb next, and keep qualifiers inline rather than tacked on at the end.
* ❌ *Before*: Operator workload rose with guidance, but only slightly.  
  ✅ *After*: Operator workload rose slightly with guidance.
* ❌ *Before*: What still separates guided routing from direct manipulation is a systematic shift rather than variance.  
  ✅ *After*: The remaining error of guided routing is mostly a constant offset.

### 3. Keep Sentences Concise (20-Word / 2-Comma Audit Trigger)
* **Rule**: Long sentences packing multiple sub-clauses slow the reader down. Split dense compound sentences into shorter, rhythmic statements.
* **Audit Triggers**: Flag any sentence longer than **20 words** or containing **more than 2 commas**, and split it whenever clarity improves. Target the longest sentences first.
* ❌ *Before*: With guidance, the reduction in error along the normal was five times as large as the reduction along the tangent, a difference that may reflect the direction of the applied force, although practice and slower movements may also have contributed. (40 words)  
  ✅ *After*: With guidance, the error reduction along the normal was five times that along the tangent. The direction of the applied force may explain this difference. Practice and slower movements may also have contributed.

### 4. Be Literal (Remove AI Metaphorical Tics)
* **Rule**: LLM-generated drafts frequently overuse figurative, anthropomorphic, or economic verbs (*"carry"*, *"earn"*, *"pay"*, *"bear"*). Replace them with literal, exact descriptions, and cut decorative flourishes.
* ❌ *Before*: Equation (2) carries the argument. $\to$ ✅ *After*: The controller design follows from (2).
* ❌ *Before*: Fixed and Guided carry the main hypotheses. $\to$ ✅ *After*: The main hypotheses compare Fixed and Guided directly.
* ❌ *Before*: Two manipulators carry the assembly cell. $\to$ ✅ *After*: The assembly cell comprises two manipulators.
* ❌ *Before*: The stiffer spring earns its mass at both ends of the stroke. $\to$ ✅ *After*: *(cut or state the exact mechanical effect)*
* ❌ *Before*: Guidance did not raise the skill ceiling so much as remove the practice needed to reach it. $\to$ ✅ *After*: *(cut or state the measured learning-curve difference)*

### 5. Avoid Rhetorical Colons & Em-Dashes in Body Prose
* **Rule**: Avoid using colons or em-dashes as dramatic stage directions (*"The ratings show it: effort and frustration rose"*). They read as melodramatic in technical writing. Use plain sentence breaks or comma lists.
* ❌ *Before*: The ratings show it: effort and frustration rose. $\to$ ✅ *After*: Effort and frustration rose.

### 6. Plain Headings & Shallow Hierarchy
* **Rule**: Keep `\subsection` nesting minimal. Organize sub-topics inside Results or Discussion with run-in bold heads (`\noindent\textbf{...}`).
* Avoid poetic or literary headings (*"Beyond the hypotheses"*, *"A shared overshoot"*). Use plain functional labels (*"Further analysis"*, *"Design implications"*).
* Keep list tags homogeneous and aligned with their corresponding section headings (for example, *Clearance / Alignment / Reach / Workload* all naming measured quantities).

### 7. Lean, Non-Redundant Captions
* **Rule**: Keep figure and table captions short and informative.
* Do not repeat axis labels or legends already legible inside the figure.
* Omit inventories of obvious scene objects or per-condition sample-size lists ($N = \dots$) already documented in the main text.
* Keep table captions minimal, e.g., `\caption{Task outcome per condition, mean $\pm$ SD.}`.

### 8. Related Work: Dry Positioning, Not Debate
* **Rule**: Related Work establishes novelty and maps the literature. Keep it descriptive and neutral rather than argumentative.
* Make the **method or study the grammatical subject**, not the authors, and let one verb cover multiple citations (*"Previous work used virtual fixtures to constrain teleoperation paths [A, B]."*).
* State each cited paper's **aim**, not its raw benchmark numbers.
* Avoid subsections in Related Work. Organize as a broad-to-narrow sequence of cohesive thematic paragraphs ending on the closest work and the remaining gap.
* Cut editorial commentary (*"Here the empirical evidence is more encouraging than theory alone predicts"* $\to$ cut).

### 9. Source Code Formatting: One Sentence Per Line
* **Rule**: In all `.tex` source files, write **strictly one sentence per line**.
* Do not wrap paragraphs into single long lines or fixed-width column wraps. Semantic linebreaks produce clean git diffs and make sentence-length audits immediate.

### 10. Introducing Terminology: Term First, Then `that is` / `i.e.` / `namely`
* **Rule**: When introducing a technical term that may be unfamiliar to part of the readership, state the **new term first**, followed by a brief inline explanation using `that is,`, `i.e.,`, `namely,`, `also known as`, or `where ...`.
* Avoid writing the plain-English description first and tucking the technical term in parentheses afterward.
* ❌ *Before*: ...the operator lacks an internal sense of the robot's body configuration (proprioception).  
  ✅ *After*: ...the operator lacks physical proprioception, that is, an internal sense of the robot's body configuration.
* ❌ *Before*: ...enforcing paths that stay within the free space without colliding (collision-free corridors) simplifies planning.  
  ✅ *After*: ...enforcing collision-free corridors, i.e., regions of free space clear of obstacles, simplifies planning.
* ❌ *Before*: ...reprojecting depth images leaves empty holes where foreground objects uncover background regions (disocclusions).  
  ✅ *After*: ...reprojecting depth images leaves disocclusions, that is, empty holes where foreground objects uncover background regions.

---

## Section-by-Section Recipe

### 1. Title & Abstract
* **Title**: Concise, accurate, and balanced between the core technical idea and the application domain.
* **Abstract Structure (6–8 sentences mirroring the Introduction)**:
  1. *Broad Context*: 1 sentence defining the field or problem domain.
  2. *Current State / Motivation*: 1 sentence on why the area matters.
  3. *The Gap*: 1 sentence pinpointing what current methods lack.
  4. *The Goal*: 1 sentence: `"Our goal is to [high-level objective without naming the method]."`
  5. *The Approach*: 1–2 sentences: `"To this end, we introduce/propose [core mechanism]..."`
  6. *Results & Validation*: 1–2 sentences highlighting empirical gains, user-study findings, or scaling behavior.
  7. *Balanced Takeaway*: 1 concluding sentence noting trade-offs, scope, or broader impact.

---

### 2. Introduction: The 4 + 2 Formula

Follow this sequence cleanly before introducing heavy math:

```text
[ Broad Context ]
       │
       ▼
 [ Motivation ]  ──► Start broad, funnel down, identify the gap
       │
       ▼
   [ Goal ]      ──► "Our goal is to..." (pure objective, no method details)
       │
       ▼
  [ Challenge ]  ──► Why is it non-trivial? Preempt dismissal
       │
       ▼
  [ Approach ]   ──► "To this end, we develop..." (direct remedy)
       │
       ▼
[ Contributions] ──► Focused list (typically three numbered items)
       │
       ▼
 [ Tease Results]──► Brief empirical preview and closing scope
```

#### Step 2.1: Motivation (The Funnel)
- Start broad so any researcher in the wider field immediately sees why the problem matters.
- Narrow step-by-step from the general domain to the specific sub-problem.
- Identify the gap clearly (*"However, [describe gap]..."* / *"While conceptually promising, current systems remain difficult to deploy in practice."*).
- **Avoid**: Assuming readers already care about the niche, or jumping into the proposed method before establishing the problem.

#### Step 2.2: Goal (Pure Objective)
- Open explicitly: `"Our goal is to..."` or `"The goal of this paper is..."`
- Frame an ambitious, clear objective independent of the implementation tool.
- **Critical rule (never mix Goal with Approach)**:
  - ❌ *Incorrect*: *"Our goal is to use a neural network / finite-element solver to optimize..."* (That names the tool, not the goal.)
  - ✅ *Correct*: *"Our goal is to enable automated inverse design of compliant thermal actuators while minimizing manual tuning."*
  - ✅ *Correct*: *"Our goal is to generate feature-aligned quad meshes with low angular distortion across arbitrary surfaces."*
  - ✅ *Correct*: *"Our goal is to give a remote operator reliable spatial guidance along narrow cable-routing paths without restricting manual control."*

#### Step 2.3: Challenge (Preempt Dismissal)
- Answer the skeptical reader's question: *Why is this problem hard, and why do off-the-shelf methods fall short?*
- Common phrasing: *"The challenge lies in..."* / *"The challenge stems from..."*
- Detail 2–3 concrete technical hurdles (non-uniqueness, scaling, coupled physics, physical latency, topological constraints).

#### Step 2.4: Approach (Direct Remedy)
- Present the proposed approach as the direct answer to the stated challenge:
  - *"To this end, we develop/propose/introduce..."*
  - *"To address this bottleneck, we..."*
  - *"We tackle this challenge by..."*
- Explain the conceptual insight cleanly without overwhelming the reader with symbols or equations.

#### Step 2.5: Contributions (Rule of Three)
- Introduce with `"Our main contributions are:"` or `"To summarize, our contributions include:"`.
- Aim for **three distinct items**:
  1. **Foundational Contribution**: The core formulation, physical model, or system architecture.
  2. **Algorithmic / Methodological Contribution**: The optimization method, differentiable pipeline, or experimental protocol.
  3. **Empirical / Application Contribution**: Quantitative validation, user study, or hardware demonstrations.

#### Step 2.6: Tease Results & Closing
- Close with 1–2 sentences previewing the main findings and broader impact.

#### What to Omit from the Introduction
- **No roadmap paragraph**: Never write *"In Section 2 we discuss previous work. In Section 3 we describe our method..."*.
- **No heavy derivations**: Save formal notation and proofs for the Method section.
- **No extended literature survey**: Include only 1–2 essential background citations in the motivation; place full comparisons in Related Work.

---

### 3. Related Work

- **Goals**: Establish novelty, provide a clear map of prior work, and position the contribution within the appropriate research community.
- **The Thematic Funnel**:
  - Start broad: *"Early work on [X] investigated [A, B]..."*
  - Trace the evolution: *"More recently, research has shifted toward [Y]..."*
  - Narrow to the gap: *"In this paper we focus on [Z]..."*
- **Name the Closest Prior Work Explicitly**:
  - Do not leave readers guessing how your method compares to the closest existing papers:
    - *"Two recent works [A, B] are particularly close to ours."*
  - State fairly and concisely what each achieves and where the gap remains:
    - *"Briefly, [A] handles [simpler case]... In contrast, [B] addresses [broader case] at higher computational cost. Building on these ideas, our formulation handles [general case] while remaining compact and fast to solve."*

---

### 4. Method

1. **Start with an Overview (`\subsection{Overview}`)**:
   - Ground the reader immediately (*"Our system comprises..."*, *"Given an input mesh and feature curves..."*).
   - Point to a clean overview or pipeline figure.
2. **Introduce Notation Gradually**:
   - Define simple variables first before assembling composite objectives (*"Let $x$ and $u$ denote the state and control vectors..."*).
3. **Illustrate with a Toy Example**:
   - Walk through a minimal 1D or 2D case with a small schematic before presenting the full formulation.
4. **Socratic Questions & Numbered Rationales**:
   - Anticipate design questions and state explicit grounds (*"Why set $k = 12\,\text{N/m}$? We fixed it before the study on three grounds. First,... Second,... Third,..."*).

---

### 5. Results & Experiments

1. **Order by Increasing Complexity**:
   - Step 1: Implementation details and experimental setup (hardware, solvers, key parameters, code availability).
   - Step 2: Sanity checks and baseline verifications.
   - Step 3: Ablation studies and parameter sensitivity.
   - Step 4: Quantitative comparisons against prior methods.
   - Step 5: Complex real-world or physical demonstrations.
2. **Visual & Quantitative Evidence**:
   - Include **at least one quantitative table** (summary statistics, ANOVA, or timings).
   - Include **at least one plot** (error distributions, convergence curves, or scaling plots).
   - Include **clear visual figures** (renders, hardware photos, side-by-side comparisons).
3. **Structured Study Reporting**:
   - For studies with prespecified hypotheses, state them (H1, H2, ...) in the experimental setup and evaluate each under a matching run-in bold head. Label exploratory analyses separately.

---

### 6. Discussion & Conclusion

1. **Discussion**:
   - Interpret the mechanisms behind the observed trends (*"The gain appears almost entirely along the constrained axis, as the geometry predicts."*).
   - Inspect anomalies or residual errors openly (*"Where does the systematic offset come from?"*).
   - Extract concrete design implications for practitioners.
2. **Conclusion**:
   - **Avoid past-tense rehashing**: Skip long summaries of the form *"In this paper we presented a method for..."*. Keep any wrap-up to 1–2 crisp sentences.
   - **Future Work**: Outline specific, grounded extensions.
   - **Limitations & Failure Modes (Mandatory)**:
     - Analyze failure cases, sample-size limits, runtime bottlenecks, or unmodeled physical effects candidly.

---

## Visual Storytelling: Overview Figures & Inline Insets

Strong figures convey the core intuition at a glance: a reader should grasp the paper's problem and mechanism from the overview figure alone, and resolve tricky technical paragraphs immediately with small inline insets.

### 1. The Overview / Teaser Figure (`overview.pdf` / `teaser.pdf`)
* **Single-Glance Comprehension**: Capture the problem setting, mechanism, and outcome in one unified visual frame.
* **Minimal Text Rule**: Avoid text-heavy flowchart boxes and full sentences. Use single mathematical symbols ($\Omega, \mathcal{S}, \mathcal{T}, \delta$) or 1–3 word labels (*"Initial layout"*, *"Optimized layout"*, *"Operator view"*). Let geometry, motion trails, and visual contrast do the explaining.
* **Three Effective Overview Archetypes**:
  1. *Annotated 3D Scene / Cutout*: A clean, white-background render or hardware cutout overlaid with translucent swept surfaces, ghosted range-of-motion poses, and crisp vector callout arrows.
  2. *Visual Object Evolution Pipeline*: Depict each stage of the algorithm as the actual 2D/3D object evolving across steps (e.g., 2D layout $\Omega \to$ volumetric mesh $M \to$ deformed state $M' \to$ temperature field $T$), linked by curved arrows with 1–2 word action verbs (*"meshing"*, *"coupled solve"*).
  3. *Condition Contrast with Callout Views*: Show before/after or experimental conditions side-by-side (e.g., *"without guidance"* vs. *"with guidance"*), paired with zoomed callout insets highlighting the key mechanism.

### 2. Inline Inset Figures (1/4 to 1/3 Page/Column Width)
* **Purpose**: Place small figures (`0.25\linewidth` to `0.38\linewidth`, via `wrapfigure` or side-by-side `minipage`) right next to dense geometric, algorithmic, or perceptual paragraphs.
* **Complement, Do Not Replace**: Reference the inset naturally (`"(see inset)"`) so prose and visual reinforce each other.
* **Ultra-Minimal Labels**: Limit text to 1–3 symbols or a two-word contrast (`L2` vs. `ours`).

### 3. Hybrid Raster + Vector Workflow
* **When to Use TikZ**: Reserve TikZ for simple 2D plots, basic coordinate schematics, or compact diagrams. Avoid pure TikZ box-and-arrow diagrams for 3D physical or geometric overviews.
* **Hybrid Raster + Vector Pipeline (Render/Image + SVG $\to$ PDF)**:
  1. **Raster Layer**: Render or generate clean high-resolution 3D visuals, simulation snapshots, or hardware cutouts on a pure white background (`#FFFFFF`) with no baked-in text.
  2. **Vector Layer**: Embed the raster layer in a vector canvas (Illustrator, Inkscape, or raw `.svg`) and draw crisp Bezier arrows, dashed sightlines, translucent regions, zoom frames, and minimal labels on top.
  3. **Vector PDF Export**: Export `.svg` to `.pdf` (via Inkscape, Illustrator, or PyMuPDF) so embedded imagery stays sharp while lines, arrows, and typography remain true vector paths in `pdflatex`.

---

## Paper Review & Editing Checklist

When drafting, reviewing, or polishing a manuscript, audit against these items:

- [ ] **Motivation Funnel**: Starts broad, builds context, and narrows cleanly to the gap.
- [ ] **Pure Goal**: States the objective without naming specific algorithms or implementation tools.
- [ ] **Challenge**: Explains why the problem is non-trivial and why standard methods fall short.
- [ ] **Approach**: Opens cleanly (*"To this end, we..."*) and directly answers the stated challenge.
- [ ] **Focused Contributions**: Lists three (or a similarly tight, non-overlapping set of) concrete contributions.
- [ ] **Zero Roadmaps**: No *"In Section 2 we discuss..."* outline paragraph.
- [ ] **Closest Work**: Related Work explicitly names and compares against the closest prior papers.
- [ ] **Method Progression**: Starts with an overview and builds from a toy example to formal notation.
- [ ] **Justified Choices**: Empirical parameters and design choices are backed by clear rationales.
- [ ] **Results Structure**: Ordered by increasing complexity, supported by at least one table, one plot, and clear visual figures.
- [ ] **No Past-Tense Rehash**: Conclusion avoids repeating the introduction in past tense.
- [ ] **Candid Limitations**: Dedicated, honest analysis of failure modes, costs, and assumptions.
- [ ] **Hedging Audit**: Inferences are hedged (*"appears to"*, *"seems to"*, *"largely"*), while measured data are stated flat.
- [ ] **SVO Order**: Sentences follow Subject–Verb–Object order, free of clefts and awkward inversions.
- [ ] **Sentence Conciseness**: Sentences over 20 words or 2 commas have been audited and split where clarity improves.
- [ ] **Literal Verbs**: Figurative AI tics (*"carry"*, *"earn"*, *"pay"*, *"bear"*) are replaced with literal language.
- [ ] **No Prose Colons/Em-Dashes**: Dramatic rhetorical colons and em-dashes are removed from body prose.
- [ ] **Plain Headings**: Functional headings with shallow `\subsection` nesting and run-in bold heads.
- [ ] **Lean Captions**: Captions omit redundant labels, object inventories, and repeated $N$ lists.
- [ ] **Dry Related Work**: Methods are the subject, aims replace raw benchmark inventories, no subsections, and no editorial debate.
- [ ] **One Sentence Per Line**: Every sentence sits on its own line in `.tex` source files.
- [ ] **Term-First Definitions**: Technical terms come first, followed by `that is,` / `i.e.,` / `namely,`.
- [ ] **Visual Overview Figure**: Self-contained hybrid raster+vector overview figure with minimal text.
- [ ] **Inline Insets**: Tricky geometric, algorithmic, or perceptual paragraphs have 1/4–1/3 width inline insets.

---

### Reference Documentation
For detailed guides, synthetic examples, and templates, see:
- `references/recipe_rules.md`: Full structural breakdown and reader expectations.
- `references/ai_style_corrections.md`: Before/after sentence-level editing catalogue.
- `references/exemplars.md`: Synthetic worked examples across robotics, fabrication, and geometry processing.
- `references/figures_and_insets.md`: Overview figure archetypes, inline insets, and SVG-to-PDF workflow.
- `references/latex_templates.md`: LaTeX templates with commented examples and one sentence per line.
