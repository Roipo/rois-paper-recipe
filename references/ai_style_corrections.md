# AI Style Corrections: Before & After Catalogue

These examples combine edits from real drafts with fictional illustrations. Preserve the scientific meaning of each sentence as you revise it.

---

## 1. Hedge Inferences, Never Data

### The Rule
No author knows every published paper, and a single counterexample can overturn an unhedged universal claim. Inferences are interpretations of evidence and should read as interpretations.

**Exception (Measured Data)**:
Never hedge direct experimental or statistical measurements. Retain reported precision, confidence intervals, and other measures of uncertainty.
* *Rule of thumb*: **Hedge the author's reading of the data, never the data.**

### Before & After Pairs
* ❌ **Before**: The tangential error is a property of the fixture.  
  ✅ **After**: The tangential error *appears to be* a property of the fixture.
* ❌ **Before**: Corridor guidance therefore removed a deficit of the visual display.  
  ✅ **After**: Corridor guidance therefore *seems to have* removed a deficit of the visual display.
* ❌ **Before**: Some of their improvement is regression to the mean.  
  ✅ **After**: Some of their improvement *may be* regression to the mean.
* ❌ **Before**: The stiffness schedule therefore pays where clearances are tight.  
  ✅ **After**: Variable stiffness *should matter most* where clearances are tight.
* ❌ **Before**: A faster actuator will improve these results.  
  ✅ **After**: A faster actuator *might improve* these results.
* ❌ **Before**: ...the gain was on the constrained axis and nowhere else.  
  ✅ **After**: ...the gain was *largely* on the constrained axis.
* ❌ **Before**: The rendering latency causes the overshoot, not the corridor width.  
  ✅ **After**: Rendering latency *seems more likely* than corridor width to explain the overshoot.
* ❌ **Before**: What changes across all these methods is where the contact normal points.  
  ✅ **After**: The methods *appear to differ mainly* in the direction of the contact normal.
* ⚠️ **Keep Flat (Measurement)**:  
  *Mean clearance error fell from 4.6 to 2.1 cm.* (Do NOT hedge with "seems to fall" or "approximately fell".)

---

## 2. Subject–Verb–Object (SVO) Order

### The Rule
Inversions and cleft constructions (*"What X does is Y"*, *"An A, not B, is what..."*) force the reader to hold the predicate in working memory before knowing the subject.
* Put the **subject first**, the verb next, and place modifiers inline rather than tacked onto the end.
* Replacing one inversion with another does not fix the sentence.

### Before & After Pairs
* ❌ **Before**: Operator workload rose under guided routing, but only slightly.  
  ✅ **After**: Operator workload rose *slightly* under guided routing.
* ❌ **Before**: What still separates guided routing from direct manipulation is a constant shift rather than scatter.  
  🚫 *Still inverted*: A constant shift, not scatter, is what separates guided routing from direct manipulation.  
  ✅ **After**: The remaining error of guided routing is mostly a constant shift.
* ❌ **Before**: What the controller removes is the error caused by actuator compliance.  
  ✅ **After**: The controller removes the error caused by actuator compliance.

---

## 3. Keep Sentences Concise & Cadenced

### The Rule
Dense sentences combining multiple clauses and qualifications are tiring to parse. Split them into concise, direct statements.
* **Audit Triggers**: Flag sentences with **>20 words** or **>2 commas**, and split them where clarity improves.
* Address the longest sentences first.

### Before & After Pairs
* ❌ **Before**: With guidance, the reduction in error along the normal was five times as large as the reduction along the tangent, a difference that may reflect the direction of the applied force, although practice and slower movements may also have contributed. (40 words)  
  ✅ **After**: With guidance, the error reduction along the normal was five times that along the tangent. The direction of the applied force may explain this difference. Practice and slower movements may also have contributed.
