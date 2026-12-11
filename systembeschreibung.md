# Systembeschreibung – Bewässerung Aussenbereich (A1)

Dokumentstand: Wetterstand gemäss ADR-001, gültig ab 21. Oktober 2026

## Inhaltsverzeichnis

- [1. Zweck und Geltungsbereich](#zweck)
- [2. Systemübersicht](#systemuebersicht)
- [2.1 Wasserführung](#wasserfuehrung)
- [3. Steuerung und Betriebsarten](#steuerung)
- [3.1 Automatischer Betrieb](#automatik)
- [3.2 Manueller Betrieb](#manuell)
- [3.3 Wetteranbindung](#wetteranbindung)
- [4. Protokollierung und Dokumentation](#protokollierung)
- [4.1 Geräteprotokoll](#geraeteprotokoll)
- [4.2 Papiergebundenes Betriebsjournal](#betriebsjournal)
- [5. Daten und Grenzen](#daten-grenzen)
- [6. Grafische Darstellung (Ablauf)](#grafik-ablauf)
- [7. Grafische Systemübersicht](#grafik-system)
- [8. Berichte](#berichte)

<a id="zweck"></a>
## 1. Zweck und Geltungsbereich

Dieses Dokument beschreibt das Bewässerungssystem des Aussenbereichs (A1) eines Gartencenters.

Im Aussenbereich (A1) befinden sich ungefähr 180 Topfpflanzen. Dabei handelt es sich hauptsächlich um Stauden und junge Sträucher, die tagsüber zum Verkauf präsentiert werden. Die Pflanzen stehen im Freien und sind dadurch Sonne, Wind und Regen ausgesetzt. Aufgrund unterschiedlicher Standorte und Umgebungsbedingungen trocknen einzelne Töpfe schneller aus als andere.

Ziel des Bewässerungssystems ist es, die Pflanzen während der Verkaufspräsentation mit Wasser zu versorgen. Gleichzeitig soll unnötiger Wasserverbrauch vermieden und eine dauerhaft zu hohe Substratfeuchtigkeit verhindert werden.

Die Systembeschreibung umfasst ausschliesslich den Aussenbereich (A1). Andere Verkaufsflächen und deren Bewässerung sind nicht Bestandteil dieses Systems.

<a id="systemuebersicht"></a>
## 2. Systemübersicht

Die Bewässerung erfolgt über einen zentralen Wasseranschluss und eine elektrisch gesteuerte Ventil- und Düsenanlage.

Das System besteht aus folgenden Hauptkomponenten:

| Kennung | Bezeichnung | Funktion |
|---|---|---|
| W1 | Wasseranschluss | Stellt das Wasser für die Bewässerung bereit. |
| V1 | Elektrisches Ventil | Gibt den Wasserfluss frei oder unterbricht ihn. |
| D1 | Düsengruppe | Mehrere bodennah angeordnete Mikrosprühdüsen zur Bewässerung des Substrats. |
| C1 | Controller | Steuert das Ventil anhand des festen Zeitprogramms, der Wetterregel oder manueller Bedienung. |
| M1 | Wetterdienst | Liefert Beobachtungs- und Prognosedaten für die Umgebung von A1. |
| A1 | Aussenbereich | Bewässerungsfläche mit ungefähr 180 Topfpflanzen. |

<a id="wasserfuehrung"></a>
### 2.1 Wasserführung

Der Wasserweg ist für alle beschriebenen Bewässerungsläufe identisch:

**W1 Anschluss → V1 Ventil → D1 Düsen → Substrat der Topfpflanzen**

Das Wasser wird über den Wasseranschluss (W1) bereitgestellt. Der Controller (C1) steuert das elektrisch schaltbare Ventil (V1). Bei geöffnetem Ventil wird Wasser zu den Mikrosprühdüsen der Düsengruppe (D1) geleitet.

Die Düsen sind bodennah angeordnet und richten den Wasserstrahl auf das Substrat in Wurzelnähe. Eine gezielte Benetzung der Pflanzenblätter ist nicht vorgesehen.

<a id="steuerung"></a>
## 3. Steuerung und Betriebsarten

Die Steuerung erfolgt durch den Controller (C1). Dieser unterstützt zwei Betriebsarten:

- Automatischer Betrieb über ein fest hinterlegtes Zeitprogramm, das ab dem 21. Oktober 2026 Wetterangaben berücksichtigt.
- Manueller Betrieb über eine Handtaste am Steuergerät.

<a id="automatik"></a>
### 3.1 Automatischer Betrieb

Der Controller (C1) startet täglich zwei Bewässerungsläufe:

| Startzeit | Laufzeit | Endzeit |
|---|---|---|
| 06:00 Uhr | 10 Minuten | 06:10 Uhr |
| 18:00 Uhr | 10 Minuten | 18:10 Uhr |

Zu Beginn eines Bewässerungslaufs sendet der Controller einen Öffnungsbefehl an das Ventil (V1).

Nach Ablauf von zehn Minuten sendet der Controller einen Schliessbefehl.

Das Zeitprogramm enthält weiterhin die festen geplanten Termine 06:00 und 18:00 Uhr. Ab dem 21. Oktober 2026 prüft C1 bei jedem geplanten Termin die Wetterangaben des Wetterdienstes M1, bevor ein Befehl zum Öffnen von V1 gesendet wird.

Der neue Wetterstand unterscheidet sich klar vom bisherigen Zeitprogramm: Das frühere Programm führte jeden Lauf unabhängig vom Wetter aus. Der neue Stand behält die Termine und die Laufzeit von zehn Minuten bei, kann einen Lauf aber bei gültigen Wetterangaben ausfallen lassen.

Der Entscheidungsumfang enthält keine zusätzlichen automatischen Läufe zwischen 06:00 und 18:00 Uhr.

<a id="manuell"></a>
### 3.2 Manueller Betrieb

Eine verantwortliche Person kann über eine Handtaste am Steuergerät einen zusätzlichen Bewässerungslauf starten und beenden.

Dabei gelten folgende Regeln:

- Der manuelle Lauf wird unabhängig vom automatischen Zeitprogramm ausgelöst.
- Beginn und Ende werden durch die Bedienperson bestimmt.  
*(Dies ist jedoch unklar, allenfalls wird durch Betätigung nur eine Zyklus gestartet und frühzeitig beendet)*
- Ein manueller Lauf verändert oder verschiebt keine der nächsten geplanten automatischen Bewässerungszeiten.
- Anlass und Beobachtung der manuellen Bedienung sollen im papiergebundenen Betriebsjournal festgehalten werden.

<a id="wetteranbindung"></a>
### 3.3 Wetteranbindung

Für A1 kann C1 ab dem 21. Oktober 2026 vom Wetterdienst M1 zwei getrennte Angaben erhalten:

- Beobachtung, ob in der vergangenen Stunde Regen in der Umgebung von A1 gemeldet wurde.
- Prognose, ob für die kommende Stunde ein Schauer vorhergesagt wird.

Die Angaben werden nur für die geplanten Läufe um 06:00 und 18:00 Uhr ausgewertet. Beobachteter Regen und Prognose sind getrennte Datenarten. Sie werden nicht als Messung der Boden- oder Topffeuchtigkeit interpretiert.

Gemäss [ADR-001](./entscheidungen/ADR-001.md) gilt:

- Ist Regen in der vergangenen Stunde gültig beobachtet, fällt der geplante Lauf aus.
- Ist eine positive Schauerprognose gültig, fällt der geplante Lauf aus.
- Enthalten Beobachtung und Prognose keine positive Regenangabe, findet der Lauf statt.
- Fehlt eine Angabe oder ist sie ungültig, wird sie wie nicht verfügbar behandelt. Eine fehlende oder ungültige Angabe verhindert keinen geplanten Lauf, solange keine andere gültige Angabe dagegen spricht.

Damit gilt: Bereits ein gültiger Regenhinweis (Beobachtung oder Prognose) führt zum Ausfall des geplanten Laufs.

Die Wetterangaben ersetzen weder die Prüfung durch Verantwortliche noch die manuelle Bedienung. Mitarbeitende können eingreifen, wenn Daten wiederholt fehlen oder ungültig sind, Werte widersprüchlich wirken oder lokale Pflanzenbeobachtungen den Start oder Ausfall eines Laufs unplausibel machen. Wenn trockene Pflanzen festgestellt werden, kann jederzeit manuell über die Handtaste gestartet werden.

<a id="protokollierung"></a>
## 4. Protokollierung und Dokumentation

Das System verfügt über zwei voneinander getrennte Dokumentationsquellen.

<a id="geraeteprotokoll"></a>
### 4.1 Geräteprotokoll

Der Controller (C1) führt automatisch ein Geräteprotokoll.

Für jeden an das Ventil (V1) gesendeten Schaltbefehl werden folgende Informationen gespeichert:

| Information | Beschreibung |
|---|---|
| Datum | Datum des Schaltbefehls |
| Uhrzeit | Zeitpunkt des Schaltbefehls |
| Betriebsart | Automatischer oder manueller Betrieb |
| Befehl | Öffnen oder Schliessen des Ventils |

Das Geräteprotokoll dokumentiert ausschliesslich die vom Controller gesendeten Befehle.

Es enthält keine Messwerte über die tatsächlich durchgeflossene Wassermenge und keine Rückmeldung über den tatsächlichen Wasseraustritt an den Düsen.

<a id="betriebsjournal"></a>
### 4.2 Papiergebundenes Betriebsjournal

Das Verkaufsteam beziehungsweise die verantwortlichen Personen dokumentieren Pflanzenbeobachtungen und manuelle Eingriffe im papiergebundenen Betriebsjournal.

Mögliche Beobachtungen sind beispielsweise:

- Nasse Topfoberflächen.
- Trockene Erde beziehungsweise Substrat in einzelnen Töpfen.
- Welke Pflanzenteile.
- Staunässe oder Staufeuchte.
- Fehlende oder ausgelöste Bewässerungsläufe.
- Beobachtungen zu Wetterbedingungen (Regen, Hitze, Wind).

Das Team ist vor allem morgens und abends vor Ort, tagsüber aber nicht durchgehend. Die Notizen beruhen auf einzelnen geprüften Töpfen und erlauben ohne weitere Untersuchung keine sichere Aussage über alle Pflanzen in A1.

<a id="daten-grenzen"></a>
## 5. Daten und Grenzen

Das System verarbeitet:
- Schaltbefehle vom Controller C1 an Ventil V1 (Datum, Uhrzeit, Betriebsart, Öffnen/Schliessen)
- Manuelle Einträge im Betriebsjournal (Beobachtungen, manuelle Eingriffe)
- Vom Wetterdienst M1 gelieferte Beobachtungs- und Prognoseangaben für A1

Es fehlen:
- Messung von Wasserfluss/-menge
- Rückmeldung, ob V1/D1 tatsächlich funktionieren
- Messwerte zu Bodenfeuchte und Lufttemperatur
- Eine Messung der Feuchtigkeit einzelner oder aller Töpfe

Darum sind folgende Aussagen nicht sicher möglich:
- Ob ein Befehl technisch korrekt ausgeführt wurde
- Wie viel Wasser tatsächlich ausgebracht wurde
- Ob Laufzeit und Rhythmus dem realen Pflanzenbedarf entsprechen
- Ob C1 den Bedarf einzelner Pflanzen oder Ursachen sichtbarer Veränderungen erkennen kann

<a id="grafik-ablauf"></a>
## 6. Grafische Darstellung (Ablauf)

```mermaid
flowchart TD
    P[Geplanter Lauf 06:00 oder 18:00]
    P --> Q{M1-Daten gueltig?}
    Q -->|Ja| R{Regen beobachtet<br/>oder Schauer prognostiziert?}
    Q -->|Nein| S[Lauf ausfuehren]
    R -->|Ja| T[Lauf ausfallen lassen]
    R -->|Nein| S
    U[Personalpruefung vor Ort] -->|Toepfe trocken| V[Manuell starten per Handtaste]
```

<a id="grafik-system"></a>
## 7. Grafische Systemübersicht

```mermaid
flowchart TD
    C1[C1 Controller] -- Steuerbefehl Oeffnen/Schliessen --> V1[V1 Elektrisches Ventil]
    W1[W1 Wasseranschluss] -- Wasser --> V1
    V1 -- Wasser --> D1[D1 Duesengruppe]
    D1 -- Substratbewaesserung --> A1[A1 ca. 180 Topfpflanzen]

    C1 --> GP[Geraeteprotokoll]
    T[Verantwortliche Person\nHandtaste] --> C1
    T --> BJ[Betriebsjournal]
    M1[Wetterdienst M1] -- Beobachtung und Prognose --> C1
```

<a id="berichte"></a>
## 8. Berichte

- [Bericht Vorfall 01 – Bewässerung nach Regen](./berichte/vorfall-01.md)
- [ADR-001 – Wetterberücksichtigung](./entscheidungen/ADR-001.md)