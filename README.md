# Blast Game

Ball-Block-Shooter im Browser (eine einzige `index.html`, keine Abhängigkeiten).

## Spielen
- `index.html` im Browser öffnen – oder die Web-Version über GitHub Pages bzw. das ZIP aus den Releases.
- **Zielen:** Finger/Maus auf das Feld drücken und ziehen (nach oben = Richtung, nach unten = Schleuder), loslassen = Schuss.
- Jeder Treffer zieht 1 vom Blockwert ab und gibt 1 Punkt. Nach jeder Runde rutschen die Blöcke eine Reihe nach unten – erreichen sie die rote Linie, ist das Spiel vorbei.
- **Zurück** (`R`) holt alle Bälle sofort zurück, **1×/2×/3×** (`F`) beschleunigt. Lange Runden werden automatisch schneller. `Esc` = Pause.

## Modi
| Modus | Beschreibung |
|---|---|
| Endlos | Klassisch, Bälle über `+1`-Ringe sammeln, Blöcke werden pro Runde stärker und dichter. |
| Ball-Sturm | Jede Runde automatisch +1 Ball, dafür deutlich stärkere Blöcke. |
| Level | 30 Level mit festen Wellen, Fortschritt wird gespeichert. |

Schwierigkeit: **Leicht / Mittel / Schwer** (Blockstärke, Dichte, doppelte Blöcke, Zielhilfe).

## Items
- `+1 / +3 / +5` – zusätzliche Bälle ab der nächsten Runde
- `↔` / `↕` – Laser: trifft alle Blöcke in Reihe/Spalte
- `✲` – lenkt den Ball in zufällige Richtung

## Release
Jeder Push auf den Standard-Branch erzeugt per GitHub Actions automatisch ein Release (`v1.0.<Lauf>`) mit ZIP und deployt die Web-Version auf GitHub Pages.
