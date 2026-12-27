---
layout: ../../layouts/Post.astro
title: Drawing contours without a height map
description: How a few sine waves turn a stack of ellipses into a hill.
date: '2026-12-27'
---

Look at the [terrain generator](/terrain/) and follow a single line around the hill. Every bend in the coastline leaves a faint echo near the summit. The trick is to reuse the same wave for every ring.

## Start with an ellipse

Take 360 samples around a circle. At each angle `a` in radians, plot `x = 208 * cos(a)` and `y = 178 * sin(a)`. The unequal radii stretch the circle sideways. Join the samples with straight lines and close the SVG path with `Z`.

Now vary both radii by the same factor:

```js
const ripple = 0.14 * Math.sin(3 * a + phase)
             + 0.08 * Math.cos(5 * a - phase)
             + 0.04 * Math.sin(8 * a + phase);
```

The first term gives the hill three broad lobes. The other two add smaller bends. Integer frequencies matter: after one full turn each wave returns to its starting value, so the join stays smooth.

## Move uphill

For each of 46 rings, set `t` to the ring index divided by 46. The simplest radius is `1 - t`. Multiply the ripple by that same factor again and the smaller bends fade faster than the hill shrinks.

```js
const r = (1 - t) * (1 + ripple * (1 - t)
          + 0.12 * t * Math.sin(4 * a + phase));
```

That last wave gives the summit a shape of its own. Shifting the centre as `t` increases packs lines closer on one side, suggesting a steeper slope.

Try **New terrain**. It changes just one number, `phase`, for the entire drawing. Randomising it separately for each ring would make neighbouring lines wander across each other instead of following the same ridge.
