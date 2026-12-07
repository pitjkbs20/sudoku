# Sudoku

Ein schlichtes, werbefreies Sudoku als einzelne HTML-Datei.

- Vier Schwierigkeitsstufen (Leicht, Mittel, Schwer, Experte), jedes Rätsel mit genau einer Lösung
- Notizen, Rückgängig, Löschen, Tipps, Fehlerzähler, Timer mit Pause
- Hervorhebung von Zeile, Spalte, Block und gleichen Ziffern
- Statistik pro Stufe: Gespielt, Gewonnen, Siegquote, Bestzeit, Ø Zeit, Serien, perfekte Spiele
- Tastatur: `1–9`, Pfeiltasten, `N` Notizen, `H` Tipp, `Backspace` Löschen, `⌘Z` Rückgängig
- Startbildschirm mit Weiterspielen, Schwierigkeitswahl und Bestzeiten
- Einstellungen: Fehleranzeige, Fehlerlimit (3), Notizen automatisch entfernen, Tipps, Hervorhebungen, verbleibende Anzahl, fertige Zahlen ausblenden, Timer
- Design: System, Hell oder Dunkel

## Spielen

**https://pitjkbs20.github.io/sudoku/**

Auf iPhone/iPad in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Die App startet dann im Vollbild und funktioniert auch offline.

## Speichern und Sync

- Immer: lokal im Browser (`localStorage`).
- Sync über GitHub: Auf das Sync-Feld unten rechts tippen, einen [GitHub-Token mit nur dem Recht „gist“](https://github.com/settings/tokens/new?scopes=gist&description=Sudoku%20Sync) einfügen. Spielstand und Statistik landen in einem geheimen Gist „Sudoku Sync“. Der Token bleibt nur auf dem jeweiligen Gerät.
- Als Claude-Artifact geöffnet, synchronisiert die App stattdessen über den Artifact-Speicher von claude.ai.
