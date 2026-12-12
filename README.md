# Leads Browser Extension

Eine schlanke Browser-Erweiterung auf Basis von Vanilla JavaScript, HTML und CSS, mit der sich relevante URLs direkt aus dem aktiven Tab oder über ein Eingabefeld speichern und verwalten lassen.

## Funktionen
- Manuelles Speichern von URLs über ein Eingabefeld
- Direktes Speichern der URL des aktuell geöffneten Browser-Tabs (`chrome.tabs.query`)
- Persistente Speicherung im Browser (`localStorage`)
- Übersichtliche Linkliste mit Öffnen in neuem Tab und komplettem Zurücksetzen per Doppelklick

## Tech Stack
- Vanilla JavaScript (ES6+), HTML5, CSS3
- Chrome Extensions API (`manifest.json`), Vite

## Lokale Nutzung (Chromium-basierte Browser)
1. Repository klonen oder herunterladen.
2. In Chrome / Edge `chrome://extensions` öffnen und den **Entwicklermodus** aktivieren.
3. Über **„Entpackte Erweiterung laden“** den Projektordner auswählen.

## Kontext
Entstanden im Rahmen meiner Weiterbildung über den Scrimba Fullstack-Kurs zur Vertiefung von DOM-Manipulation, Browser-APIs und sauberem Vanilla JavaScript.