* ❌ **Before**: The residual error consists mostly of a systematic bias that may come from the calibration model, although operator tremor may also contribute.  
  ✅ **After**: Most of the residual error is systematic. The calibration model may explain the bias. Operator tremor may also contribute.

---

## 4. Be Literal (Remove AI Metaphorical Tics)

### The Rule
LLMs often default to figurative or economic verbs (*"carry"*, *"earn"*, *"pay"*, *"bear"*). Replace them with literal descriptions and trim empty rhetorical flourishes.

### Before & After Pairs
* ❌ **Before**: Equation (2) carries the argument.  
  ✅ **After**: The formulation follows from (2).
* ❌ **Before**: Fixed and Guided carry the hypotheses.  
  ✅ **After**: The hypotheses compare Fixed and Guided directly.
* ❌ **Before**: Effort, physical demand, and frustration carry the rise.  
  ✅ **After**: The rise occurs almost entirely in effort, physical demand, and frustration.
* ❌ **Before**: ...the rise carried by effort and frustration rather than by mental demand.  
  ✅ **After**: ...effort and frustration rise while mental demand does not.
* ❌ **Before**: Two manipulators carry the cell.  
  ✅ **After**: The cell comprises two manipulators.
* ❌ **Before**: The compliant hinge earns its mass at both ends of the stroke.  
  ✅ **After**: *(cut, or state the measured stiffness and mass trade-off)*
* ❌ **Before**: Guidance did not raise the ceiling so much as remove the practice needed to reach it.  
  ✅ **After**: *(cut, or report the learning-curve numbers directly)*

---

## 5. Avoid Rhetorical Colons & Em-Dashes in Body Prose

### The Rule
Avoid using colons or em-dashes as dramatic rhetorical devices (*"The reason is simple: ..."*, *"The ratings show it: ..."*). Convert them into clean sentence breaks or plain lists.

### Before & After Pairs
* ❌ **Before**: The ratings show it: effort and frustration rose.  
  ✅ **After**: Effort and frustration rose.
* ❌ **Before**: The failure mode is immediate—when the mesh folds, the solver diverges.  
  ✅ **After**: When the mesh folds, the solver immediately diverges.

---

## 6. Plain Headings & Shallow Hierarchy

### The Rule
Keep `\subsection` structure shallow and organize detailed topics with run-in bold heads (`\noindent\textbf{...}`).
* Use plain functional headings rather than poetic titles (*"Beyond the hypotheses"*, *"A shared overshoot"*).
* Keep category labels parallel in kind and aligned with the corresponding Results headings.

### Before & After Pairs
* ❌ **Before**: Beyond the hypotheses  
  ✅ **After**: Further analysis
* ❌ **Before**: A shared overshoot  
  ✅ **After**: *(a plain run-in head naming the measured metric, or cut)*
* ❌ **Before**: When corridor guidance is worth building  
  ✅ **After**: Design implications
* ❌ **Before (Mixed tags)**: *Clearance* (measure), *Specificity* (logical role), *Reach* (measure), *Cost* (valence).  
  ✅ **After**: *Clearance*, *Alignment*, *Reach*, *Workload* (all four consistently name measured quantities matching Results headings).
* ❌ **Before**: Six separate Results subsections.  
  ✅ **After**: Two clean subsections (*"Main hypotheses"*, *"Further analysis"*), with individual metrics under run-in bold heads.

---

## 7. Lean, Non-Redundant Captions

### The Rule
Keep captions concise and non-redundant.
* Do not repeat legends or axis labels already visible in the figure.
* Omit inventories of obvious objects or sample-size breakdowns ($N = \dots$) already stated in the text.
* Keep table captions minimal.

### Before & After Pairs
* ❌ **Before Table Caption**: Table 1: Task outcome per condition, mean ± SD (N = 12, 11, 12, 11; routing 12, 11, 10, 11). The p column gives the repeated-measures ANOVA across conditions...  
  ✅ **After**: Table 1: Task outcome per condition, mean $\pm$ SD.
