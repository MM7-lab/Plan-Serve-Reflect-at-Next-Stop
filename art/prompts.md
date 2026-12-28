# Paper-Theatre Scenery Art Prompts & Raw Assets

Generated with Nano Banana (`generate_image`, aspect ratio `16:9`, 1344×756), then magenta-keyed (`#FF00FF` removed with connected-component cleanup + magenta despill), cropped flush to the bottom edge, composed into seamless `2048×512` (4:1) horizontal strips, encoded as WebP (total 230.2 KB across all 3 layers), and embedded as `data:image/webp;base64,...` data URIs in `index.html`. On `TOUCH` devices, the WebP is drawn onto a `1024×256` canvas texture at startup.

## `near` (`near_raw.jpg`)
Prompt (provided by Tommy):
```
Layered paper-cut theatre scenery, one single horizontal strip,
flat front view, no perspective. Fictional old Hong Kong style
tenement buildings (tong lau) at night: rooftop water tanks,
laundry racks, warm glowing windows. Dark navy cut paper, thin pale
paper edge around the silhouette, subtle paper grain, soft layered
shadows. Buildings of varied heights, flush with the bottom edge.
Empty margin at far left and far right, no building touches the sides.
Solid flat magenta #FF00FF background, no gradient, no sky, no rain.
No text, no signs, no logos, no people. Widest aspect ratio available.
```

## `mid` (`mid_raw.jpg`)
Style reference: `near_raw.jpg`
Prompt:
```
Match the exact layered paper-cut theatre style, craft paper texture, thin pale cut-paper rim, soft layered shadows, and flat front view (no perspective) of the reference image. One single horizontal strip of fictional Hong Kong mid-ground buildings at night: public housing estates (H-blocks and slab estates with repeating balconies) and mid-rise commercial office towers, taller and slightly more distant than the reference. Slightly cooler slate-blue navy paper tone and slightly lower contrast than the reference, with clear warm yellow and a few pale blue glowing rectangular windows. Buildings of varied heights, flush with the bottom edge. Empty margin at far left and far right, no building touches the sides. Solid flat magenta #FF00FF background, no gradient, no sky, no rain. No text, no signs, no logos, no people. Widest aspect ratio available.
```

## `far` (`far_raw.jpg`)
Style reference: `near_raw.jpg`
Prompt:
```
Match the exact layered paper-cut theatre style, craft paper texture, thin pale cut-paper rim, soft layered shadows, and flat front view (no perspective) of the reference image. One single horizontal strip of a distant fictional Hong Kong high-rise city skyline at night: slender tall residential towers and skyscrapers clustered at varied heights, further away and simpler in detail than the reference. More muted dusty blue-indigo paper tone and lower contrast than the reference for atmospheric depth, with tiny sparse warm yellow and faint pale blue window dots. Buildings of varied heights, flush with the bottom edge. Empty margin at far left and far right, no building touches the sides. Solid flat magenta #FF00FF background, no gradient, no sky, no rain. No text, no signs, no logos, no people. Widest aspect ratio available.
```
