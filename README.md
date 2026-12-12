# Griddie.

![Griddie promotional visual — conceptual artwork](assets/marketing/griddie-gumroad-landscape-concept.png)

> Promotional artwork is a design concept. For an authentic Illustrator panel capture, see [the screenshot](assets/screenshots/griddie-panel-user-screenshot.png).

**Your grid companion.**  
**Less setting up. More designing.**

Griddie is an offline-first grid generation utility for Adobe Illustrator and Figma. It helps designers construct customisable layout and geometric grids without repetitive manual setup.

> **Status:** v0.3.5 development beta. Adobe Illustrator and Figma integration testing is outstanding. This repository is private and the source is proprietary. The project is not advertised here as production-ready.

## Editions

| Edition | Target | Technology | Status |
|---|---|---|---|
| Adobe Illustrator | Windows, Illustrator 2026 | CEP panel, HTML/CSS/JS, ExtendScript | Beta, host testing required |
| Figma | Figma desktop plugin | Plugin API, HTML/JS | Beta, host testing required |
| Affinity | Under consideration | To be researched | Not implemented |

## Grid systems

- **Columns:** column count, margins and gutters.
- **Modular:** configurable columns and rows.
- **Baseline:** repeated alignment intervals.
- **Geometry:** isometric, triangular, repeating hexagonal, pentagonal construction, radial and concentric patterns.

The geometric grid engine generates bounds-constrained paths, but visible stroke edges may extend half a stroke width beyond geometry bounds. Composition/Classic and Rabatment controls were removed from the v0.3.2 interface after user testing; older manuals may still mention them.

## Workflow

1. Open an Illustrator document or select a Figma frame.
2. Select the target artboard or frame.
3. Choose a grid system and adjust its settings.
4. Review the panel's non-destructive preview.
5. Generate the grid. Where supported, further setting changes replace the extension-owned grid when live updates are enabled.
6. Use **Clear generated grid** to remove only extension-tagged output.

## Interface

Dark and light themes, Space Grotesk font preference (local installation required), a dedicated Settings page, fill/stroke output, named presets, and a multi-format colour editor for HEX, RGB, CMYK and HSL. CMYK conversion for Figma is approximate because Figma uses RGB colour channels.


## Development packages

- [Illustrator for Windows v0.3.5 beta](releases/beta/Griddie-v0.3.5-Windows-Beta.zip)
- [Figma v0.3.5 development beta](releases/beta/Griddie-v0.3.5-Figma-Beta.zip)
- [Previous Illustrator v0.2 fallback](releases/archive/Griddie-v0.2-Windows-Illustrator2026.zip)

These are **development archives**, not signed or externally validated stable installers. See [installation instructions](docs/INSTALLATION.md).

## Installation

**Illustrator:** Quit Illustrator. Back up the previous extension directory. Extract the Windows package so `Griddie` sits inside `%APPDATA%\Adobe\CEP\extensions`. Reopen Illustrator and choose **Window → Extensions (Legacy) → Griddie**. Unsigned CEP packages may need the development configuration already used with the prior working build.

**Figma:** Extract the Figma package. In Figma desktop choose **Plugins → Development → Import plugin from manifest**, and select the included `manifest.json`. The development manifest contains a placeholder ID; Figma may require generating a valid local plugin ID. Select a top-level frame before launching.

The public Gumroad listing is at **https://iamopekan.gumroad.com/l/griddie**. Do not distribute unverified development builds as stable releases.

## Repository layout

- `apps/illustrator/`: Illustrator extension.
- `apps/figma/`: Figma development plugin.
- `assets/marketing/`: promotional materials. Clearly distinguish generated concepts from actual application screenshots.
- `docs/`: installation notes, technical documentation, roadmap and user manual.
- `legal/`: provisional policies, subject to legal review.
- `.github/workflows/`: automated checks.

## Test status

Node syntax validation and geometry unit checks were run on earlier development packages. They **do not** replace tests inside Illustrator or Figma. Before any public release, validate frame/artboard targeting, geometry clipping, preset persistence, colours, live updating, clearing safety, narrow panel widths and undo behaviour.

See [release checklist](docs/RELEASE-CHECKLIST.md), [security](SECURITY.md) and [changelog](CHANGELOG.md).

## Privacy

Current beta source was designed to work locally without accounts, artwork uploads or remote model APIs. Presets may be stored in local plugin/browser storage. Any third-party links or sales through Gumroad are governed by their respective services. Review the actual shipped code and final policies before release.

## Licensing

**Copyright © 2026 Opeyemi Ajayi (iamopekan). All rights reserved.** Private source code. No open-source licence is granted. Third-party components retain their own licences.

Made with ❤️ for designers by [iamopekan](https://instagram.com/iamopekan).
