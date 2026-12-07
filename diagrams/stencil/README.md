# Node family stencil (rough first pass)

| | |
|---|---|
| Status | **Draft v0.1, placeholder symbols.** Final symbols get drawn once the club settles the [node family](../../docs/network/node-families.md) names. |
| Last reviewed | 2026-12-07 |
| Applies to | Every WR4VR MeshCore network diagram |

![Preview of the eight node family symbols](preview.png)

## Purpose

One symbol per [node family](../../docs/network/node-families.md), so every diagram of the mesh uses the same shapes and everyone reads a "blueprint" the same way.

## Symbol language

| Feature | Meaning |
|---|---|
| **Hexagon** | Repeater (infrastructure) |
| **Circle** | Companion (personal device; doesn't repeat) |
| **Blue** | Club-owned |
| **Green** | Member-owned repeater |
| **Orange** | Personal companion |
| **Two-letter code** | The family: BB Backbone, CM Community, HM Home repeater, RV Roving, CN Canopy, HH Handheld, PK Pocket, TG Tag, HB Home base |
| **"G" badge** | Has GPS |
| **Dashed outline** | Moves around (Roving), or experimental (Tag) |
| **Triangle on top** | Tower site (Backbone) |
| **Ring on a line at the top** | Hoisted on a rope (Canopy) |

Shape and code both carry the meaning, so the symbols still work printed in black and white.

## Files

| File | What it is |
|---|---|
| `r1-backbone-repeater.svg` ... `r5-canopy-repeater.svg`, `c1-handheld.svg` ... `c4-home-base.svg` | One SVG per family. Open in a browser, or drop into any drawing tool. |
| `wr4vr-meshcore-stencil.drawio.xml` | A custom shape library for draw.io (diagrams.net) with all nine symbols |
| `preview.png` | The picture above |

## Recommended tool: draw.io (diagrams.net)

- Free, for everyone in the club: in a web browser at <https://app.diagrams.net>, as a desktop app, or as a VS Code extension.
- Diagrams save as `.drawio` files (XML), so they can live in this repository and changes show up in pull requests.
- It exports to PNG, SVG, PDF, and **Visio (`.vsdx`)** for members who use Visio.

### Load the stencil in draw.io

1. **In a web browser**, open this file on GitHub: `diagrams/stencil/wr4vr-meshcore-stencil.drawio.xml`, and click **Download raw file**.
2. **In draw.io** (web or desktop), open the menu **File > Open Library from > Device...** and pick the downloaded file.
3. **In draw.io**, the library appears in the left shape panel. Drag symbols onto the page.

### Visio users

Visio can't open the draw.io library directly. Either:

- **In Visio**, use **Insert > Pictures** and pick the SVG files (Visio keeps them as vector graphics), or
- draw the diagram in draw.io and use **File > Export as > VSDX**.

A native Visio stencil (`.vssx`) can be built later from the same SVGs if members ask for it.

## Changing a symbol

Change the generator, not the files by hand, so all symbols stay consistent. TBD: add the generator script to `configs/` once the symbols are final.
