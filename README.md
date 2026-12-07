# Sudoku

Ein schlichtes, werbefreies Sudoku als einzelne HTML-Datei.

- Vier Schwierigkeitsstufen (Leicht, Mittel, Schwer, Experte), jedes Rätsel mit genau einer Lösung
- Notizen, Rückgängig, Löschen, Tipps, Fehlerzähler, Timer mit Pause
- Hervorhebung von Zeile, Spalte, Block und gleichen Ziffern
- Statistik pro Stufe: Gespielt, Gewonnen, Siegquote, Bestzeit, Ø Zeit, Serien, perfekte Spiele
- Tastatur: `1–9`, Pfeiltasten, `N` Notizen, `H` Tipp, `Backspace` Löschen, `⌘Z` Rückgängig
- Hell- und Dunkelmodus

## Speichern und Sync

Als Claude-Artifact veröffentlicht, speichert die App Spielstand und Statistik pro Nutzer im Artifact-Speicher und synchronisiert so zwischen iPhone, iPad und Mac. Lokal geöffnet speichert sie im `localStorage` des Browsers.

## Starten

`index.html` im Browser öffnen.
