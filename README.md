# ImageFull — Obsidian Plugin

Klick auf ein eingebettetes Bild → Vollansicht. Zwei-Finger-Geste zum Zoomen. Klick schließt.

## Features

- **Doppelklick / Doppeltipp auf Bild** (in Lese- oder Live-Preview-Modus) öffnet Vollbild-Overlay
- **Zwei-Finger-Pinch** (Touch + Trackpad) zoomt stufenlos bis 10×
- **Zwei-Finger-Drag** verschiebt den Bildausschnitt (Pan)
- **Doppelklick / Doppeltipp** auf das Overlay schließt die Ansicht
- **Mausrad / Scroll** zoomt am Desktop zusätzlich
- **Drag im gezoomten Zustand** verschiebt den Ausschnitt
- `ESC` schließt · `0` setzt Zoom zurück
- Funktioniert auf Desktop, iPad und Mobile

## Installation (manuell)

1. Kopiere den Ordner `plugin-imagefull` nach:
   `<Vault>/.obsidian/plugins/imagefull/`
2. Stelle sicher, dass diese Dateien dort liegen:
   - `manifest.json`
   - `main.js`
   - `styles.css`
3. Obsidian → Einstellungen → Community-Plugins → ImageFull aktivieren

## Entwicklung

Das Plugin ist als reines `main.js` ausgeliefert und benötigt keinen Build-Schritt.
Änderungen an `main.js` / `styles.css` wirksam über: *Community-Plugins → Reload*.
