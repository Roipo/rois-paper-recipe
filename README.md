# Roi's Paper Recipe

An opinionated [Agent Skill](https://agentskills.io) for drafting, reviewing, and refining academic research papers in robotics, computer graphics, geometry processing, vision, and optimization.

## What It Enforces

- **Narrative structure**: A 4-part Introduction (Motivation funnel, pure Goal without method details, Challenge, Approach) followed by focused contributions (typically three) and zero roadmap paragraphs.
- **Dry, clear positioning**: Funnel-structured Related Work that makes methods the grammatical subject, reports aims rather than raw benchmark inventories, and explicitly compares against the closest prior work.
- **Pedagogical Method & Results**: Overview first, toy example before formal notation, numbered rationales for design choices, complexity-ordered Results, and candid Limitations.
- **Crisp, literal prose**: Concrete sentence-level editing rules targeting common LLM and draft habits (hedge inferences but never measured data, SVO word order, concise sentences with a 20-word audit trigger, literal verbs, no rhetorical colons or em-dashes, term-first definitions, and one sentence per line in `.tex` files).
- **Visual storytelling**: Guidelines and a hybrid raster+vector (SVG to PDF) workflow for self-contained overview figures and 1/4–1/3 width inline insets.

## Repository Structure

```text
rois-paper-recipe/
├── LICENSE
├── README.md
├── SKILL.md                             # Core instructions, style rules, and audit checklist
└── references/
    ├── recipe_rules.md                  # Structural breakdown and reader expectations
    ├── ai_style_corrections.md          # Before/after sentence-level editing catalogue
    ├── exemplars.md                     # Synthetic worked examples across three domains
    ├── figures_and_insets.md            # Overview figure archetypes, inline insets, and SVG->PDF workflow
    └── latex_templates.md               # LaTeX templates with commented examples
```

## Installation

Ask your agent to install the skill from https://github.com/Roipo/rois-paper-recipe.

## Usage

Open your project and try this request.

> Read the content of this project and use the `rois-paper-recipe` skill to draft a paper.

## Acknowledgments

I learned the four-part structure of an introduction (Motivation, Goal, Challenge, Approach) from Yaron Lipman, who told me he had learned it at Princeton. Over the years, I developed this writing recipe through my own experience writing, reviewing, and teaching.

I'm grateful to the mentors, colleagues, and coauthors who shaped how I write. If I've missed a credit, please open an issue with a reference.

The three worked case studies are fictional. Other examples draw on my experience writing and editing papers with collaborators.

## License

This skill is shared under the [Creative Commons Attribution 4.0 International license](LICENSE).
