# Getting started
Illustrator: quit the app, back up the previous extension and copy the Griddie folder into %APPDATA%\Adobe\CEP\extensions. Restart and open Window > Extensions (Legacy) > Griddie. Figma: extract the ZIP, open the desktop app, choose Plugins > Development > Import plugin from manifest and select manifest.json. If Figma requires a generated plugin ID, create a local development plugin and replace its ID in the manifest. Select a top-level frame before running Griddie.

# Your first grid
Open a document, choose the target artboard or frame, select a grid type, adjust margins and spacing, inspect the live preview, then click Generate Grid. Preview does not create artwork. All targets previews the active target only. Clear generated removes tagged v0.3 groups; inspect before clearing. Figma Clear operates on all top-level frames on the current page.

# Layout grids
Columns: vertical cells for editorial layouts. Modular: rows and columns for repeated content. Baseline: horizontal, vertical or cross alignment lines. Use spacing to set the interval. Baseline bold intervals are not implemented.

# Composition grids
Thirds: divisions at one-third and two-thirds. Golden ratio: divisions at 38.2% and 61.8%. Golden spiral: sampled logarithmic curve for visual flow. Diagonal: corner-to-corner lines. Cross: centre axes. Rabatment: square boundary within a rectangle; double uses both ends. Square regions are rejected.

# Geometric grids
Isometric: rotated triangular lattice for pseudo-3D construction. Triangular: equilateral cells. Hexagonal: honeycomb cells. Pentagon: repeated regular pentagons with gaps. Radial: rays from centre; adjust divisions. Concentric: circles approximated by polygons; adjust spacing. Geometry is bounded by margins, but strokes may extend slightly.

# Appearance and presets
Choose strokes, filled cells or both. Open paths remain strokes. Illustrator also offers native guides; Figma produces editable vectors. Enter HEX #RRGGBB, RGB 0–255, CMYK 0–100 or HSL hue 0–360 and percentages 0–100, separated by commas. Both fields use the selected format. Figma CMYK is an approximate RGB conversion. Save and delete named presets locally.

# Troubleshooting and safety
If margins exceed the target, reduce them. If too many elements are generated, increase spacing. If Figma cannot find a target, select a top-level frame. Back up artwork before testing. Undo is available through the host. No accounts, analytics or network APIs are required. Both builds are development betas; host testing is pending. The Figma build is a port, not a verified published plugin.
## v0.3.1 beta
Geometry replaces Composition. Click Generate once to activate live canvas updates; subsequent edits replace the generated grid while Live preview is checked. Clear stops live updates. Panel preview is always visible. Colour editor exposes HEX, RGB, CMYK and HSL together. CMYK preview and Figma output are approximate. Host testing pending; live replacement may create undo entries. Existing PDF describes v0.3.0 and is retained for reference.