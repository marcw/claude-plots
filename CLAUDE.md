# Pen Plotter SVG Notes

## Format
- A5 paper: 148mm x 210mm
- Use `viewBox="0 0 148 210"` with `width="148mm" height="210mm"`
- Keep at least 10-15mm margins on all sides

## Plotter Constraints
- **No opacity**: A pen is either down or up. `opacity` attributes are meaningless — everything draws at full darkness
- **No stroke-width variation**: The pen nib has a fixed width. Varying `stroke-width` in SVG has no visible effect on the physical output
- **No fill**: Only strokes. Set `fill: none` on everything
- **No clipping**: The plotter does NOT clip to the viewBox. If coordinates go outside the page bounds, the pen will physically move off the paper edge. All coordinates must stay within the safe drawing area
- **Stroke color**: Black pen on white paper. `stroke: black` only

## Coordinate Safety
- When using a `<g transform="translate(x,y) scale(s)">` wrapper, verify that ALL transformed coordinates land within 0-148mm (x) and 0-210mm (y)
- Check extremes: leftmost x, rightmost x, topmost y, bottommost y after transform
- Formula: `final_position = coordinate * scale + translate_offset`
- Negative coordinates in the source are fine IF they transform to positive mm values on the page

## What Works Well on Plotters
- Clean continuous paths — the plotter draws these beautifully
- Spirals and curves — smooth Bézier curves look great
- Geometric shapes with precise lines
- Varying **density** (more lines close together vs sparse) instead of stroke-width for emphasis
- Leaving empty space — it reads as intentional on paper

## What Doesn't Work
- Opacity-based layering or fading effects
- Stroke-width tapering (thick-to-thin lines)
- Anything relying on fill or color
- Very tiny details (< ~1mm) — the pen width swallows them
