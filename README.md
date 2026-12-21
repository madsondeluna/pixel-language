# pixel-language

A visual language study for web applications: flat colour blocks on a 12-column grid, with animated pixel sprites. One HTML file, no build step, no dependencies.

Open `index.html` in a browser.

## Sections

| Section | Content |
|---|---|
| Grid | 12 columns, no gutter, 1 px hairlines, 8 px module |
| Colour | 18 tokens in three rows: neutrals, warm ramp, cool accents |
| Type | Five roles with size, line height and tracking |
| Sprites | 30 animated sprites, drawn from text grids |
| Surfaces | Tile fields in one hue under a plain card |
| Overlap | Flat squares with a darker square at each crossing |
| Components | Buttons, chips, ruled cards |
| Motion | Block entrances and four pixelation effects |

## Grid

| Item | Value |
|---|---|
| Wrap | 1200 px, hairlines outside the content box |
| Column | 100 px at full width |
| Section | Title in 3 columns, content in 9 |
| Clear zone | No line passes behind text |

## Type

| Role | Font | Source |
|---|---|---|
| Display, body | Inter Tight | Google Fonts |
| Label, code | DM Mono | Google Fonts |
| Pixel | Silkscreen | Google Fonts |

## Sprites

A sprite is a list of frames. A frame is a list of strings, one character per pixel. Each character maps to a colour token; a dot is transparent.

```js
def('bolt', [frameA, frameB], [0, 0, 0, 1]);
```

| Argument | Meaning |
|---|---|
| name | Used in `data-sprite="name"` |
| frames | Arrays of equal-sized rows |
| sequence | Frame index for each 200 ms step |

Place a sprite with `<span data-sprite="dna" data-px="6"></span>`. `data-px` is the size of one sprite pixel in CSS pixels.

A sprite within 96 px of the pointer runs at double rate and hops by one of its own pixels.

| Group | Sprites |
|---|---|
| Molecular | peptide, pore, bacterium, yeast, beads, docking, dna, protein, virus, cell, membrane, antibody |
| Lab and computing | reads, pipeline, cluster, gpu, plot, microscope, plant, flask, chip, network, terminal, code |
| General | flag, gem, bot, bolt, key, critter |

## Motion

| Effect | Timing |
|---|---|
| Block fall | 0.9 s ease-out, vertical squash 0.95 then 1.02 |
| Block enter | 0.7 s ease-out, 60 px |
| Sprite frame | 200 ms, stepped |
| Dissolve | 4 tiles per step, random order |
| Resolution steps | Cells of 32, 16, 8 and 4 px |
| Staircase wipe | 3 cells per step |
| Glyph scramble | 1 glyph settles every 2 steps |

All animation stops under `prefers-reduced-motion: reduce`.

## Reference

The colour ramp and the layout principles were studied from mistral.ai. The sprites, the code and the page are original. No Mistral logo, font or illustration is included.
