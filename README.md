# pixel-language

A visual language study for web applications: flat colour blocks on a 12-column grid, with animated pixel sprites. One HTML file, no build step, no dependencies.

Open `index.html` in a browser.

## Sections

| Section | Content |
|---|---|
| Grid | 12 columns, no gutter, 1 px hairlines, 8 px module |
| Colour | 18 tokens in three rows: neutrals, the pop row (yellow, mint, rose, navy), cool accents |
| Type | Five roles with size, line height and tracking |
| Sprites | 54 animated sprites, drawn from text grids |
| Figures | People of 8 x 18 px with held props, a desk silhouette and a cactus on a floor band |
| Rails | Labelled hairlines with icon boxes of one column |
| Surfaces | Tile fields in one hue under a plain card |
| Overlap | Flat squares with a darker square at each crossing |
| Components | Buttons, chips, ruled cards |
| Charts | Tabs and a horizontal bar chart on the column grid |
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
| Instruments | lens, vortex, planet, potion, scope, atom, cryostat |
| Bench | petri, gel, pipette, tube, wellplate |
| Figures | researcher, analyst, presenter, courier |
| Scene | desk, cactus |
| Craft | book, coffee, camera, palette, pencil, scissors |

## Figures

| Item | Value |
|---|---|
| Body | 8 x 18 px, no face |
| Tokens | 1 hair, 2 skin, 3 top, 4 legs, 5 shoes, 6 top shade |
| Prop | Held in one hand, in colour, 2 to 4 frames |
| Furniture | Silhouette in the floor colour |
| Floor | One flat band, 24 px |

```js
def('researcher', [tint(body, { 1: 'P', 2: 'y', 3: 'l', 6: 'L', 4: 'B', 5: 'K' })]);
```

## Rails

| Item | Value |
|---|---|
| Rail | One hairline, 1.5 columns tall |
| Label | DM Mono, above the line, first column |
| Box | One column square, flat fill, centred on the line |
| Icon | 58 % of the box width, 44 % for tall sprites |

## Charts

| Item | Value |
|---|---|
| Row | Label in 3 columns, track in 5, value in 1; 48 px tall |
| Bar | 24 px, flat fill; one accent for the lead series |
| Ticks | Hairlines at 25, 50 and 75 % of the scale, in the track only |
| Tab | Selected by ink colour and weight 600 |
| Key | Under the chart, a swatch beside each name |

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
| Rail | Line draws from the left in 0.7 s; boxes fall 0.15 s apart |
| Bar | Grows in 10 steps over 0.6 s, rows 0.08 s apart |

All animation stops under `prefers-reduced-motion: reduce`.

## Reference

The layout principles and the subjects of the instrument icons, rails and figures were studied from mistral.ai. The palette, the sprites, the code and the page are original. No Mistral logo, font or illustration is included.
