# Overview Figures & Inline Insets: Visual Storytelling Guide

Strong technical papers use figures to convey intuition immediately. A reader should understand the paper's setting, mechanism, and outcome from the overview figure alone, and resolve dense geometric or algorithmic paragraphs in seconds using small inline insets.

---

## 1. Core Visual Principles

1. **The Overview Figure Captures the Whole Paper**:
   - A reader should be able to inspect *only* the overview/teaser figure and grasp the problem setting, key mechanism, and outcome without reading the prose.
   - Keep text **minimal**: single mathematical symbols ($\Omega, \mathcal{S}, \mathcal{T}, \theta_0 \pm \delta$) or 1–3 word labels (*"Initial layout"*, *"Optimized layout"*, *"Operator view"*).
   - Avoid verbose text boxes, bulleted lists, or full sentences inside figures.

2. **Inline Insets Clarify Tricky Paragraphs**:
   - Insets are small figures (**1/4 to 1/3 page/column width**, `0.25\linewidth` to `0.38\linewidth`) placed directly alongside a subtle technical paragraph.
   - They **complement** rather than replace the prose (`"(see inset)"`), turning complex geometric or physical descriptions into an instant visual reference.
   - Like overview figures, insets should use **minimal text**, relying on clean geometry, color contrast, and at most 1–3 labels.

3. **Hybrid Raster + Vector Construction**:
   - **Rule on TikZ**: Reserve TikZ for simple 2D plots, basic coordinate schematics, or compact diagrams. Avoid pure TikZ box-and-arrow diagrams for 3D physical systems or geometric overviews.
   - Combine **raster imagery** (clean 3D renders, isolated hardware photos, ghosted motion poses, or studio illustrations on a white background) with **vector overlays** (crisp arrows, dashed sightlines, translucent regions, callout frames, and minimal labels) in an `.svg` canvas, then export to vector `.pdf`.

---

## 2. Three Proven Overview Figure Archetypes

### Archetype A: Annotated 3D Cutout with Swept or Ghosted Geometry
* **Best for**: Robotics mechanisms, motion planning, physical manipulation, and geometric sweeping problems.
* **Composition**:
  - A clean white-background 3D render or isolated hardware cutout of the mechanism in its nominal pose.
  - Translucent swept surfaces, safe corridors, or ghosted motion poses ($\theta_0 \pm \delta$) overlaid to show kinematic bounds or workspace geometry.
  - Crisp vector callout arrows linking key geometric elements to 4–7 mathematical symbols ($\mathbf{q}, \mathcal{S}, \mathcal{T}, \delta$) with almost zero prose.

### Archetype B: Visual Object Evolution Pipeline (No Flowchart Boxes)
* **Best for**: Simulation, inverse design, computational fabrication, and multi-stage geometry processing pipelines.
* **Composition**:
  - Instead of abstract rectangles containing text, show the **actual 2D/3D object** transforming left-to-right across algorithmic stages: e.g., 2D domain layout $\Omega$ $\to$ extruded 3D mesh $M$ $\to$ deformed state $M'$ $\to$ simulated scalar field $T$.
  - Connect stages with curved vector arrows bearing 1–2 word action verbs (*"meshing"*, *"coupled solve"*, *"shape update"*).

### Archetype C: Condition Contrast with Zoomed Callout Insets
* **Best for**: Teleoperation, HRI user studies, control policies, and before/after comparisons.
* **Composition**:
  - Side-by-side or stacked comparison of the workspace across two conditions (e.g., *"unassisted"* colliding in red vs. *"guided"* clearing the obstacle in green).
  - Rectangular zoomed callout frames highlighting what changes locally (such as the operator's view, contact zone, or actuator state).

---

## 3. Common Inline Inset Patterns (1/4 to 1/3 Width)

* **Geometric Asymmetry Inset** (`0.32\linewidth`): Two curves with directed projection arrows showing why projecting from target samples $\mathcal{U}$ onto surface $\mathcal{S}$ prevents collapse while the reverse fails. Uses 2–3 symbols and no prose.
* **Objective / Norm Comparison Inset** (`0.35\linewidth`): Stacked 2-panel comparison (`L2` vs. `ours` with a dashed `tol.` band) illustrating how an $L_2$ penalty averages across outliers while a robust penalty locks onto the target surface.
* **Anisotropic Slack / Bound Inset** (`0.30\linewidth`): A simple 2-link planar arm under a ceiling showing why joint 1 has smaller rotational slack $\delta_1$ than joint 2 ($\delta_2$).
* **Physical Toy Analogy Inset** (`0.22\linewidth`): A minimal schematic of a bimetallic strip or parallel-plate capacitor positioned right next to the governing 1D equation.

---

## 4. Programmatic Hybrid Raster + Vector Workflow (SVG $\to$ PDF)

When building overview figures or inline insets programmatically:

1. **Prepare the Raster Base**:
   - Use a 3D renderer, simulation export, hardware photography, or an image generation tool to create high-resolution visuals on a pure white background (`#FFFFFF`) with **no baked-in text**.
   - Use Python (`PIL`, `cv2`, `numpy`) to crop cleanly, remove background clutter, composite ghosted motion poses, or arrange split comparisons.

2. **Compose Vector Overlays in SVG**:
   - Embed the raster PNG/JPEG (as a base64 data URI) inside an `.svg` file.
   - Add crisp vector overlays:
     - `<path>` / `<line>` elements with `marker-end` arrowheads and `stroke-dasharray` for trajectories, sightlines, and callouts.
     - Semi-transparent `<polygon>` / `<ellipse>` / `<path>` shapes (`fill-opacity="0.18"`) for corridors, frustums, or safe zones.
     - Minimal `<text>` labels (clean sans-serif or italic math symbols) with subtle white halos (`paint-order: stroke; stroke: #ffffff; stroke-width: 3px;`) so labels remain legible over shaded regions.

3. **Convert SVG to Vector PDF**:
   Export via Inkscape, Illustrator, or PyMuPDF (`fitz`):
   ```python
   import fitz  # PyMuPDF

   def svg_to_pdf(svg_path: str, pdf_path: str) -> None:
       doc = fitz.open(svg_path)
       pdf_bytes = doc.convert_to_pdf()
       with open(pdf_path, "wb") as f:
           f.write(pdf_bytes)
   ```

4. **Embed Inline Insets in LaTeX**:
   - When `wrapfig` is available and away from section or page boundaries:
     ```latex
     \setlength{\columnsep}{10pt}%
     \setlength{\intextsep}{2pt}%
     \begin{wrapfigure}{r}{0.32\linewidth}
       \centering
       \includegraphics[width=\linewidth]{figs/inset_example.pdf}
     \end{wrapfigure}
     ```
   - When `wrapfig` is unavailable or near float boundaries, use a side-by-side `minipage`:
     ```latex
     \noindent\begin{minipage}[c]{0.66\textwidth}
     % Paragraph sentences (strictly one sentence per line)
     \end{minipage}\hfill%
     \begin{minipage}[c]{0.31\textwidth}
       \centering
       \includegraphics[width=\linewidth]{figs/inset_example.pdf}
     \end{minipage}\par\vspace{2pt}
     ```
