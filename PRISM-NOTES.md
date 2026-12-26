# PRISM PANIC — implementation notebook

This branch is a self-contained experiment. The main branch and the older specimens are preserved.

## Three independent render layers

1. **GitHub's Markdown/HTML renderer** owns all actual document layout, links, semantics and disclosures. Tables are used as a specimen grid and a rowspan/colspan-like composition. Github retains control of its page styling.
2. **Browser SVG image rendering** owns the panel interior. Each repository-owned SVG has a self-contained coordinate system, gradients and optional shapes/effects, not arbitrary host CSS.
3. **Native GitHub diagram and 3D renderers** are separate text-to-graphic pipelines. Mermaid's node-local class styling and ASCII STL geometry are native syntaxes, not extensions of the README's CSS.

## Techniques and portability

| Technique | Asset or section | Intended result / caveat |
|---|---|---|
| Theme-specific picture source | `hero-night.svg`, `hero-day.svg` | Native light/dark selection; default dark art if unsupported |
| RGB split typography | both heroes | Repeated offset text layers plus gradient fill. Fonts may vary by browser |
| Geometric gallery | rift, opal, lens, afterglow | True SVG polygons, facets, overlaid rings and waveform paths |
| Symbol reuse / nested viewports | `recursive-console.svg` | Reuse one console and jewel inside six more nested viewports. No external references |
| SVG-local mask and alpha compositing | `ghost.svg` | Transparent holes literally sample the page's background |
| Slow local CSS | `slow-rave.svg` | Closed-by-default experiment; only animates under `prefers-reduced-motion: no-preference`, static otherwise |
| Fragment-selected SVG named views | `spectral-sprite.svg` | Experimental; URL rewriting may drop fragments, so show base sheet too |
| HTML tables & semantic details | README | Each card can navigate independently; nested disclosures are a reusable control |
| Native diagram style | Mermaid block | Renderer supports a limited syntax, not arbitrary document styling |
| Native 3D | PRISM-SCULPTURE.md | ASCII STL mesh, viewer support depends on client |

All SVGs contain text/paths/gradients/shapes only. No `script`, no `foreignObject`, no inline host page styling, no external resources, fonts, or trackers. CSS is scoped inside the *image file* and cannot style the parent Markdown document. The separate renderers are used in their documented supported contexts.

- GitHub Docs: [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- GitHub Docs: [Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- Existing baselines: [Chromatic Violence Lab](./CHROMATIC-VIOLENCE-LAB.md), [Crystal Lab](./CRYSTAL-LAB.md), [Shenanigans Lab](./SHENANIGANS.md)

[Return to the console](./README.md)

## First live-render observations (2026-12-25)

Tested in a signed-out Chromium browser on the branch's GitHub Markdown preview, not a local imitation. Result:

- The 929 px wide Markdown article showed no horizontal overflow. Light-mode hero was selected and rendered; all 18 image occurrences (including optional disclosure assets) loaded. Four optical tile links and the recursive monitor were visually verified.
- Opening nested disclosure panels worked. The native Mermaid reactor displayed the six named nodes in the embedded renderer.
- The native ASCII STL Markdown renderer displayed the blue faceted jewel with controls for Solid / Surface Angle / Wireframe, rotation, zoom and pan.
- Named SVG fragment IDs survived in the rendered `src` attributes, and the three small specimens changed their positions, **but the image's intrinsic 900×250 aspect ratio caused adjacent tiles to leak into the requested viewport**. This is a partial effect, not isolated production sprites; use separate assets or a correctly sized standalone viewport for robust final cards.
- The dark hero source was present and validated as a well-formed SVG; the browser remained in light mode during this check. The slow-rave art loaded and uses a reduced-motion media query; precise animation/reduced-motion behavior and a 390 px physical mobile viewport were not measured.

The main branch remains unchanged. All eleven SVG assets passed XML parsing and contained no script/foreignObject or network resources. The STL has 32 triangles and all 48 unique edges occur exactly twice.
