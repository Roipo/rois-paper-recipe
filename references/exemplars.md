# Synthetic Worked Exemplars: Three Case Studies

These three synthetic case studies demonstrate how the paper structure and style guidelines apply across robotics/HRI, computational fabrication, and geometry processing.

---

## Exemplar 1: Force-Feedback Corridor Guidance for Remote Cable Assembly
**Domain**: Robotics / Teleoperation / Human-Robot Interaction

### 1. Abstract
> Teleoperation enables human operators to perform delicate assembly tasks in hazardous or inaccessible workspaces. In a typical cell, the operator commands a robotic arm through a handheld controller while observing the workspace on a monitor. Such systems handle unstructured tasks well, yet routing flexible cables through narrow brackets remains slow and error-prone. Most interfaces rely on visual feedback alone, leaving operators to judge tight clearances from monocular views.
>
> Our goal is to give a remote operator reliable spatial guidance along narrow cable paths without restricting manual authority. To this end, we compute a smooth free-space corridor around the planned route and apply gentle restoring forces whenever the gripper approaches a bracket wall. We evaluate the system in a within-subject user study comparing unassisted visual control, fixed-stiffness guidance, and adaptive-stiffness guidance against direct hands-on assembly. Adaptive guidance reduces wall-contact error by half while keeping completion time comparable to visual control. Although physical effort rises slightly under high stiffness, the interface offers a practical way to prevent collisions in cluttered cells.

### 2. Introduction Breakdown
* **Motivation (Funnel)**:
  > *"Teleoperation allows human operators to guide robotic manipulators through complex assembly tasks where full autonomy remains brittle. Cable routing is a common example because flexible harnesses deform unpredictably under contact. While visual interfaces give broad situational awareness, judging millimeter-scale clearances around dense brackets from camera feeds remains difficult."*
* **The Gap**:
  > *"Existing virtual fixtures typically lock the gripper onto a rigid reference curve, which prevents the operator from adapting when the cable snags or shifts."*
* **Goal (Pure Target)**:
  > *"Our goal is to give a remote operator reliable spatial guidance along narrow cable paths while preserving full freedom inside the safe workspace."*
* **Challenge (Preempt Dismissal)**:
  > *"The challenge lies in balancing safety against agency. Stiff walls stop collisions but feel intrusive and mask genuine cable tension. Soft walls preserve feel, yet they deform too easily near sharp bracket edges where clearances are smallest."*
* **Approach (Direct Remedy)**:
  > *"To this end, we construct a local signed-distance corridor around the nominal path and scale the restoring stiffness inversely with the local clearance. Near open space the controller exerts zero force, while near tight brackets it provides crisp directional cues."*
* **Contributions (Rule of Three)**:
  > *Our main contributions are:*
  > 1. *A clearance-adaptive haptic corridor formulation that transitions smoothly between free motion and directional wall feedback.*
  > 2. *A real-time signed-distance update pipeline running at 1 kHz for dynamic cable-routing workspaces.*
  > 3. *A within-subject user study separating normal clearance error from tangential alignment error across unassisted, fixed, and adaptive modes.*

### 3. Socratic Design Choice in Method
* **Numbered Grounds**:
  > *"Why cap the stiffness at $k_{\max} = 12\,\text{N/m}$? We fixed this limit before the study on three grounds. First, it keeps peak feedback forces below 4 N, preventing wrist fatigue over multi-minute trials. Second, it stays well within the stability margin of our 1 kHz impedance loop. Third, pilot tests indicated that operators could still override the boundary comfortably when re-grasping a snagged cable."*

### 4. Candid Limitations in Discussion
* **Intellectual Honesty**:
  > *"Twelve participants is a modest sample, and three sessions missed one randomized block due to cable wear. While the linear mixed model detects the clearance reduction across 640 routing segments, participant-level tests reach significance on error spread rather than on completion time. Because the participants who improved most also had the highest baseline error, part of their gain may reflect regression to the mean."*

---

## Exemplar 2: Differentiable Design of Compliant Thermal Actuators
**Domain**: Computer Graphics / Computational Fabrication / Soft Robotics

### 1. Abstract
> Compliant thermal actuators convert localized heating into controlled mechanical motion without gears or sliding joints. These monolithic devices are compact, silent, and straightforward to fabricate from layered polymers. Currently, designing their geometry for a target deformation requires slow trial-and-error prototyping and manual tuning. Our goal is to enable automated inverse design of compliant thermal actuators that achieve prescribed target motions.
>
> To this end, we introduce a coupled thermo-elastic differentiable simulator that computes both heat diffusion and large-deformation equilibrium accurately. Differentiability allows direct gradient-based optimization of material layout and thickness profiles for user-specified trajectories. We validate our simulator against physical prototypes and demonstrate optimized actuators for gripping, latching, and optical steering.

### 2. Introduction Breakdown
* **Broad Setting & Toy Analogy (The Funnel)**:
  > *"Actuators convert stored energy into controlled motion. The classic bimetallic strip in a household thermostat bonds two metals with different thermal expansion rates, causing the strip to bend as temperature rises. This simple mechanism illustrates the core design trade-offs of thermal actuation: response speed, stroke amplitude, and structural stiffness all compete for the same geometry. In this paper we study automated geometric design for general three-dimensional compliant thermal actuators."*
