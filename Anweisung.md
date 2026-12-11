# Betriebsanleitung A1 (kurz)

Gültig ab: **21.10.2026**  
Grundlage: [ADR-001](./entscheidungen/ADR-001.md)

## Feste automatische Zeiten

| Lauf | Start | Dauer |
|---|---|---|
| Morgenlauf | 06:00 | 10 Minuten |
| Abendlauf | 18:00 | 10 Minuten |

## Wetterregel (C1)

| Situation vor 06:00 / 18:00 | Entscheidung C1 |
|---|---|
| Beobachteter Regen (letzte Stunde) = **Ja, gültig** | Lauf **fällt aus** |
| Schauerprognose (nächste Stunde) = **Ja, gültig** | Lauf **fällt aus** |
| Kein gültiger Regenhinweis | Lauf **wird ausgeführt** |
| Wetterangaben fehlen/ungültig | Lauf **wird ausgeführt** (solange kein gültiger Regenhinweis vorliegt) |

## Anweisung für Mitarbeitende

| Situation vor Ort | Handlung |
|---|---|
| Töpfe wirken trocken | Lauf **manuell per Handtaste starten** |
| Töpfe sind sichtbar nass | Nicht manuell starten, Zustand beobachten, falls Bewässerung läft, diese manuell stoppen.|
| Wetterdaten wirken unplausibel/widersprüchlich | Vor-Ort-Zustand prüfen und bei Bedarf manuell starten |

## Dokumentation (Pflicht)

| Was dokumentieren? | Wo? |
|---|---|
| Manuelle Starts (Uhrzeit, Anlass) | Betriebsjournal |
| Ausfälle/auffällige Beobachtungen | Betriebsjournal |

