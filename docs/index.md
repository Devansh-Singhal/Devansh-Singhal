---
title: How Send a Bouquet renders a 3D scene as coloured text
description: A closer look at the WebGL ASCII renderer behind the interactive Send a Bouquet demo.
---

# How Send a Bouquet renders a 3D scene as coloured text

By [Devansh Singhal](https://www.linkedin.com/in/devansh-singhal000/)

[Send a Bouquet](https://sendabouquet.vercel.app/) animates a bouquet of lilies in the browser. The petals move in 3D, but the final frame is a grid of coloured characters. A scene canvas and a WebGL shader handle the two stages separately.

## Turn one cell into one glyph

The renderer draws the flowers to an offscreen canvas. The shader divides its output into cells and samples the source frame at each cell's centre. It uses the sample's brightness to choose a glyph density and its colour to tint the glyph. The shape itself comes from an atlas of pre-drawn characters.

The density and glyph choices both use the cell coordinates as input to a hash. That gives adjacent cells different textures. The hash stays the same across frames, so the texture does not randomly flicker as the flower opens. A cell can still change when the image underneath it gets brighter or darker.

## What to look for in the demo

Open the demo and watch the edges of the petals as they unfold. The scene still moves smoothly even though the visible grid is fixed. Cells change when the petal slides underneath them. Brighter areas pick denser marks, while the underlying render determines the pinks and greens.

The renderer also has a Canvas 2D fallback for browsers that cannot run the WebGL pass. Both paths can work with the same scene, so changing how the petals open does not require rewriting the text effect.

[Try the interactive bouquet](https://sendabouquet.vercel.app/) · [Read the renderer on GitHub](https://github.com/Devansh-Singhal/send-a-bouquet/blob/main/bouquet.html)
