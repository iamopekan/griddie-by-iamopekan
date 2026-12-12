# Griddie 0.3.0 | Windows development beta

Quit Illustrator. Back up your existing Griddie folder outside the CEP extensions directory. Extract this ZIP and copy Griddie into `%APPDATA%\Adobe\CEP\extensions`. Restart Illustrator and open Window > Extensions (Legacy) > Griddie. Use the same CEP development configuration as your existing working installation. This package is unsigned; do not distribute as a verified stable release. Rollback: quit Illustrator, remove this folder and restore your backup.

## Manual
Follow active artboard or choose an explicit target. The panel preview does not create artwork. All artboards previews the active board only. Generate creates tagged vector groups; Clear removes tagged v0.3 groups only. Old v0.2 layers must be removed manually after inspection. Points are the measurement unit.

Columns: vertical layout cells. Modular: rows and columns. Baseline: repeated horizontal or vertical alignment lines. Thirds: focal intersections. Golden ratio: 38.2% and 61.8% divisions. Golden spiral: sampled logarithmic curve, radius grows by phi every quarter turn. Diagonal: corner-to-corner lines. Cross: centre axes. Rabatment: square boundary within a rectangle; double uses both ends. Square regions are rejected. Isometric: rotated triangular lattice. Triangular: equilateral construction cells. Hexagonal: repeating honeycomb. Pentagon: repeating regular polygons with gaps. Radial: rays with adjustable divisions. Concentric: polygonal approximations of circles with adjustable spacing. All geometry is bounded by margins; stroke edges may extend by half the stroke width. Fill applies to closed cells only. Native guides ignore some appearance settings. Enter HEX #RRGGBB, RGB 0–255, CMYK 0–100, or HSL hue 0–360 and percentages 0–100, separated by commas. Both colour fields must use the selected format. CMYK preview is approximate; Illustrator receives native CMYK channels. Presets are local.

## Verification
Run `node tests/geometry.test.js`. Syntax and geometry checks are not Illustrator integration tests. Test document switching, portrait and landscape, all targets, guides, fill/stroke, preset migration, colour formats, clear safety, undo and narrow panel widths before release. Known limitations: no actual Illustrator host test; sampled curves; no automatic migration of old generated layers; no font assets; no cloud or AI. Baseline bold interval, spiral rotation and advanced colour sampling are pending.

## Privacy and terms (draft)
This build stores presets locally and has no analytics, accounts, cookies, remote APIs or artwork uploads. The Instagram link is external. Gumroad separately processes purchases under its own policies. Use at your own risk during beta; keep backups. Refund requests for voluntary payments should be handled through Gumroad subject to applicable law. Confirm publisher details, contact, distribution rights and applicable Nigerian law before publication. No legal review completed.

Made with ❤️ for designers by [iamopekan](https://instagram.com/iamopekan)

## v0.3.1 beta
Geometry replaces Composition. Click Generate once to activate live canvas updates; subsequent edits replace the generated grid while Live preview is checked. Clear stops live updates. Panel preview is always visible. Colour editor exposes HEX, RGB, CMYK and HSL together. CMYK preview and Figma output are approximate. Host testing pending; live replacement may create undo entries. Existing PDF describes v0.3.0 and is retained for reference.