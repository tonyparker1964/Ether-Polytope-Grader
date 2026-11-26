# Ether Polytope Grader

**Live:** https://tonyparker1964.github.io/Ether-Polytope-Grader/  
**About:** https://tonyparker1964.github.io/Ether-Polytope-Grader/about.html

An animation studio for higher-dimensional geometry. It spins the regular shapes from 2D up to 19D, projects them to the screen, and color-grades the result with DaVinci Resolve–style Primaries bars.

## Features

- **Shapes from 2D to 19D:** polygons and stars; the Platonic solids, the star tetrahedron and five cubes; all six regular 4D shapes (5-cell to 120-cell); E8 (4₂₁) in 8D; and the simplex, hypercube (up to 13D) and cross-polytope families in every higher dimension.
- **Rotation:** a master speed plus one slider for each plane the shape turns in.
- **Hand rotation:** drag the shape to turn it, pick which hidden axis the drag turns into, Shift-drag to twist, scroll to zoom.
- **Infinity dive:** an endless flight into the center, with speed, nesting, twist and hue-step controls.
- **Grading:** Lift, Gamma, Gain and Offset bars (Y/R/G/B), Contrast, Pivot, Saturation, Hue, Temp, Tint and Lum Mix, with six presets, applied by a WebGL shader.

## Keyboard

| Key | Action |
| --- | --- |
| Space | Pause or play the spin |
| I | Infinity dive on or off |
| Shift + D | Bypass the grade |
| Double-click | Reset a slider or bar |

## Run locally

It is one self-contained HTML file. Open `index.html` in a browser; no build step.
