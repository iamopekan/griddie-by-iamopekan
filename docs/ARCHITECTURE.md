# Architecture

Griddie is a private two-platform monorepo. The Illustrator and Figma apps have separate runtime integrations and a related grid geometry implementation.

## Illustrator
Adobe CEP panel with HTML/CSS/JavaScript front end, geometry helpers and ExtendScript host integration. CEP compatibility, signing and Illustrator 2026 behaviour must be checked in the actual desktop application.

## Figma
Figma Plugin API controller (`code.js`), UI (`ui.html`) and geometry helper. Local development manifest may need a valid plugin ID. Figma's colour engine is RGB-based; CMYK is approximate.

## Design choices
- Prioritise non-destructive previews.
- Generate only when explicitly requested or when live canvas update is enabled after a first generation.
- Mark generated groups with ownership identifiers so clearing preserves unrelated artwork.
- Cap geometry complexity and debounce live updates.
- Prefer local storage. No account or server is needed for the current beta.
- Keep Illustrator-specific features separate from the Figma API.

## Planned refactor
Extract common geometry, colour conversion and design tokens after confirming parity and regression tests. Do not move working host-specific functions into shared packages without integration tests.