* **The Gap**:
  > *"Despite promising demonstrations, existing compliant thermal actuators are mostly restricted to simple one-dimensional bending strips designed by hand."*
* **Goal (Pure Target)**:
  > *"Our goal is to enable automated inverse design of free-form thermal actuators that follow arbitrary multi-axis target motions."*
* **Challenge (Preempt Dismissal)**:
  > *"The challenge is that thermal and mechanical fields are tightly coupled across large deformations. First, heat dissipation depends on the deformed surface area, so simplified linear beam models fail at large deflections. Second, the inverse map from target trajectory to material layout is non-unique and sensitive to fabrication thickness limits. Exhaustive sampling approaches require thousands of forward simulations and scale poorly to fine 3D designs."*
* **Approach (Direct Remedy)**:
  > *"To this end, we develop a differentiable finite-element solver that couples steady-state heat transfer with nonlinear elasticity and computes shape gradients via the adjoint method. This allows optimizing both heater routing and cross-sectional geometry directly against target pose objectives."*
* **Contributions (Rule of Three)**:
  > *Our main contributions include:*
  > 1. *A validated, differentiable coupled thermo-elastic simulator for large-deformation compliant structures.*
  > 2. *A gradient-based inverse design pipeline optimizing material layout under fabrication thickness constraints.*
  > 3. *Physical validation on fabricated polymer actuators performing multi-stage gripping and steering tasks.*

### 3. Conclusion & Candid Limitations
* **Zero Past-Tense Rehash**:
  > *"Our primary limitation is optimization runtime, which takes several seconds per forward step and roughly an hour for full 3D inverse design. Reduced-order shell models could accelerate early iterations substantially. A second limitation is that our model assumes steady-state thermal equilibrium and neglects convective airflow changes during rapid motion. Third, electrical lead placement is currently chosen manually rather than co-optimized with the heater trace."*

---

## Exemplar 3: Low-Distortion Seamless Quad-Mesh Remeshing under Feature Constraints
**Domain**: Geometry Processing / Numerical Optimization

### 1. Abstract
> Generating clean quadrilateral meshes from triangle meshes is a foundational task in simulation and geometric modeling. High-quality quad meshes align with sharp surface features while keeping individual elements nearly square. Existing parametrization methods often trade off strict feature alignment against low angular distortion, or require large integer programs that struggle on dense models. Our goal is to compute seamless, feature-aligned surface parametrizations with low distortion at interactive speeds.
>
> To this end, we introduce a compact mixed-integer relaxation that decouples seam-transition constraints from local frame smoothing. The resulting formulation uses fewer auxiliary variables than prior approaches and handles sharp creases, open boundaries, and curved feature lines uniformly. Across a benchmark of 120 CAD and organic meshes, our solver reduces runtime by an order of magnitude while matching or improving element quality.

### 2. Introduction Breakdown
* **Motivation (Funnel)**:
  > *"Quadrilateral meshes are widely preferred over triangle meshes in finite-element analysis and subdivision surface modeling because their edges align naturally with principal curvature directions. A standard strategy computes a seamless global parametrization, i.e., a map whose transitions across cut seams are pure rotations and integer translations, and extracts the quad mesh as integer isolines."*
* **Goal (Pure Target)**:
  > *"Our goal is to compute seamless, feature-aligned parametrizations with low distortion quickly enough for iterative modeling."*
* **Challenge (Preempt Dismissal)**:
  > *"While seamless parametrization is mathematically well understood, enforcing exact alignment along curved feature networks remains difficult. First, integer transition variables couple globally across the cut graph, making direct mixed-integer optimization slow on dense meshes. Second, aggressive alignment constraints can fold triangles locally unless bijectivity is enforced explicitly."*
* **Approach (Direct Remedy)**:
  > *"To this end, we reformulate the feature-alignment condition in local per-edge frames and eliminate redundant seam variables prior to optimization. This yields a smaller, well-conditioned system that preserves local injectivity throughout every solver iteration."*
* **Contributions (Rule of Three)**:
  > *To summarize, our formulation provides:*
  > 1. *A compact edge-frame formulation that reduces the number of global transition constraints.*
  > 2. *An injectivity-preserving solver that enforces feature alignment without triangle inversions.*
  > 3. *Evaluation across 120 organic and mechanical meshes showing lower distortion and faster solve times than prior methods.*

### 3. Related Work: Explicit Closest-Work Comparison
* **Direct, Respectful Positioning**:
  > *"Two recent methods~\cite{PaperA,PaperB} are particularly close to ours. Both compute seamless global parametrizations via mixed-integer optimization. Briefly, \cite{PaperA} enforces alignment on straight sharp edges using a lightweight rounding heuristic, which is fast but cannot guarantee bijectivity on curved creases. In contrast, \cite{PaperB} enforces strict injectivity across general feature networks by introducing per-face auxiliary constraints, which increases solve time substantially on dense meshes. Building on these works, our formulation preserves the bijectivity guarantees of~\cite{PaperB} while eliminating most auxiliary variables to match the speed of~\cite{PaperA}."*

### 4. Socratic Method Exposition
* **Guiding Questions**:
  > *"How can we enforce edge alignment across a curved crease without introducing extra global variables? One option is to project each triangle independently onto its nearest frame direction, yet independent projections break continuity across shared edges. What if we express the alignment error purely in terms of the relative rotation between adjacent triangles? This local formulation turns out to decouple seam consistency from interior smoothing."*
