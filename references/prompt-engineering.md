# Image-Generation Prompt Engineering for Logos

Image generation produces concept art, not production vectors. Direct it precisely, then rebuild.

## Prompt order
1. Output type: "flat vector-style logo mark, single symbol, centred".
2. Brand and product context in one sentence.
3. Core concept and meaning (the one idea).
4. Silhouette and construction: shapes, proportions, negative space.
5. Palette with exact HEX values and contrast requirement.
6. Style constraints: flat colour, no gradient/glow/3D unless strategically required.
7. Background and framing: plain background, generous padding, square canvas for icons.
8. Exclusions: no text/letters/tagline (icon-only), no mockups, no devices, no watermark, no stock symbols.
9. Intended use and smallest size it must survive.

## After generation
- Inspect for malformed geometry, accidental letters, imitation-like marks, and artifacts.
- Judge the silhouette in solid black before judging colour.
- Refine by changing one major variable at a time.
- Rebuild the approved direction as clean SVG paths; never present raster output as a vector master.
