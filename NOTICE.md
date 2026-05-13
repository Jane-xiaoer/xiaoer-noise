# 小耳 · Perlin 地形

This site is a fork of:

- **onomuta/onom-gen** — `sketch012.html` Perlin Noise generator
- Author: onomuta (https://github.com/onomuta)
- License: Apache License 2.0 — see LICENSE
- Source: https://github.com/onomuta/onom-gen
- Original demo: https://onomuta.github.io/onom-gen/sketch012.html

## Modifications (by Jane / 小耳)

- Default parameter values changed to match Jane's chosen preset
  (posY=170, cameraNear=600, meshSizeX=2400, meshSizeY=2000,
  densityX=40, noiseScale=0.36, strokeWeightVal=1.8, exportMax=611).
- Renamed `sketch012.js` → `sketch.js`.
- `index.html`: title 改为 `小耳 · Perlin 地形`, added 👂 SVG favicon,
  `lang="ja"` → `lang="zh-CN"`.

URL query string still overrides all defaults — same behaviour as the
upstream sketch.
