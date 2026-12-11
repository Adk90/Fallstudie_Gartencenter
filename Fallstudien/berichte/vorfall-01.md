# Bericht Vorfall 01 – Bewässerung nach Regen

**Datum/Ort:** 20.10.2026, Aussenbereich 1 (A1)

## 1) Beobachtungen und Aussagen der Mitarbeiterin
- Laut Notiz regnete es ca. 17:25–17:45 Uhr in A1.
- Um 17:55 Uhr stand auf mehreren Topfoberflächen Wasser.
- Auf einem privaten Wetterbildschirm wurde ein weiterer Schauer angekündigt.
- Die Anzeige war nicht mit Controller C1 verbunden.
- Um 18:03 Uhr wurde Wasser an den Düsen (D1) in Wurzelnähe gesehen.
- Am folgenden Morgen waren einige geprüfte Töpfe noch auffällig nass.
- Notizaussage: „Wir haben wahrscheinlich zu viel gegossen. Das kostet Wasser und kann den Pflanzen schaden.“

## 2) Protokollauszug Controller C1 (unverändert)
<a id="c1-protokollauszug"></a>
```text
2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN
2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN
```

## 3) Schlussfolgerungen mit Begründung
### Nachgewiesen (durch Belege gestützt)
- C1 hat um 18:00 einen Öffnen-Befehl und um 18:10 einen Schliessen-Befehl an V1 gesendet (Protokollauszug).
- Zwischen den beiden Befehlen fand ein automatischer Lauf statt (Protokollauszug + Beobachtung 18:03 Sprühbild an D1).
- Vor dem Lauf gab es Regen und nasse Topfoberflächen (Mitarbeiterinnen-Notiz).

### Möglich, aber nicht belegt
- „Zu viel gegossen“ ist eine plausible Vermutung, aber nicht gemessen.
- Wassermehrverbrauch ist möglich, aber ohne Mengenmessung nicht nachweisbar.
- Pflanzenschaden ist möglich, aber nicht untersucht und damit nicht belegt.

## 4) Offene Fragen und nicht belegte Vermutungen
- Wie viel Wasser wurde während des Laufs tatsächlich abgegeben?
- Trat der angekündigte weitere Schauer nach 18:00 Uhr tatsächlich ein?
- Wie nass waren die Töpfe im gesamten A1 (statt nur bei einzelnen geprüften Töpfen)?
- Gab es messbare Auswirkungen auf die Pflanzen (z. B. Staunässe-/Schadbildprüfung)?
- Lässt sich aus dem Vorfall eine Anpassung der Steuerlogik ableiten (z. B. Wettereinbindung)?
