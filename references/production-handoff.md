# SVG/PNG Production and Handoff

## SVG master
- Clean paths, sensible `viewBox` (256×256 for symbols), no embedded raster, no external fonts or dependencies.
- No live text in the finished mark; convert wordmarks to outlines or document the font and licence.
- Expand strokes to outlines in the master, or document the stroke-based variant explicitly.
- Validate the file opens and renders identically in a browser and an editor.

## Exports
- Transparent PNG at useful sizes (e.g. 1024, 512, 256, 128) plus favicon sizes.
- Monochrome positive, reversed, light-background, and dark-background variants as needed.
- App-icon source at 1024×1024 with safe-area padding.

## Handoff notes
- Concept rationale in plain language.
- Colour HEX values and roles; typography name, weight, and licence status.
- Clear-space rule and minimum size.
- Honest status: concept art vs production-ready; no trademark-clearance claim without a real search.
