<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/prism-panic/hero-night.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/prism-panic/hero-day.svg">
  <img src="./assets/prism-panic/hero-night.svg" width="100%" alt="Prism Panic: a chromatic arcade console with giant rainbow title and faceted prismatic gem">
</picture>

# PRISM PANIC

**SPECIMEN 03 / THE README HAS ENTERED A BOSS PHASE**

[01 · Optical gallery](#optical-gallery)　◆　[02 · Recursive console](#recursive-console)　◆　[03 · Renderers in renderers](#renderers-in-renderers)　◆　[04 · Technical notes](./PRISM-NOTES.md)

<sub>All art lives in this repository. Nothing here depends on an external badge service, a script, or custom page CSS.</sub>

</div>

<p align="center"><img src="./assets/prism-panic/divider.svg" width="100%" alt=""></p>

## Optical gallery

Four independently clickable viewport cards, each drawn inside its own image sandbox. This is layout as a composition of renders.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="./assets/prism-panic/rift.svg"><img src="./assets/prism-panic/rift.svg" width="100%" alt="CHROMATIC RIFT"></a><br><b>CHROMATIC RIFT</b><br><sub>false depth / concentric rotating polygons</sub></td>
<td width="50%" align="center" valign="top"><a href="./assets/prism-panic/opal.svg"><img src="./assets/prism-panic/opal.svg" width="100%" alt="OPAL BLOOM"></a><br><b>OPAL BLOOM</b><br><sub>radial facets / spectral diffraction</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="./assets/prism-panic/lens.svg"><img src="./assets/prism-panic/lens.svg" width="100%" alt="LENTICULAR EYE"></a><br><b>LENTICULAR EYE</b><br><sub>offset rings / impossible parallax</sub></td>
<td width="50%" align="center" valign="top"><a href="./assets/prism-panic/afterglow.svg"><img src="./assets/prism-panic/afterglow.svg" width="100%" alt="ANALOG AFTERGLOW"></a><br><b>ANALOG AFTERGLOW</b><br><sub>phosphor waves / RGB channel split</sub></td>
</tr>
</table>

<p align="center"><img src="./assets/prism-panic/divider.svg" width="100%" alt=""></p>

## Recursive console

<img src="./assets/prism-panic/recursive-console.svg" width="100%" alt="Six concentric retro terminal windows repeat toward a single central gem; no actual windows, scripts, or OS controls.">

**A picture with pictures inside itself.** This is one self-contained SVG, using a shared `symbol` and `use`, then repeated nested SVG viewports. No JavaScript, no external asset dereferencing. The console's art is actually reused inside itself, instead of painting seven unrelated mockups.

<details>
<summary>🔮 Open the optical layer rack</summary>

### Masked host-color refraction

<img src="./assets/prism-panic/ghost.svg" width="100%" alt="A transparent ribbon pierced by nine transparent elliptical holes; GitHub's own page background shows through.">

The empty spaces really are empty. On light mode the holes are light; on dark mode they are dark. The image is transparent, so the page itself becomes a pigment.

<details>
<summary>🌀 Enable the slow rave / motion experiment</summary>

This optional exhibit uses slow SVG-local CSS animation (24s orbit, 12s sweep), no flash and no script. Close this panel to hide it. If reduced motion is preferred, the SVG stops its animations.

<img src="./assets/prism-panic/slow-rave.svg" width="100%" alt="Slowly rotating rings with a single gentle scanning beam. Static for reduced-motion preferences.">

[Open SVG source](./assets/prism-panic/slow-rave.svg) · [View static alternative](./assets/prism-panic/lens.svg)

</details>

</details>

<p align="center"><img src="./assets/prism-panic/divider.svg" width="100%" alt=""></p>

## Renderers in renderers

The real recursion is in the stack: Markdown lays out a tiny interface, images act as self-contained drawing stages, and GitHub's native diagram/model renderers turn *text* into new graphics.

<details>
<summary>🎛️ Native Mermaid palette reactor</summary>

```mermaid
flowchart LR
    A((INK)) --> B{{PRISM}}
    B --> C[ACID]
    B --> D[OPAL]
    B --> E[VOID]
    C --> F((GLOW))
    D --> F
    E --> F
    classDef ink fill:#160f28,stroke:#ff4cb9,stroke-width:3px,color:#fff
    classDef prism fill:#ffe3a3,stroke:#fa3d9d,stroke-width:3px,color:#31163d
    classDef acid fill:#b8ff74,stroke:#338c4b,stroke-width:3px,color:#182d24
    classDef opal fill:#a6fcff,stroke:#4677d9,stroke-width:3px,color:#271754
    classDef void fill:#57318b,stroke:#fda8f6,stroke-width:3px,color:#fff
    class A,F ink
    class B prism
    class C acid
    class D opal
    class E void
```

The diagram colors are native node styles, not injected page CSS. If the embedded renderer isn't available, the palette is: Ink → Prism → Acid / Opal / Void → Glow.

</details>

<details>
<summary>💎 One asset, three named windows: experimental SVG view fragments</summary>

<p align="center"><img src="./assets/prism-panic/spectral-sprite.svg" width="100%" alt="Three gems in one source sprite: Acid, Opal and Void."></p>

<table><tr>
<td width="33%" align="center"><img src="./assets/prism-panic/spectral-sprite.svg#acid" width="100%" alt="Acid viewport"><br><b>ACID</b></td>
<td width="33%" align="center"><img src="./assets/prism-panic/spectral-sprite.svg#opal" width="100%" alt="Opal viewport"><br><b>OPAL</b></td>
<td width="33%" align="center"><img src="./assets/prism-panic/spectral-sprite.svg#void" width="100%" alt="Void viewport"><br><b>VOID</b></td>
</tr></table>

**Live-render finding:** named SVG `view` fragments survived in GitHub's HTML and moved the view, but the 900×250 intrinsic aspect ratio leaked neighboring tiles into the small crops. This is an experimental effect, not production sprite cropping. The original full sheet remains visible above.

</details>

<details>
<summary>🧊 Native 3D rendering / faceted jewel</summary>

A tiny 3D object, defined as plain ASCII STL. [Open the actual 3D specimen](./PRISM-SCULPTURE.md) and rotate it in GitHub's model viewer if available. The textual fallback is a solid faceted jewel with a pointed crown and pavilion.

</details>

<p align="center"><img src="./assets/prism-panic/divider.svg" width="100%" alt=""></p>

<table>
<tr>
<td rowspan="2" width="49%" align="center">
<b>◆ ART DIRECTOR'S CONSOLE</b><br>
<img src="./assets/prism-panic/opal.svg" width="240" alt="One luminous geometric opal prism"><br>
<sub><b>MODE:</b> image-only effects<br><b>OUTPUT:</b> actual Markdown</sub>
</td>
<td width="51%"><b>01 / ART</b><br><sub>SVG is a drawing stage with masks, patterns, filters and viewports.</sub><br><a href="./PRISM-NOTES.md">View implementation notes ↗</a></td>
</tr>
<tr>
<td><b>02 / ARCHITECTURE</b><br><sub>GitHub-native links and disclosures become the navigation.</sub><br><a href="./SHENANIGANS.md">Visit BirdOS ↗</a></td>
</tr>
</table>

> [!TIP]
> The readable text is always present even if images are blocked, and the motion experiment is closed by default.

## Archive access

The original [Chromatic Violence Lab](./CHROMATIC-VIOLENCE-LAB.md), [Crystal Lab](./CRYSTAL-LAB.md), and [Shenanigans Lab](./SHENANIGANS.md) are preserved on this branch. The original `main` branch is unchanged.

<div align="center">

<img src="./assets/prism-panic/divider.svg" width="100%" alt="">

**END TRANSMISSION / STILL TOO MUCH COLOR**

[Back to top](#prism-panic) · [Source view](./PRISM-NOTES.md)

</div>
