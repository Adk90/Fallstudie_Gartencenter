# Dokumentation Bewässerung Aussenbereich (A1)

## Zweck und Zielgruppe
Diese Dokumentation richtet sich an Verkaufsteam, Verantwortliche vor Ort und die Geschäftsleitung.  
Sie beschreibt den dokumentierten Stand der Bewässerung im Aussenbereich (A1) als gemeinsame Arbeits- und Prüfgrundlage.

## Dokumentierter Stand
Dokumentierter Stand: **Wetterstand gemäss ADR-001, gültig ab 21. Oktober 2026**.
Abgedeckt ist der Aussenbereich A1 mit den Komponenten Wasseranschluss, Ventil, Düsen und Controller. Die festen Termine 06:00 und 18:00 Uhr bleiben erhalten und werden ab dem angegebenen Datum durch die Wetterregel ergänzt.

## Einstieg / Leseweg
1. Diese README für Überblick und Zweck lesen.  
2. Danach die technische Detailbeschreibung öffnen: [systembeschreibung.md](./systembeschreibung.md)
3. Den Architekturentscheid lesen: [ADR-001 – Wetterberücksichtigung](./entscheidungen/ADR-001.md)
4. Betriebsanleitung für Mitarbeitende: [Anweisung.md](./Anweisung.md)
5. Vorfallbericht öffnen: [berichte/vorfall-01.md](./berichte/vorfall-01.md)
6. Direkter Sprung zum Protokollauszug im Bericht: [C1-Protokollauszug](./berichte/vorfall-01.md#c1-protokollauszug)

## Was in der Systembeschreibung steht
In der [systembeschreibung.md](./systembeschreibung.md) sind die technischen Inhalte dokumentiert:
- Zweck und Abgrenzung des Bereichs A1
- Komponenten, Kennungen und Wasserweg (W1 → V1 → D1)
- Steuerung (festes Zeitprogramm 06:00/18:00 je 10 Minuten, wetterbasierte Entscheidung ab 21. Oktober 2026, manuell per Handtaste)
- Wetteranbindung an M1 mit Beobachtung und Prognose
- Protokollierung (Geräteprotokoll vs. Betriebsjournal)
- Datenbasis, fehlende Messwerte und Systemgrenzen
- Grafiken für Ablauf und Systemübersicht

## Lokal lesen und bearbeiten
- Ordner in VS Code öffnen: `MarkDown/Fallstudie`
- Datei anklicken (`README.md` oder `systembeschreibung.md`)
- Vorschau öffnen:
  - **Windows:** `Strg+Shift+V` (Vorschau) oder `Strg+K` dann `V` (Vorschau neben Code)

## Weitere Dokumente
- [Betriebsanleitung A1 (kurz)](./Anweisung.md)
- [Bericht Vorfall 01 – Bewässerung nach Regen](./berichte/vorfall-01.md)
- [ADR-001 – Wetterberücksichtigung](./entscheidungen/ADR-001.md)
