# Taschenrechner mit Flappy-Bird-Easter-Egg

Ein Taschenrechner in einer einzigen HTML-Datei, gestaltet im Look eines Smartphone-Rechners. Wer die richtige Rechnung eingibt, startet ein verstecktes Flappy-Bird-Spiel.

Keine Abhängigkeiten, kein Build-Schritt, keine Internetverbindung nötig.

## Schnellstart

1. Repository klonen oder `taschenrechner.html` herunterladen.
2. Die Datei per Doppelklick im Browser öffnen.

```bash
git clone https://github.com/<dein-benutzername>/<dein-repository>.git
cd <dein-repository>
open taschenrechner.html   # macOS; unter Windows: start, unter Linux: xdg-open
```

## Funktionen

- Grundrechenarten `+`, `−`, `×`, `÷` und Prozent
- Punkt-vor-Strich-Rechnung
- Anzeige des Rechenwegs über dem Ergebnis
- Markierung des zuletzt gewählten Operators
- Automatisch kleiner werdende Schrift bei langen Zahlen
- Bedienung per Maus, Touch oder Tastatur
- Eigener Ausdrucks-Parser, es wird kein `eval()` verwendet

## Tastaturbefehle

| Taste | Funktion |
| --- | --- |
| `0`–`9` | Ziffern |
| `,` oder `.` | Dezimaltrennzeichen |
| `+` `-` `*` `/` | Rechenoperatoren (`x` funktioniert ebenfalls für ×) |
| `%` | Prozent |
| `Enter` oder `=` | Ergebnis berechnen |
| `Backspace` | Letztes Zeichen löschen |
| `Esc` oder `Entf` | Alles löschen |

## Easter Egg

> **Spoiler:** Gib `13+26×39` ein und drücke `=`.

Nach kurzer Anzeige des Ergebnisses öffnet sich ein Flappy-Bird-Spiel.

| Aktion | Steuerung |
| --- | --- |
| Flattern | Leertaste, Pfeil nach oben, Klick oder Tippen |
| Neustart nach Game Over | Klick, Tippen oder Leertaste |
| Spiel schließen | `Esc` oder Schaltfläche ✕ |

Der Rekord wird im `localStorage` des Browsers gespeichert.

## Technik

- Reines HTML, CSS und JavaScript in einer Datei
- Spiel auf Basis von `<canvas>` mit eigener Physik und Kollisionserkennung
- Responsives Layout, funktioniert auf Desktop und Smartphone

## Projektstruktur

```text
.
├── taschenrechner.html   # gesamte Anwendung
└── README.md
```

## Lizenz

Lege hier die gewünschte Lizenz fest, zum Beispiel MIT, und füge eine passende `LICENSE`-Datei hinzu.