* ❌ **Before Figure Caption**: Figure 3: Raw workload score per condition, mean ± SD, 0–100 (N = 12 per bar). Scores run from low load (0) to maximum load (100).  
  ✅ **After**: Figure 3: Raw workload score per condition, mean $\pm$ SD, 0–100.

---

## 8. Related Work: Dry Positioning, Not Debate

### The Rule
Related Work provides neutral, educational positioning that establishes novelty. It is not a venue for editorializing or debating prior authors.
* Make the **work or method the subject**, not the authors.
* Let one verb cover multiple citations (*"Previous work used virtual fixtures to constrain teleoperation paths~\cite{a,b}."*).
* State each paper's **aim**, not its detailed benchmark metrics.
* Avoid subsections in Related Work.
* Signpost necessary repeats from the Introduction (*"As noted above, we evaluate..."*).
* Cut subjective commentary or praise.

### Before & After Pairs
* ❌ **Before**: Smith and Jones~\cite{a} and Lee et al.~\cite{b} attach virtual springs to a teleoperated wrist...  
  ✅ **After**: Previous work attached virtual springs to a teleoperated wrist~\cite{a,b}.
* ❌ **Before**: Force feedback still lowers contact forces by 42% at 2~m~\cite{a}, scaling remains linear beyond that~\cite{b}, and human stiffness perception saturates near 25~N/m~\cite{c}.  
  ✅ **After**: Previous work studied contact-force reduction~\cite{a}, its scaling with distance~\cite{b}, and limits on stiffness perception~\cite{c}.
* ❌ **Before**: Violating this assumption has consequences that prior studies have documented at length.  
  ✅ **After**: Prior studies examined the effects of violating this assumption~\cite{...}.
* ❌ **Before**: Here the empirical evidence is more encouraging than the geometry alone suggests.  
  ✅ **After**: *(cut entirely)*
* ❌ **Before**: Teleoperated assembly has largely converged on a single interface design.  
  ✅ **After**: Most teleoperated assembly systems we reviewed use a fixed visual interface~\cite{...}.

---

## 9. Source Code Formatting

### The Rule
**One sentence per line in `.tex` source files.**
* Keeps git diffs focused on actual edits.
* Prevents minor wording tweaks from reflowing entire paragraphs.
* Makes sentence-length inspection effortless during revision.

---

## 10. Introducing Terminology: Term First, Then `that is` / `i.e.` / `namely`

### The Rule
When introducing a technical term that not every reader may know, write the **technical term first**, followed by a brief appositive explanation using `that is,`, `i.e.,`, `namely,`, `also known as`, or `where ...`. Avoid giving the plain-English description first with the technical term tucked in parentheses at the end.

### Before & After Pairs
* ❌ **Before**: Third, the operator lacks an internal sense of the robot's body configuration (proprioception).  
  ✅ **After**: Third, the operator lacks physical proprioception, that is, an internal sense of the robot's body configuration.
* ❌ **Before**: Constraining motion to regions free of obstacles (collision-free corridors) simplifies local control.  
  ✅ **After**: Constraining motion to collision-free corridors, i.e., regions free of obstacles, simplifies local control.
* ❌ **Before**: Reprojecting depth maps leaves empty holes where foreground objects uncover background regions (disocclusions).  
  ✅ **After**: Reprojecting depth maps leaves disocclusions, that is, empty holes where foreground objects uncover background regions.
* ❌ **Before**: Showing autonomous camera motion inside a headset conflicts with the operator's inner-ear balance (vestibular sense).  
  ✅ **After**: Showing autonomous camera motion inside a headset conflicts with the operator's vestibular sense, i.e., inner-ear balance.
* ❌ **Before**: Human spatial acuity peaks in central (foveal) vision.  
  ✅ **After**: Human spatial acuity peaks in the fovea, i.e., central vision.
