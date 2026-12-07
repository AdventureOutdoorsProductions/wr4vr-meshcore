# Diagrams

| | |
|---|---|
| Status | Placeholder |
| Last reviewed | 2026-12-06 |
| Applies to | Network and build diagrams |

## What will go here

This folder is empty for now. It will hold:

- **Coverage prediction images** for each candidate site, named after the site code in lowercase, for example `villarica-1-prediction.png` (see [Naming conventions](../docs/network/naming-conventions.md#files-in-this-repository)). See [Site selection](../docs/network/site-selection.md#coverage-prediction-tools).
- **Network diagrams** that are too detailed for the [coverage plan](../docs/network/coverage-plan.md).
- **Build diagrams**, such as how a repeater's antenna, surge arrestor and ground connect.

## Stencil

The club's [node family stencil](stencil/README.md) has one symbol per type of radio, as SVG files and a draw.io library. Use it in every network diagram.

## Rules for this folder

- Prefer [Mermaid](https://mermaid.js.org/) diagrams written in Markdown, because GitHub shows them and changes are easy to review. The [coverage plan](../docs/network/coverage-plan.md) has an example.
- Images: PNG or SVG, under 1 MB each.
- No exact host addresses or private details in any diagram. This repository is public.
