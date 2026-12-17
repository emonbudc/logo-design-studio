# Logo Design Studio

An expert AI skill for strategic logo design, brand identity development, visual direction,
prompt engineering, critique, and production-ready logo systems.

Logo Design Studio guides an AI agent like a senior identity designer — strategy before styling,
meaning before decoration. It is not a collection of image-generation prompts: it covers the full
design-thinking and execution process, from brand discovery to production handoff.

## What it covers

- Brand discovery, positioning, personality, and audience analysis
- Competitor differentiation and category-cliché avoidance
- Concept territories: symbol, icon, wordmark, lettermark, combination, negative-space marks
- Shape psychology and geometric construction
- Typography selection, customization, and multilingual checks
- Colour psychology, palette roles, contrast, and one-colour fallbacks
- Minimalist, premium identity direction without generic AI-looking effects
- Responsive logo systems, app icons, and favicons
- Illustrative colourful app-icon direction (gradient tile, device ecosystem, bold central symbol) when the brief calls for it
- Image-generation prompt engineering with explicit exclusions
- Iterative critique: silhouette, 16 px, one-colour, light/dark, shelf tests
- SVG/PNG production guidance and honest final handoff

## Installation

This is a standard Agent Skills folder: `SKILL.md` at the root, with `references/`,
`workflows/`, `templates/`, and `examples/` alongside it. Keep the folder together.

```bash
git clone https://github.com/emonbudc/logo-design-studio.git
```

Then copy or symlink the folder into the skills location your AI agent reads, following that
agent's current skill-discovery documentation. Folder locations and metadata conventions vary
by agent, so adapt the placement if required. Compatibility with any specific AI platform is
not claimed unless you verify it with that platform's own documentation.

## Usage

Ask the agent to create, redesign, evaluate, or prepare a logo. Useful inputs:

- Brand name with exact spelling, what it does, and who it serves
- Where the mark will appear (app icon, website, print, signage…)
- Personality traits, colours to keep or avoid, and non-negotiables

Examples:

- "Design an icon-only logo for a cross-platform remote-control app. Navy and green, must read at 48 px, no text."
- "Review this logo against your quality checklist and tell me the three highest-impact fixes."
- "Redesign our wordmark: keep the name and navy colour, make it feel more premium and less generic."
- "Prepare the production handoff: SVG master, monochrome and reversed variants, favicon sizes."

If you have no direction, ask the agent to lead discovery and propose concept routes first.
A brief template is in `templates/design-brief.md`; a worked example is in `examples/example-brief.md`.

## Directory structure

```
logo-design-studio/
├── SKILL.md                  # Main skill instructions (root)
├── README.md
├── LICENSE
├── references/
│   ├── logo-principles.md
│   ├── color-theory.md
│   ├── typography.md
│   ├── shape-and-geometry.md
│   ├── app-icon-favicon.md
│   ├── illustrative-app-icon.md
│   ├── prompt-engineering.md
│   ├── production-handoff.md
│   └── quality-checklist.md
├── workflows/
│   ├── brand-discovery.md
│   ├── logo-generation.md
│   └── logo-review.md
├── templates/
│   └── design-brief.md
└── examples/
    └── example-brief.md
```

## Important

Generated images are concept artwork unless rebuilt and validated as clean vector assets.
The skill instructs the agent not to misrepresent raster output as production SVG, not to
imitate protected marks, and not to claim trademark clearance without proper checks.

## License

MIT — see [LICENSE](LICENSE).
