# Installation and rollback

## Adobe Illustrator on Windows
1. Quit Illustrator.
2. Copy your existing CEP extension folder to a backup location.
3. Extract the appropriate Windows Griddie beta ZIP.
4. Copy the contained `Griddie` directory to `%APPDATA%\Adobe\CEP\extensions`.
5. Restart Illustrator and choose Window → Extensions (Legacy) → Griddie.
6. Unsigned beta packages may require Adobe CEP developer configuration. Do not silently change system settings.
7. Test on a new throwaway document before opening client work.

## Figma development plugin
1. Extract the Figma beta ZIP.
2. In Figma desktop, open Plugins → Development → Import plugin from manifest.
3. Choose the `manifest.json` from the extracted plugin directory.
4. If required, generate a valid local development plugin ID and update the manifest.
5. Select a top-level frame and launch Griddie.

## Rollback
Quit the host application, restore the backed-up extension/plugin directory and relaunch. Keep a copy of your design document before testing any beta.
