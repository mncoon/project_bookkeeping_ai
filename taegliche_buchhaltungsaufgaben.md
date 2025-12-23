# Tägliche Buchhaltungsaufgaben - Deutsche Finanzbuchhaltung

**Zielgruppe:** Mittelständische Unternehmen (KMU) nach HGB
**Kontenrahmen:** SKR03 (Prozessgliederungsprinzip) / SKR04 (Abschlussgliederungsprinzip)
**Rechtsgrundlagen:** HGB, AO, UStG, GoBD
**Software-Kontext:** Odoo V19 Automatisierung

---

## 1. Tägliche Buchführungsaufgaben (Daily Accounting Tasks)

### 1.1 Morgendliche Routinen

#### Posteingang prüfen und sortieren
- Eingangsrechnungen nach Fälligkeit sortieren
- Skontofristen identifizieren (häufig 14 Tage, z.B. "14 Tage 3% Skonto")
- Dringliche Zahlungen markieren
- Mahnungen und Vollstreckungsbescheide priorisieren

#### Bankbewegungen sichten
- Kontoauszüge abrufen (elektronisch über EBICS, HBCI oder MT940-Format)
- Zahlungseingänge identifizieren
- Lastschriftrückgaben prüfen
- Unklare Buchungen markieren

#### E-Mail-Postfach kontrollieren
- XRechnungen (elektronische Rechnungen nach EU-Standard) herunterladen
- ZUGFeRD-Dokumente verarbeiten
- Zahlungsavisierungen erfassen
- Rückfragen zu Rechnungen bearbeiten

### 1.2 Systemprüfungen

#### GoBD-konforme Datenablage überprüfen
- Dokumenten-Management-System (DMS) auf Vollständigkeit prüfen
- Revisionssichere Archivierung sicherstellen
- Versionskontrolle bei geänderten Dokumenten
- Zeitstempel und Unveränderbarkeit gewährleisten

#### Datensicherung bestätigen
- Backup-Status kontrollieren
- Datensicherung nach GoBD-Anforderungen verifizieren
- Cloud-Synchronisation überprüfen (falls zutreffend)

---

## 2. Belegverarbeitung (Document Processing)

### 2.1 Eingangsbelegsortierung

#### Dokumentenklassifizierung
Nach GoBD müssen alle Belege folgende Kriterien erfüllen:
- **Vollständigkeit**: Name/Anschrift des leistenden Unternehmers, Steuernummer/USt-IdNr
- **Richtigkeit**: Korrekte Rechnungsdaten gemäß § 14 UStG
- **Zeitgerechtheit**: Buchung innerhalb angemessener Frist
- **Ordnung**: Systematische und nachvollziehbare Ablage
- **Unveränderbarkeit**: Revisionssichere Aufbewahrung

**Belegarten:**
1. Eingangsrechnungen (§ 14 UStG konform)
2. Ausgangsrechnungen (Kopien/Doppel)
3. Bankauszüge
4. Kassenbelege (mit Einzelaufzeichnung bei Bargeld)
5. Eigenbelege (bei fehlenden Fremdbelegen)
6. Lohnabrechnungen
7. Verträge und Vereinbarungen
8. Kontoauszüge
9. Steuerunterlagen

### 2.2 Belegprüfung - Formelle Anforderungen

#### Pflichtangaben Eingangsrechnung (§ 14 Abs. 4 UStG)
- [ ] Vollständiger Name und Anschrift des leistenden Unternehmers
- [ ] Vollständiger Name und Anschrift des Leistungsempfängers
- [ ] Steuernummer oder USt-IdNr des Leistenden
- [ ] Ausstellungsdatum
- [ ] Fortlaufende Rechnungsnummer (einmalig)
- [ ] Menge und Art (handelsübliche Bezeichnung) der Leistung
- [ ] Zeitpunkt der Lieferung/Leistung
- [ ] Entgelt nach Steuersätzen aufgeschlüsselt
- [ ] Anzuwendender Steuersatz und Steuerbetrag
- [ ] Bei Steuerbefreiung: Hinweis auf Befreiungsgrund
- [ ] Bei Reverse-Charge: "Steuerschuldnerschaft des Leistungsempfängers"
- [ ] Bei Kleinbetragsrechnung (bis 250 EUR): vereinfachte Angaben nach § 33 UStDV

#### Materielle Belegprüfung
- Sachliche Richtigkeit (fachliche Prüfung)
- Rechnerische Richtigkeit (Summen, USt-Berechnung)
- Genehmigung nach Unterschriftsberechtigung
- Kontierung/Buchungsvorschlag
- Budgetprüfung bei Kostenstellen

### 2.3 Belegscannen und Archivierung

#### Digitalisierung (GoBD-konform)
- Scanauflösung: mindestens 150-300 dpi (bei Microfilm-Ersetzung)
- Farbtiefe: mindestens 256 Graustufen oder Farbe
- Format: PDF/A (für Langzeitarchivierung empfohlen)
- OCR-Texterkennung für Volltextsuche
- Metadaten erfassen: Datum, Lieferant, Betrag, Belegnummer

#### Aufbewahrungsfristen
- **10 Jahre** (§ 147 Abs. 3 AO): Bücher, Inventare, Jahresabschlüsse, Lageberichte, Eröffnungsbilanz, Buchungsbelege
- **6 Jahre** (§ 147 Abs. 4 AO): Empfangene Handels-/Geschäftsbriefe, Wiedergaben versandter Dokumente, Sonstige Unterlagen
- **Beginn der Frist**: Ende des Kalenderjahres der letzten Eintragung/Entstehung

#### Ordnungssysteme
- Chronologische Ablage mit Journalnummer
- Kreditorennummer/Debitorennummer
- Belegkreise (ER-Eingangsrechnung, AR-Ausgangsrechnung, BA-Bankbeleg, KA-Kassenbeleg)
- DMS-Kategorisierung mit Schlagworten

---

## 3. Bankabstimmung (Bank Reconciliation)

### 3.1 Tägliche Kontoauszugsverarbeitung

#### Kontoauszüge importieren
- **Elektronische Formate**: MT940 (SWIFT), CAMT.053 (ISO 20022), CSV
- **EBICS-Abruf**: Automatischer Abruf über EBICS-Schnittstelle
- **Manuelle Erfassung**: Bei Fehlen elektronischer Schnittstellen

#### Automatisches Matching
- Zahlungseingänge mit offenen Forderungen abgleichen (OP-Ausgleich)
- Verwendungszweck-Parsing für Rechnungsnummern
- Debitorenzuordnung über Kontonummer/IBAN
- Toleranzgrenzen für Differenzen (z.B. +/- 5 EUR für Rundungsdifferenzen)

#### Manuelle Zuordnung
- Unklare Zahlungseingänge identifizieren
- Rückfragen bei Debitor/Kreditor stellen
- Sammelüberweisungen aufteilen
- Zahlungen mit Abzügen (Skonto, Mängelrüge) verarbeiten

### 3.2 Buchungssätze Bankbewegungen

#### Zahlungseingang von Kunde (mit Skonto)

**SKR03:**
```
Soll 1200 Bank                      9.700,00 EUR
Soll 8736 Skonto Forderungen          291,00 EUR (netto)
Soll 1576 Abziehbare VSt 19%           55,29 EUR (auf Skonto)
  Haben 1400 Forderungen LuL        10.046,29 EUR

Erläuterung: Rechnungsbetrag brutto 10.046,29 EUR,
3% Skonto = 300 EUR brutto (291 EUR netto + 55,29 EUR USt)
```

**SKR04:**
```
Soll 1800 Bank                      9.700,00 EUR
Soll 5736 Skonto Forderungen          291,00 EUR (netto)
Soll 1406 Abziehbare VSt 19%           55,29 EUR (auf Skonto)
  Haben 1200 Forderungen LuL        10.046,29 EUR

Erläuterung: Rechnungsbetrag brutto 10.046,29 EUR,
3% Skonto = 300 EUR brutto (291 EUR netto + 55,29 EUR USt)
```

#### Lastschriftrückgabe

**SKR03:**
```
Soll 1400 Forderungen LuL           1.190,00 EUR
Soll 1800 Sonstige Vermögensgegenstände  15,00 EUR (Bankgebühr)
Soll 1576 Abziehbare VSt 19%            2,85 EUR
  Haben 1200 Bank                   1.207,85 EUR

Hinweis: Forderung lebt wieder auf, ggf. Mahnung auslösen
```

**SKR04:**
```
Soll 1200 Forderungen LuL           1.190,00 EUR
Soll 1440 Sonstige Vermögensgegenstände  15,00 EUR (Bankgebühr)
Soll 1406 Abziehbare VSt 19%            2,85 EUR
  Haben 1800 Bank                   1.207,85 EUR

Hinweis: Forderung lebt wieder auf, ggf. Mahnung auslösen
```

#### Bankgebühren

**SKR03:**
```
Soll 4910 Zinsaufwendungen             25,00 EUR
Soll 1576 Abziehbare VSt 19%            4,75 EUR
  Haben 1200 Bank                      29,75 EUR
```

**SKR04:**
```
Soll 7320 Zinsaufwendungen             25,00 EUR
Soll 1406 Abziehbare VSt 19%            4,75 EUR
  Haben 1800 Bank                      29,75 EUR
```

### 3.3 Tägliche Liquiditätsübersicht

#### Cash-Position ermitteln
- Verfügbare Kontostände aller Bankkonten
- Offene Forderungen (OP-Liste Debitoren)
- Offene Verbindlichkeiten (OP-Liste Kreditoren)
- Fällige Zahlungen der nächsten 7/14/30 Tage
- Liquiditätsreserve berechnen

#### Treasury-Meldung
- Tagessaldo an Geschäftsführung/Treasury
- Liquiditätsengpässe frühzeitig melden
- Kontokorrentkreditausnutzung überwachen
- Termingelder und Festgelder beachten

---

## 4. Rechnungsbearbeitung - Eingang und Ausgang

### 4.1 Eingangsrechnungen (Accounts Payable)

#### Workflow-Schritte
1. **Rechnungseingang erfassen**
   - Eingangsdatum/Posteingang dokumentieren
   - Laufende interne Belegnummer vergeben
   - Digitalisierung und DMS-Upload

2. **Formelle Prüfung**
   - Pflichtangaben nach § 14 UStG prüfen (siehe 2.2)
   - Rechnungsnummer auf Eindeutigkeit prüfen
   - Lieferdatum/Leistungszeitraum verifizieren

3. **Sachliche Prüfung**
   - Bestellung/Vertrag hinterlegen
   - Leistung empfangen/abgenommen bestätigen
   - Mengen und Preise abgleichen
   - Qualitätsmängel dokumentieren

4. **Rechnerische Prüfung**
   - Summenbildung kontrollieren
   - USt-Berechnung nachrechnen (Netto × 19%/7%)
   - Skontofähiger Betrag ermitteln

5. **Freigabe**
   - Genehmigung durch berechtigte Person
   - Bei Abweichungen: Klärung mit Lieferant/Besteller
   - Unterschriftenstempel/digitale Signatur

6. **Kontierung**
   - Sachkonto gemäß Kontenrahmen (SKR03/04)
   - Kostenstelle/Kostenträger zuordnen
   - Mehrwertsteuerschlüssel setzen
   - Zahlungsbedingungen erfassen

7. **Buchung**
   - Im System erfassen (Odoo)
   - OP (Offener Posten) anlegen
   - Fälligkeit und Skontofrist hinterlegen
   - Workflow-Dokumentation abschließen

#### Buchungssätze Eingangsrechnungen

**Wareneinkauf mit Vorsteuer 19%**

SKR03:
```
Soll 3400 Wareneingang                5.000,00 EUR
Soll 1576 Abziehbare VSt 19%            950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.950,00 EUR

Zahlungsbedingungen: 30 Tage netto, 14 Tage 3% Skonto
```

SKR04:
```
Soll 5400 Wareneingang                5.000,00 EUR
Soll 1406 Abziehbare VSt 19%            950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.950,00 EUR

Zahlungsbedingungen: 30 Tage netto, 14 Tage 3% Skonto
```

**Eingangsrechnung mit reduziertem Steuersatz 7% (z.B. Lebensmittel, Bücher)**

SKR03:
```
Soll 3800 Wareneingang 7% USt         2.000,00 EUR
Soll 1571 Abziehbare VSt 7%             140,00 EUR
  Haben 1600 Verbindlichkeiten LuL    2.140,00 EUR
```

SKR04:
```
Soll 5800 Wareneingang 7% USt         2.000,00 EUR
Soll 1401 Abziehbare VSt 7%             140,00 EUR
  Haben 1600 Verbindlichkeiten LuL    2.140,00 EUR
```

**Dienstleistung (z.B. Beratung, Marketing)**

SKR03:
```
Soll 4780 Fremdleistungen             3.500,00 EUR
Soll 1576 Abziehbare VSt 19%            665,00 EUR
  Haben 1600 Verbindlichkeiten LuL    4.165,00 EUR
```

SKR04:
```
Soll 6300 Fremdleistungen             3.500,00 EUR
Soll 1406 Abziehbare VSt 19%            665,00 EUR
  Haben 1600 Verbindlichkeiten LuL    4.165,00 EUR
```

**Reverse-Charge (§ 13b UStG) - ausländischer Dienstleister innerhalb EU**

SKR03:
```
Soll 4790 Fremdleistungen §13b        5.000,00 EUR
Soll 1574 Abziehbare VSt 19% §13b       950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.000,00 EUR (netto!)
  Haben 1774 USt aus ig Erwerb 19%      950,00 EUR

Wichtig: Keine USt auf Rechnung, Steuerschuld geht auf Leistungsempfänger über
```

SKR04:
```
Soll 6310 Fremdleistungen §13b        5.000,00 EUR
Soll 1404 Abziehbare VSt 19% §13b       950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.000,00 EUR (netto!)
  Haben 1774 USt aus ig Erwerb 19%      950,00 EUR

Wichtig: Keine USt auf Rechnung, Steuerschuld geht auf Leistungsempfänger über
```

**Innergemeinschaftlicher Erwerb (Warenlieferung aus EU-Ausland)**

SKR03:
```
Soll 3425 Innergemeinschaftlicher Erwerb  10.000,00 EUR
Soll 1574 Abziehbare VSt 19% §13b          1.900,00 EUR
  Haben 1600 Verbindlichkeiten LuL        10.000,00 EUR (netto!)
  Haben 1774 USt aus ig Erwerb 19%         1.900,00 EUR

Voraussetzung: USt-IdNr-Prüfung beider Parteien, Zusammenfassende Meldung (ZM)
```

SKR04:
```
Soll 5425 Innergemeinschaftlicher Erwerb  10.000,00 EUR
Soll 1404 Abziehbare VSt 19% §13b          1.900,00 EUR
  Haben 1600 Verbindlichkeiten LuL        10.000,00 EUR (netto!)
  Haben 1774 USt aus ig Erwerb 19%         1.900,00 EUR

Voraussetzung: USt-IdNr-Prüfung beider Parteien, Zusammenfassende Meldung (ZM)
```

**Kleinunternehmer (§ 19 UStG) - keine Vorsteuer abziehbar**

SKR03:
```
Soll 4920 Sonstige Kosten               500,00 EUR
  Haben 1600 Verbindlichkeiten LuL      500,00 EUR

Hinweis: Rechnung ohne USt, Kleinunternehmerhinweis nach § 19 UStG erforderlich
```

SKR04:
```
Soll 6820 Sonstige Kosten               500,00 EUR
  Haben 1600 Verbindlichkeiten LuL      500,00 EUR

Hinweis: Rechnung ohne USt, Kleinunternehmerhinweis nach § 19 UStG erforderlich
```

#### Sonderfälle Eingangsrechnungen

**Anzahlungsrechnung (Abschlagsrechnung)**

SKR03:
```
Bei Erhalt der Anzahlungsrechnung:
Soll 1520 Geleistete Anzahlungen       5.950,00 EUR (brutto)
Soll 1576 Abziehbare VSt 19%             950,00 EUR (aus Anzahlung)
  Haben 1200 Bank                      5.950,00 EUR
  Haben 1575 Erhaltene Anzahlungen 19% 950,00 EUR (Vorsteuer gebucht)

Bei Schlussrechnung (Gesamtbetrag 11.900 EUR brutto):
Soll 3400 Wareneingang                10.000,00 EUR
Soll 1576 Abziehbare VSt 19%           1.900,00 EUR (gesamt)
  Haben 1600 Verbindlichkeiten LuL    11.900,00 EUR

Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
Soll 1575 Erhaltene Anzahlungen 19%      950,00 EUR
  Haben 1520 Geleistete Anzahlungen    5.950,00 EUR
  Haben 1576 Abziehbare VSt 19%          950,00 EUR (Korrektur)

Restzahlung: 11.900 - 5.950 = 5.950 EUR
```

SKR04:
```
Bei Erhalt der Anzahlungsrechnung:
Soll 1520 Geleistete Anzahlungen       5.950,00 EUR (brutto)
Soll 1406 Abziehbare VSt 19%             950,00 EUR (aus Anzahlung)
  Haben 1800 Bank                      5.950,00 EUR
  Haben 1408 Erhaltene Anzahlungen 19% 950,00 EUR (Vorsteuer gebucht)

Bei Schlussrechnung (Gesamtbetrag 11.900 EUR brutto):
Soll 5400 Wareneingang                10.000,00 EUR
Soll 1406 Abziehbare VSt 19%           1.900,00 EUR (gesamt)
  Haben 1600 Verbindlichkeiten LuL    11.900,00 EUR

Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
Soll 1408 Erhaltene Anzahlungen 19%      950,00 EUR
  Haben 1520 Geleistete Anzahlungen    5.950,00 EUR
  Haben 1406 Abziehbare VSt 19%          950,00 EUR (Korrektur)

Restzahlung: 11.900 - 5.950 = 5.950 EUR
```

**Gutschrift (vom Lieferanten ausgestellt) nach § 14 Abs. 2 UStG**

SKR03:
```
Identisch zu normaler Eingangsrechnung, nur formell vom Empfänger ausgestellt:
Soll 3400 Wareneingang                5.000,00 EUR
Soll 1576 Abziehbare VSt 19%            950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.950,00 EUR

Wichtig: Gutschrift ≠ Stornorechnung/Rechnungskorrektur
```

SKR04:
```
Identisch zu normaler Eingangsrechnung, nur formell vom Empfänger ausgestellt:
Soll 5400 Wareneingang                5.000,00 EUR
Soll 1406 Abziehbare VSt 19%            950,00 EUR
  Haben 1600 Verbindlichkeiten LuL    5.950,00 EUR

Wichtig: Gutschrift ≠ Stornorechnung/Rechnungskorrektur
```

### 4.2 Ausgangsrechnungen (Accounts Receivable)

#### Rechnungsstellungsprozess

1. **Rechnungsgrundlage prüfen**
   - Lieferschein/Leistungsnachweis vorhanden
   - Kundenauftrag/Vertrag hinterlegt
   - Preise und Konditionen bestätigt
   - Lieferdatum/Leistungszeitraum dokumentiert

2. **Rechnungserstellung**
   - Fortlaufende Rechnungsnummer (§ 14 Abs. 4 Nr. 4 UStG)
   - Alle Pflichtangaben nach § 14 UStG
   - Korrekte USt-Berechnung
   - Zahlungsbedingungen (Fälligkeit, Skonto)
   - Bankverbindung (IBAN, BIC)
   - Bei B2B in EU: USt-IdNr-Angabe

3. **Rechnungsversand**
   - Elektronisch: XRechnung, ZUGFeRD, PDF (mit Kundenzustimmung)
   - Papierform: Postalisch
   - E-Mail: Mit qualifizierter Signatur oder einfacher Form (bei Zustimmung)
   - Kopie ins DMS archivieren

4. **Buchung Ausgangsrechnung**
   - OP (Offener Posten) anlegen
   - Debitorenkonto buchen
   - Erlöskonto nach Art der Leistung
   - Fälligkeit überwachen

#### Buchungssätze Ausgangsrechnungen

**Warenverkauf 19% USt**

SKR03:
```
Soll 1400 Forderungen LuL              11.900,00 EUR
  Haben 8400 Erlöse 19% USt            10.000,00 EUR
  Haben 1776 Umsatzsteuer 19%           1.900,00 EUR

Zahlungsziel: 30 Tage, 14 Tage 3% Skonto
```

SKR04:
```
Soll 1200 Forderungen LuL              11.900,00 EUR
  Haben 4400 Erlöse 19% USt            10.000,00 EUR
  Haben 1776 Umsatzsteuer 19%           1.900,00 EUR

Zahlungsziel: 30 Tage, 14 Tage 3% Skonto
```

**Dienstleistung 19% USt**

SKR03:
```
Soll 1400 Forderungen LuL               5.950,00 EUR
  Haben 8500 Erlöse Dienstleistungen    5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%             950,00 EUR
```

SKR04:
```
Soll 1200 Forderungen LuL               5.950,00 EUR
  Haben 4800 Erlöse Dienstleistungen    5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%             950,00 EUR
```

**Verkauf mit reduziertem Steuersatz 7%**

SKR03:
```
Soll 1400 Forderungen LuL               2.140,00 EUR
  Haben 8300 Erlöse 7% USt              2.000,00 EUR
  Haben 1771 Umsatzsteuer 7%              140,00 EUR
```

SKR04:
```
Soll 1200 Forderungen LuL               2.140,00 EUR
  Haben 4300 Erlöse 7% USt              2.000,00 EUR
  Haben 1771 Umsatzsteuer 7%              140,00 EUR
```

**Innergemeinschaftliche Lieferung (steuerfreier Export in EU)**

SKR03:
```
Soll 1400 Forderungen LuL              10.000,00 EUR (netto)
  Haben 8338 Erl. ig Lieferungen §4 Nr.1b UStG  10.000,00 EUR

Voraussetzungen (§ 6a UStG):
- Gültige USt-IdNr des Abnehmers (bestätigt über BZSt)
- Warenversendung nachweisen (Frachtbrief, Lieferschein)
- Zusammenfassende Meldung (ZM) abgeben
- Gelangensbestätigung einholen (Belegnachweis oder Buchmäßiger Nachweis)
```

SKR04:
```
Soll 1200 Forderungen LuL              10.000,00 EUR (netto)
  Haben 4338 Erl. ig Lieferungen §4 Nr.1b UStG  10.000,00 EUR

Voraussetzungen (§ 6a UStG):
- Gültige USt-IdNr des Abnehmers (bestätigt über BZSt)
- Warenversendung nachweisen (Frachtbrief, Lieferschein)
- Zusammenfassende Meldung (ZM) abgeben
- Gelangensbestätigung einholen (Belegnachweis oder Buchmäßiger Nachweis)
```

**Export Drittland (außerhalb EU, z.B. Schweiz, USA)**

SKR03:
```
Soll 1400 Forderungen LuL              10.000,00 EUR (netto)
  Haben 8336 Erl. Ausfuhrlieferungen §4 Nr.1a UStG  10.000,00 EUR

Voraussetzungen (§ 4 Nr. 1a UStG, § 6 UStG):
- Ausfuhrnachweis (Ausfuhranmeldung, elektronischer Ausfuhrbeleg)
- Gelangensbestätigung Drittland
- Zollpapiere aufbewahren (10 Jahre)
```

SKR04:
```
Soll 1200 Forderungen LuL              10.000,00 EUR (netto)
  Haben 4336 Erl. Ausfuhrlieferungen §4 Nr.1a UStG  10.000,00 EUR

Voraussetzungen (§ 4 Nr. 1a UStG, § 6 UStG):
- Ausfuhrnachweis (Ausfuhranmeldung, elektronischer Ausfuhrbeleg)
- Gelangensbestätigung Drittland
- Zollpapiere aufbewahren (10 Jahre)
```

**Reverse-Charge Dienstleistung an EU-Geschäftskunden (§ 3a Abs. 2 UStG)**

SKR03:
```
Soll 1400 Forderungen LuL               5.000,00 EUR (netto)
  Haben 8339 Erl. sonst. Leistungen §3a UStG  5.000,00 EUR

Hinweis auf Rechnung: "Steuerschuldnerschaft des Leistungsempfängers"
USt-IdNr prüfen, Zusammenfassende Meldung abgeben
```

SKR04:
```
Soll 1200 Forderungen LuL               5.000,00 EUR (netto)
  Haben 4339 Erl. sonst. Leistungen §3a UStG  5.000,00 EUR

Hinweis auf Rechnung: "Steuerschuldnerschaft des Leistungsempfängers"
USt-IdNr prüfen, Zusammenfassende Meldung abgeben
```

**Anzahlungsrechnung (Abschlag)**

SKR03:
```
Soll 1400 Forderungen LuL               5.950,00 EUR
  Haben 8508 Erlöse aus Anzahlungen     5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%             950,00 EUR

Bei Schlussrechnung Verrechnung (siehe Eingangsrechnung analog)
```

SKR04:
```
Soll 1200 Forderungen LuL               5.950,00 EUR
  Haben 4508 Erlöse aus Anzahlungen     5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%             950,00 EUR

Bei Schlussrechnung Verrechnung (siehe Eingangsrechnung analog)
```

#### Rechnungsnummerierung (§ 14 Abs. 4 Nr. 4 UStG)

**Anforderungen:**
- Fortlaufend (nicht notwendigerweise lückenlos)
- Einmalig (keine Doppelvergabe)
- Ein oder mehrere Nummernkreise zulässig
- Systeme: z.B. "2025-0001", "RE-KD-0001", "2025/01/0001"

**Best Practice:**
```
Format: JJJJ-NNNN (z.B. 2025-0001)
- Jahr vierstellig
- Laufende Nummer vierstellig mit führenden Nullen
- Jährlicher Neustart möglich
- Separater Nummernkreis für Stornorechnungen/Gutschriften möglich (nicht zwingend)
```

### 4.3 Mahnwesen (Dunning Management)

#### Mahnstufenablauf (Empfehlung)

**Zahlungserinnerung (optional, keine echte Mahnstufe)**
- Zeitpunkt: 5-7 Tage nach Fälligkeit
- Ton: Freundlich, möglicherweise Zahlungsübergang verpasst
- Gebühr: Keine
- Rechtswirkung: Keine

**1. Mahnung**
- Zeitpunkt: 10-14 Tage nach Fälligkeit
- Ton: Bestimmt, aber sachlich
- Gebühr: Keine oder 5-10 EUR Mahngebühr (umstritten ohne Vereinbarung)
- Rechtswirkung: Beginn der Verzugszinsen (§ 288 BGB)

**2. Mahnung**
- Zeitpunkt: 10-14 Tage nach 1. Mahnung
- Ton: Ernst, rechtliche Schritte ankündigen
- Gebühr: 5-15 EUR Mahngebühr (wenn vereinbart)
- Rechtswirkung: Verzugszinsen laufen weiter

**3. Mahnung / Letzte Mahnung**
- Zeitpunkt: 10-14 Tage nach 2. Mahnung
- Ton: Ultimatum, Fristsetzung (z.B. 7 Tage)
- Gebühr: 10-20 EUR Mahngebühr
- Rechtswirkung: Vorbereitung Inkasso/gerichtliches Mahnverfahren

**Verzugszinsen (§ 288 BGB):**
- B2B: Basiszinssatz + 9 Prozentpunkte (derzeit ca. 12-13% p.a.)
- B2C: Basiszinssatz + 5 Prozentpunkte (derzeit ca. 8-9% p.a.)
- Basiszinssatz wird halbjährlich von der Bundesbank festgesetzt

#### Buchung Mahngebühren und Verzugszinsen

**SKR03:**
```
Mahngebühren:
Soll 1400 Forderungen LuL                 11,90 EUR
  Haben 8920 Nebenerlöse                  10,00 EUR
  Haben 1776 Umsatzsteuer 19%              1,90 EUR

Verzugszinsen (keine USt nach § 4 Nr. 8a UStG):
Soll 1400 Forderungen LuL                 50,00 EUR
  Haben 8910 Zinseinnahmen                50,00 EUR
```

**SKR04:**
```
Mahngebühren:
Soll 1200 Forderungen LuL                 11,90 EUR
  Haben 4920 Nebenerlöse                  10,00 EUR
  Haben 1776 Umsatzsteuer 19%              1,90 EUR

Verzugszinsen (keine USt nach § 4 Nr. 8a UStG):
Soll 1200 Forderungen LuL                 50,00 EUR
  Haben 2710 Zinseinnahmen                50,00 EUR
```

---

## 5. Zahlungsverkehr (Payment Processing)

### 5.1 Ausgangszahlungen (Lieferanten bezahlen)

#### Zahlungslauf-Vorbereitung

**Täglich:**
- OP-Liste Kreditoren nach Fälligkeit sortieren
- Skontofristen identifizieren (höchste Priorität)
- Liquidität prüfen (verfügbare Bankguthaben)
- Zahlungsfreigaben einholen (ab definiertem Schwellenwert)

**Zahlungspriorisierung:**
1. Skontofähige Rechnungen (innerhalb Skontofrist)
2. Lohn- und Gehaltszahlungen
3. Sozialversicherung und Steuern
4. Fällige Verbindlichkeiten
5. Noch nicht fällige Verbindlichkeiten (wenn Liquidität ausreichend)

#### SEPA-Überweisung erstellen

**Datenfelder:**
- Empfängername (max. 70 Zeichen)
- Empfänger-IBAN (validieren nach IBAN-Prüfziffer)
- Empfänger-BIC (bei Drittländern außerhalb SEPA-Raum)
- Betrag in EUR
- Verwendungszweck (max. 140 Zeichen): Rechnungsnummer, Datum, Zahlungsgrund
- Ausführungsdatum (Wertstellung)
- SEPA-Purpose-Code (optional): z.B. "SUPP" für Lieferantenzahlung

**SEPA-Lastschrift (einziehen)**
- Lastschriftmandat erforderlich (SEPA-Mandat mit Referenznummer)
- Mandatsreferenz und Gläubiger-ID angeben
- Vorlaufzeit beachten: SEPA-Basislastschrift 5 Tage, SEPA-Firmenlastschrift 1 Tag
- Widerspruchsfristen: Basislastschrift 8 Wochen, Firmenlastschrift kein Widerspruch

#### Buchung Zahlung mit Skontoabzug

**SKR03:**
```
Skonto 3% innerhalb 14 Tagen, Rechnungsbetrag brutto 5.950 EUR:

Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
  Haben 1200 Bank                      5.771,50 EUR (gezahlt)
  Haben 8736 Erhaltene Skonti            150,00 EUR (netto)
  Haben 1576 Abziehbare VSt 19%           28,50 EUR (Vorsteuerkorrektur)

Berechnung Skonto: 5.950 × 3% = 178,50 EUR brutto
Davon netto: 178,50 / 1,19 = 150,00 EUR
Davon USt-Korrektur: 178,50 - 150,00 = 28,50 EUR

Wichtig: Vorsteuer muss bei Skontoabzug korrigiert werden (§ 17 UStG)
```

**SKR04:**
```
Skonto 3% innerhalb 14 Tagen, Rechnungsbetrag brutto 5.950 EUR:

Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
  Haben 1800 Bank                      5.771,50 EUR (gezahlt)
  Haben 5736 Erhaltene Skonti            150,00 EUR (netto)
  Haben 1406 Abziehbare VSt 19%           28,50 EUR (Vorsteuerkorrektur)

Berechnung Skonto: 5.950 × 3% = 178,50 EUR brutto
Davon netto: 178,50 / 1,19 = 150,00 EUR
Davon USt-Korrektur: 178,50 - 150,00 = 28,50 EUR

Wichtig: Vorsteuer muss bei Skontoabzug korrigiert werden (§ 17 UStG)
```

#### Buchung Zahlung ohne Skonto (netto)

**SKR03:**
```
Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
  Haben 1200 Bank                      5.950,00 EUR
```

**SKR04:**
```
Soll 1600 Verbindlichkeiten LuL        5.950,00 EUR
  Haben 1800 Bank                      5.950,00 EUR
```

#### Sammelüberweisung
- Mehrere Zahlungen in einer SEPA-Datei (XML pain.001)
- Einzelbuchung je Rechnung/OP
- Gesamtbetrag vom Bankkonto in einer Position abgebucht
- Splittbuchung in Buchhaltung erforderlich

### 5.2 Eingangszahlungen (Kundenzahlungen)

#### Zahlungszuordnung automatisch
- IBAN-Matching mit Debitorenstamm
- Verwendungszweck-Parsing: Rechnungsnummer extrahieren
- Betragsabgleich mit offenen Posten
- Auto-Clearing bei 100% Übereinstimmung

#### Zahlungszuordnung manuell
- Unklare Verwendungszwecke
- Teilzahlungen
- Überzahlungen
- Sammelzahlungen
- Zahlungen mit Abzügen (Skonto, Mängelrüge)

#### Buchung Zahlungseingang

**SKR03:**
```
Volle Zahlung ohne Skonto:
Soll 1200 Bank                         5.950,00 EUR
  Haben 1400 Forderungen LuL           5.950,00 EUR

Zahlung mit Skontoabzug durch Kunden (3% innerhalb 14 Tage):
Soll 1200 Bank                         5.771,50 EUR
Soll 8736 Gewährte Skonti                150,00 EUR (netto)
Soll 1776 Umsatzsteuer 19%                28,50 EUR (USt-Korrektur)
  Haben 1400 Forderungen LuL           5.950,00 EUR

Wichtig: Umsatzsteuerkorrektur nach § 17 UStG bei Skontogewährung
```

**SKR04:**
```
Volle Zahlung ohne Skonto:
Soll 1800 Bank                         5.950,00 EUR
  Haben 1200 Forderungen LuL           5.950,00 EUR

Zahlung mit Skontoabzug durch Kunden (3% innerhalb 14 Tage):
Soll 1800 Bank                         5.771,50 EUR
Soll 5736 Gewährte Skonti                150,00 EUR (netto)
Soll 1776 Umsatzsteuer 19%                28,50 EUR (USt-Korrektur)
  Haben 1200 Forderungen LuL           5.950,00 EUR

Wichtig: Umsatzsteuerkorrektur nach § 17 UStG bei Skontogewährung
```

#### Buchung Teilzahlung

**SKR03:**
```
Rechnungsbetrag: 5.950 EUR, Teilzahlung: 3.000 EUR

Soll 1200 Bank                         3.000,00 EUR
  Haben 1400 Forderungen LuL           3.000,00 EUR

OP bleibt mit 2.950 EUR offen, wird bei nächster Zahlung ausgeglichen
```

**SKR04:**
```
Rechnungsbetrag: 5.950 EUR, Teilzahlung: 3.000 EUR

Soll 1800 Bank                         3.000,00 EUR
  Haben 1200 Forderungen LuL           3.000,00 EUR

OP bleibt mit 2.950 EUR offen, wird bei nächster Zahlung ausgeglichen
```

#### Buchung Überzahlung

**SKR03:**
```
Rechnungsbetrag: 5.950 EUR, Zahlung: 6.000 EUR

Soll 1200 Bank                         6.000,00 EUR
  Haben 1400 Forderungen LuL           5.950,00 EUR
  Haben 1710 Sonstige Verbindlichkeiten  50,00 EUR (Guthaben Kunde)

Klärung: Rücküberweisung oder Verrechnung mit nächster Rechnung
```

**SKR04:**
```
Rechnungsbetrag: 5.950 EUR, Zahlung: 6.000 EUR

Soll 1800 Bank                         6.000,00 EUR
  Haben 1200 Forderungen LuL           5.950,00 EUR
  Haben 1790 Sonstige Verbindlichkeiten  50,00 EUR (Guthaben Kunde)

Klärung: Rücküberweisung oder Verrechnung mit nächster Rechnung
```

#### Zahlungsausfall / Forderungsabschreibung

**Uneinbringliche Forderung (endgültig)**

SKR03:
```
Bei Forderungsausfall (z.B. Insolvenz Debitor):
Soll 2001 Außerordentliche Aufwendungen  5.000,00 EUR
Soll 1576 Abziehbare VSt 19%                950,00 EUR (Umsatzsteuerkorrektur § 17 UStG)
  Haben 1400 Forderungen LuL             5.950,00 EUR

Bei späterer Zahlung (unerwartete Zahlung):
Soll 1200 Bank                           5.950,00 EUR
  Haben 2002 Außerordentliche Erträge    5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%               950,00 EUR (Rückbuchung)

Wichtig: USt-Berichtigung beim Finanzamt beantragen (§ 17 Abs. 2 Nr. 1 UStG)
Frist: 3 Jahre nach Entstehung der Forderung möglich
```

SKR04:
```
Bei Forderungsausfall (z.B. Insolvenz Debitor):
Soll 2401 Außerordentliche Aufwendungen  5.000,00 EUR
Soll 1406 Abziehbare VSt 19%                950,00 EUR (Umsatzsteuerkorrektur § 17 UStG)
  Haben 1200 Forderungen LuL             5.950,00 EUR

Bei späterer Zahlung (unerwartete Zahlung):
Soll 1800 Bank                           5.950,00 EUR
  Haben 2802 Außerordentliche Erträge    5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%               950,00 EUR (Rückbuchung)

Wichtig: USt-Berichtigung beim Finanzamt beantragen (§ 17 Abs. 2 Nr. 1 UStG)
Frist: 3 Jahre nach Entstehung der Forderung möglich
```

**Einzelwertberichtigung (noch nicht endgültig)**

SKR03:
```
Bei Zweifeln an Einbringlichkeit, aber noch nicht abschließend geklärt:
Soll 4840 Zweifelhafte Forderungen       5.950,00 EUR
  Haben 1400 Forderungen LuL             5.950,00 EUR

Soll 6870 Zuführung Einzelwertberichtigung  5.950,00 EUR
  Haben 1586 Einzelwertberichtigung Forderungen  5.950,00 EUR

Wenn Forderung doch gezahlt wird: Auflösung der Wertberichtigung
```

SKR04:
```
Bei Zweifeln an Einbringlichkeit, aber noch nicht abschließend geklärt:
Soll 1210 Zweifelhafte Forderungen       5.950,00 EUR
  Haben 1200 Forderungen LuL             5.950,00 EUR

Soll 7010 Zuführung Einzelwertberichtigung  5.950,00 EUR
  Haben 1209 Einzelwertberichtigung Forderungen  5.950,00 EUR

Wenn Forderung doch gezahlt wird: Auflösung der Wertberichtigung
```

---

## 6. Kontenabstimmung (Account Reconciliation)

### 6.1 Tägliche Abstimmungen

#### Bankkonten (Täglich)
- Banksaldo laut Buchhaltung vs. Kontoauszug
- Alle Bewegungen gebucht?
- Keine offenen Posten/ungebuchten Belege?
- SOLL-Saldo = Banksaldo

**Differenzen-Ursachen:**
- Wertstellungen (Buchungstag ≠ Valuta)
- Noch nicht gebuchte Belege
- Doppelbuchungen
- Buchungsfehler (falscher Betrag/falsches Konto)

#### Kassenbuch (Täglich bei Bargeldverkehr)
```
Kassenbestand Soll lt. Buchhaltung:
+ Anfangsbestand
+ Einlagen (Bareinzahlungen)
- Ausgaben (Barauszahlungen)
= Kassenbestand Soll

Kassenbestand Ist (gezählt):
= Bargeld in Kasse

Differenz = Kassenfehlbetrag/-überschuss

Buchung Kassenfehlbetrag:
```

**SKR03:**
```
Soll 4960 Aufwendungen für Nebenzwecke         10,00 EUR
  Haben 1000 Kasse                             10,00 EUR
```

**SKR04:**
```
Soll 6850 Aufwendungen für Nebenzwecke         10,00 EUR
  Haben 1000 Kasse                             10,00 EUR
```

```
Wichtig: Bei GoBD Kassenpflicht (z.B. Gastronomie, Einzelhandel):
- Tägliche Zählung und Kassensturz
- Kassenbericht mit Unterschrift
- Elektronisches Kassensystem mit TSE (Technische Sicherheitseinrichtung)
```

### 6.2 Wöchentliche/Monatliche Abstimmungen

#### Debitorenkonten
- OP-Liste mit Einzelposten abgleichen
- Saldenliste Debitoren summieren
- Saldenbestätigung bei großen Kunden (Jahresabschluss)
- Dubios/zweifelhafte Forderungen identifizieren
- Überfällige Forderungen eskalieren (Mahnung)

**Buchungskreislauf-Kontrolle:**
```
Anfangsbestand Forderungen
+ Neue Ausgangsrechnungen (Soll 1400 Forderungen)
- Zahlungseingänge (Haben 1400 Forderungen)
- Gutschriften an Kunden
+/- Korrekturbuchungen
= Endbestand Forderungen

Abstimmen mit: OP-Liste Summe + Sammelkonto 1400
```

#### Kreditorenkonten
- OP-Liste mit Einzelposten abgleichen
- Saldenliste Kreditoren summieren
- Überfällige Zahlungen identifizieren (Skonto verpasst?)
- Doppelbuchungen ausschließen
- Saldi mit Lieferantenkontoauszügen abgleichen

#### Sachkonten (monatlich)
- **4xxx bis 7xxx (Aufwands- und Ertragskonten):**
  - Plausibilitätsprüfung: ungewöhnliche Buchungen/Beträge
  - Periodenvergleich: Vormonat, Vorjahr
  - Budgetvergleich: Ist vs. Soll

- **0xxx/1xxx/2xxx (Bestandskonten Aktiva/Passiva):**
  - Anlagenspiegel (Anlage-, Abgangszugänge, AfA)
  - Rückstellungsspiegel (Dotierung, Auflösung)
  - Verbindlichkeiten nach Restlaufzeit
  - Forderungen nach Alter (Aging)

#### Vorsteuer- und Umsatzsteuerkonten
- Soll/Haben Salden prüfen
- USt-Voranmeldung vorbereiten (siehe 9.1)
- Abstimmung mit Summe Eingangs-/Ausgangsrechnungen
- Sonderfälle (§13b, ig Erwerb, ig Lieferung) separat kontrollieren

**Kontrollrechnung Umsatzsteuer:**
```
SKR03: Konto 1776 Umsatzsteuer 19% (Haben-Konto)
= Summe aller gebuchten USt aus Ausgangsrechnungen
= Basis für USt-Voranmeldung Zeile 81 (zu 19% versteuerte Umsätze)

SKR03: Konto 1576 Abziehbare Vorsteuer 19% (Soll-Konto)
= Summe aller gebuchten Vorsteuer aus Eingangsrechnungen
= Basis für USt-Voranmeldung Zeile 66 (Vorsteuerabzug)

Zahllast = 1776 (Haben) - 1576 (Soll)
```

---

## 7. Berichtswesen (Reporting)

### 7.1 Tägliche Reports

#### Liquiditätsreport
- Kontenstand alle Bankkonten
- Zahlungseingänge des Tages (Debitoren)
- Zahlungsausgänge des Tages (Kreditoren)
- Fällige Zahlungen nächste 7 Tage
- Verfügbare Liquidität (inkl. Kreditlinien)

#### Offene-Posten-Listen
- **OP-Liste Debitoren (Forderungen)**
  - Sortierung: Fälligkeit, Überfällig, Kunde
  - Skonto-Fristen markieren
  - Mahnstatus anzeigen

- **OP-Liste Kreditoren (Verbindlichkeiten)**
  - Sortierung: Fälligkeit, Skontofrist
  - Zahlungsvorschlag generieren
  - Liquiditätsbedarf errechnen

### 7.2 Wöchentliche Reports

#### Forderungsmanagement
- Überfällige Forderungen (> 30/60/90 Tage)
- Forderungsquote (Summe Forderungen / Jahresumsatz × 365)
- DSO - Days Sales Outstanding (Außenstandstage)
- Mahnstatistik (Anzahl Mahnungen je Stufe)

#### Verbindlichkeitenmanagement
- Überfällige Verbindlichkeiten
- Verpasste Skontofristen (Opportunitätskosten)
- Lieferantenkredittage (DPO - Days Payables Outstanding)

### 7.3 Monatliche Reports

#### Summen- und Saldenliste (SUSA)
- Alle Konten mit Bewegungen des Monats
- Anfangsbestand, Zugänge (Soll), Abgänge (Haben), Endbestand
- Basis für Monatsabschluss

#### Betriebswirtschaftliche Auswertung (BWA)
Nach DATEV-Standard (BWA 01 - Standard):

**Struktur:**
1. Gesamtleistung
   - Umsatzerlöse (nach Steuersätzen)
   - Bestandsveränderungen
   - Aktivierte Eigenleistungen

2. Material-/Wareneinsatz
   - Wareneinkauf
   - Fremdleistungen

3. Rohertrag I (= Gesamtleistung - Material/Waren)

4. Personalkosten
   - Löhne und Gehälter
   - Sozialabgaben
   - Personalnebenkosten

5. Raumkosten (Miete, Instandhaltung, etc.)

6. Sonstige Kosten
   - Versicherungen, KFZ-Kosten, Werbekosten, etc.

7. Gesamtkosten

8. Betriebsergebnis (EBITDA-ähnlich)

9. Abschreibungen (AfA)

10. Zinsen und ähnliche Aufwendungen/Erträge

11. Vorläufiges Ergebnis (EBT)

12. Steuern vom Einkommen/Ertrag

13. Vorläufiges Ergebnis nach Steuern

**Zusätzliche Kennzahlen:**
- Umsatzrentabilität (Ergebnis / Umsatz × 100)
- Personalintensität (Personalkosten / Gesamtleistung × 100)
- Materialintensität (Material/Waren / Gesamtleistung × 100)
- Cashflow (Betriebsergebnis + Abschreibungen)

#### Kostenstellenbericht (bei Kostenrechnung)
- Plan-Ist-Vergleich je Kostenstelle
- Kostenstellenabweichungen
- Umlagen und Verrechnungen

#### Liquiditätsplan (Rolling Forecast)
- Liquiditätsbestand aktuell
- Geplante Einzahlungen nächste 4-12 Wochen
- Geplante Auszahlungen nächste 4-12 Wochen
- Liquiditätssaldo (Über-/Unterdeckung)
- Finanzierungsbedarf ermitteln

### 7.4 Quartalsweise Reports

#### Umsatzsteuer-Voranmeldung (siehe 9.1)
- Bei Quartalszahlern: Quartalsweise
- Bei Monatszahlern: Monatlich

#### Zusammenfassende Meldung (ZM) für innergemeinschaftliche Umsätze
- Lieferungen und Dienstleistungen in EU-Länder
- Nach USt-IdNr des Abnehmers
- Monatlich bei > 50.000 EUR/Quartal, sonst quartalsweise

### 7.5 Jährliche Reports

- Jahresabschluss (siehe 8.4)
- Umsatzsteuerjahreserklärung
- E-Bilanz (Taxonomie nach HGB)
- Gewerbesteuererklärung
- Körperschaftsteuererklärung (bei Kapitalgesellschaften)

---

## 8. Monatsabschluss (Month-End Closing)

### 8.1 Vorbereitende Arbeiten (laufend während des Monats)

- Alle Belege erfasst und gebucht
- Bank- und Kassenabstimmung aktuell
- Offene Posten bereinigt und abgestimmt
- Vorsteuer- und Umsatzsteuerkonten abgestimmt
- Keine vorläufigen Buchungen mehr offen

### 8.2 Monatsabschlussbuchungen

#### Periodenabgrenzung (Accruals & Deferrals)

**Aktive Rechnungsabgrenzung (ARAP) - § 250 Abs. 1 HGB**
Aufwand im alten Jahr gezahlt, betrifft aber neues Jahr:

Beispiel: Versicherung für 12 Monate im Voraus gezahlt am 01.12.2025 (1.200 EUR)
→ Davon 1.100 EUR betreffen 2026 (11 Monate)

SKR03:
```
31.12.2025:
Soll 0980 Aktive Rechnungsabgrenzung        1.100,00 EUR
  Haben 4360 Versicherungen                 1.100,00 EUR

01.01.2026 (Eröffnung):
Soll 4360 Versicherungen                    1.100,00 EUR
  Haben 0980 Aktive Rechnungsabgrenzung     1.100,00 EUR
```

SKR04:
```
31.12.2025:
Soll 0990 Aktive Rechnungsabgrenzung        1.100,00 EUR
  Haben 6300 Versicherungen                 1.100,00 EUR

01.01.2026 (Eröffnung):
Soll 6300 Versicherungen                    1.100,00 EUR
  Haben 0990 Aktive Rechnungsabgrenzung     1.100,00 EUR
```

**Passive Rechnungsabgrenzung (Deferred Income) - § 250 Abs. 2 HGB**
Ertrag im alten Jahr erhalten, betrifft aber neues Jahr:

Beispiel: Miete für Januar 2026 im Dezember 2025 erhalten (5.000 EUR)

SKR03:
```
31.12.2025:
Soll 8600 Mieteinnahmen                     5.000,00 EUR
  Haben 0990 Passive Rechnungsabgrenzung    5.000,00 EUR

01.01.2026 (Auflösung):
Soll 0990 Passive Rechnungsabgrenzung       5.000,00 EUR
  Haben 8600 Mieteinnahmen                  5.000,00 EUR
```

SKR04:
```
31.12.2025:
Soll 4840 Mieteinnahmen                     5.000,00 EUR
  Haben 1020 Passive Rechnungsabgrenzung    5.000,00 EUR

01.01.2026 (Auflösung):
Soll 1020 Passive Rechnungsabgrenzung       5.000,00 EUR
  Haben 4840 Mieteinnahmen                  5.000,00 EUR
```

**Sonstige Forderungen (Accrued Income)**
Leistung erbracht, aber noch keine Rechnung gestellt:

Beispiel: Dienstleistung im Dezember erbracht, Rechnung erst Januar

SKR03:
```
31.12.2025:
Soll 1590 Sonstige Forderungen              5.950,00 EUR
  Haben 8500 Erlöse Dienstleistungen        5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                 950,00 EUR

Bei Rechnungsstellung Januar 2026:
Soll 1400 Forderungen LuL                   5.950,00 EUR
  Haben 1590 Sonstige Forderungen           5.950,00 EUR
```

SKR04:
```
31.12.2025:
Soll 1450 Sonstige Forderungen              5.950,00 EUR
  Haben 4800 Erlöse Dienstleistungen        5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                 950,00 EUR

Bei Rechnungsstellung Januar 2026:
Soll 1200 Forderungen LuL                   5.950,00 EUR
  Haben 1450 Sonstige Forderungen           5.950,00 EUR
```

**Sonstige Verbindlichkeiten (Accrued Expenses)**
Aufwand betrifft aktuellen Monat, Rechnung kommt später:

Beispiel: Stromverbrauch Dezember, Rechnung erwartet im Januar (geschätzt 1.000 EUR + USt)

SKR03:
```
31.12.2025:
Soll 4260 Strom, Gas, Wasser                1.000,00 EUR
Soll 1576 Abziehbare Vorsteuer 19%            190,00 EUR
  Haben 1710 Sonstige Verbindlichkeiten     1.190,00 EUR

Bei Rechnungseingang Januar 2026 (tatsächlich 1.050 EUR netto):
Soll 1710 Sonstige Verbindlichkeiten        1.190,00 EUR
Soll 4260 Strom, Gas, Wasser                   50,00 EUR (Differenz)
Soll 1576 Abziehbare Vorsteuer 19%              9,50 EUR (Differenz)
  Haben 1600 Verbindlichkeiten LuL          1.249,50 EUR
```

SKR04:
```
31.12.2025:
Soll 6805 Strom, Gas, Wasser                1.000,00 EUR
Soll 1406 Abziehbare Vorsteuer 19%            190,00 EUR
  Haben 1790 Sonstige Verbindlichkeiten     1.190,00 EUR

Bei Rechnungseingang Januar 2026 (tatsächlich 1.050 EUR netto):
Soll 1790 Sonstige Verbindlichkeiten        1.190,00 EUR
Soll 6805 Strom, Gas, Wasser                   50,00 EUR (Differenz)
Soll 1406 Abziehbare Vorsteuer 19%              9,50 EUR (Differenz)
  Haben 1600 Verbindlichkeiten LuL          1.249,50 EUR
```

#### Rückstellungen (Provisions) - § 249 HGB

**Verbindlichkeitsrückstellungen (Gewiss, aber Höhe/Zeitpunkt unsicher)**

Beispiel: Jahresabschlussprüfung, Kosten geschätzt 15.000 EUR

SKR03:
```
31.12.2025:
Soll 4981 Sonstige Aufwendungen            15.000,00 EUR
  Haben 0870 Sonstige Rückstellungen       15.000,00 EUR

Bei Rechnungseingang (tatsächlich 16.000 EUR + USt):
Soll 0870 Sonstige Rückstellungen          15.000,00 EUR
Soll 4981 Sonstige Aufwendungen             1.000,00 EUR (Differenz)
Soll 1576 Abziehbare Vorsteuer 19%          3.040,00 EUR
  Haben 1600 Verbindlichkeiten LuL         19.040,00 EUR
```

SKR04:
```
31.12.2025:
Soll 6855 Sonstige Aufwendungen            15.000,00 EUR
  Haben 0970 Sonstige Rückstellungen       15.000,00 EUR

Bei Rechnungseingang (tatsächlich 16.000 EUR + USt):
Soll 0970 Sonstige Rückstellungen          15.000,00 EUR
Soll 6855 Sonstige Aufwendungen             1.000,00 EUR (Differenz)
Soll 1406 Abziehbare Vorsteuer 19%          3.040,00 EUR
  Haben 1600 Verbindlichkeiten LuL         19.040,00 EUR
```

**Urlaubsrückstellung (Nicht genommener Urlaub)**

Berechnung: Anzahl offene Urlaubstage × Tagessatz (Bruttolohn/21 Arbeitstage/Monat) × Arbeitgeberanteil SV

Beispiel: 5 Tage Resturlaub, Tagessatz 150 EUR brutto, AG-Anteil SV ca. 20%:
Urlaubsrückstellung = 5 × 150 × 1,20 = 900 EUR

SKR03:
```
31.12.2025:
Soll 4140 Gehälter                            900,00 EUR
  Haben 0870 Rückstellungen für Urlaub        900,00 EUR
```

SKR04:
```
31.12.2025:
Soll 6000 Gehälter                            900,00 EUR
  Haben 0970 Rückstellungen für Urlaub        900,00 EUR
```

#### Abschreibungen (Depreciation) - § 253 Abs. 3 HGB

**Planmäßige Abschreibung (Scheduled Depreciation)**
```
AfA-Methoden:
- Linear: Gleichbleibender Betrag pro Jahr (üblich)
- Degressiv: Fallender Betrag (nur noch bei Altfällen, seit 2011 abgeschafft)
- Leistungsbezogen: Nach Nutzung (z.B. km-basiert bei Fahrzeugen)

Beispiel: PKW, Anschaffungskosten 30.000 EUR, Nutzungsdauer 6 Jahre, linear

Jährliche AfA: 30.000 / 6 = 5.000 EUR
Monatliche AfA: 5.000 / 12 = 416,67 EUR
```

SKR03:
```
Monatlich (mit kumulierter AfA):
Soll 4830 AfA auf Sachanlagen                416,67 EUR
  Haben 0480 Kumulierte AfA Fuhrpark         416,67 EUR
```

SKR04:
```
Monatlich (direkt gegen Anlagekonto):
Soll 7520 AfA auf Sachanlagen                416,67 EUR
  Haben 0520 Fahrzeuge                       416,67 EUR

Alternativ mit kumulierter AfA:
Soll 7520 AfA auf Sachanlagen                416,67 EUR
  Haben 0350 Kumulierte AfA Fuhrpark         416,67 EUR
```

**AfA-Tabellen (amtlich):**
- PKW: 6 Jahre
- LKW: 8-9 Jahre
- Computer: 3 Jahre
- Software: 3 Jahre (seit 2021)
- Büromöbel: 13 Jahre
- Gebäude: 33 Jahre (Betriebsgebäude), 50 Jahre (Wohngebäude)

**Geringwertige Wirtschaftsgüter (GWG) - § 6 Abs. 2 EStG:**
- **Sofortabschreibung bis 800 EUR** (netto): Sofort voll als Aufwand
- **Poolabschreibung 800-1.000 EUR** (netto): Sammelposten, AfA über 5 Jahre (20% p.a.)
- **Ab 1.000 EUR** (netto): Normal aktivieren und abschreiben

Beispiel GWG 500 EUR netto (sofort absetzbar):

SKR03:
```
Soll 4855 GWG sofort abschreibbar            500,00 EUR
Soll 1576 Abziehbare Vorsteuer 19%            95,00 EUR
  Haben 1600 Verbindlichkeiten LuL           595,00 EUR

Keine Aktivierung, kein Anlagevermögen
```

SKR04:
```
Soll 4855 GWG sofort abschreibbar            500,00 EUR
Soll 1406 Abziehbare Vorsteuer 19%            95,00 EUR
  Haben 1600 Verbindlichkeiten LuL           595,00 EUR

Keine Aktivierung, kein Anlagevermögen
```

### 8.3 Monatsabschluss-Checkliste

- [ ] Alle Bankauszüge des Monats gebucht
- [ ] Kasse abgestimmt und Kassenbericht erstellt
- [ ] Alle Eingangsrechnungen erfasst und kontiert
- [ ] Alle Ausgangsrechnungen erstellt und gebucht
- [ ] Gehälter/Löhne gebucht (Brutto, Netto, Abzüge, AG-Anteil)
- [ ] Offene Posten Debitoren/Kreditoren abgestimmt
- [ ] Vorsteuer- und Umsatzsteuerkonten kontrolliert
- [ ] Periodenabgrenzungen gebucht (ARAP, PRAP, Sonstige Forderungen/Verbindlichkeiten)
- [ ] Rückstellungen dotiert/aufgelöst
- [ ] Monatliche AfA gebucht
- [ ] Kostenstellen abgestimmt (falls Kostenrechnung)
- [ ] Sachkonten auf Plausibilität geprüft
- [ ] Summen- und Saldenliste (SUSA) erstellt
- [ ] BWA generiert und analysiert
- [ ] Saldenbestätigungen eingeholt (bei Bedarf)
- [ ] Inventur-Differenzen gebucht (falls Inventur erfolgt)
- [ ] Umsatzsteuer-Voranmeldung vorbereitet/erstellt (bei Monatszahlern)
- [ ] Berichte an Geschäftsführung/Controlling übermittelt

### 8.4 Jahresabschluss-Besonderheiten

Der Jahresabschluss enthält alle Monatsabschlussarbeiten plus zusätzliche Aufgaben:

#### Inventur (§ 240, § 241 HGB)
- **Stichtagsinventur**: 31.12. oder +/- 10 Tage
- **Verlegte Inventur**: 3 Monate vor/2 Monate nach Stichtag (mit Fortschreibung)
- **Permanente Inventur**: Laufend über das Jahr verteilt

**Inventurbereiche:**
- Vorräte (Roh-, Hilfs-, Betriebsstoffe, unfertige/fertige Erzeugnisse, Handelswaren)
- Sachanlagen (körperlich vorhanden)
- Forderungen (Saldenbestätigung, Einzelbewertung)
- Verbindlichkeiten (Saldenbestätigung)
- Kasse (Kassensturz)
- Bank (Kontoauszüge)

**Inventurdifferenzen buchen:**

SKR03:
```
Schwund/Verlust (Inventurwert < Buchwert):
Soll 5800 Bestandsveränderungen Waren        1.000,00 EUR
  Haben 3980 Bestand Handelswaren            1.000,00 EUR

Mehrbestand (Inventurwert > Buchwert):
Soll 3980 Bestand Handelswaren               1.000,00 EUR
  Haben 5800 Bestandsveränderungen Waren     1.000,00 EUR
```

SKR04:
```
Schwund/Verlust (Inventurwert < Buchwert):
Soll 5010 Bestandsveränderungen Waren        1.000,00 EUR
  Haben 1150 Bestand Handelswaren            1.000,00 EUR

Mehrbestand (Inventurwert > Buchwert):
Soll 1150 Bestand Handelswaren               1.000,00 EUR
  Haben 5010 Bestandsveränderungen Waren     1.000,00 EUR
```

#### Bewertung (§ 252, § 253 HGB)

**Vorsichtsprinzip (§ 252 Abs. 1 Nr. 4 HGB):**
- Niederstwertprinzip (Anschaffungskosten vs. Börsen-/Marktpreis)
- Alle vorhersehbaren Risiken und Verluste berücksichtigen
- Gewinne erst bei Realisierung

**Einzelbewertung Forderungen:**
- Vollwertigkeit prüfen
- Einzelwertberichtigungen für zweifelhafte Forderungen
- Pauschalwertberichtigung für allgemeines Ausfallrisiko (z.B. 1-2% des Forderungsbestands)

Pauschalwertberichtigung 1% auf Forderungen 500.000 EUR:

SKR03:
```
Soll 6870 Zuführung zu Wertberichtigungen      5.000,00 EUR
  Haben 1586 Pauschalwertberichtigung Forderungen  5.000,00 EUR
```

SKR04:
```
Soll 7010 Zuführung zu Wertberichtigungen      5.000,00 EUR
  Haben 1209 Pauschalwertberichtigung Forderungen  5.000,00 EUR
```

**Rückstellungsbewertung:**
- Künftige Preissteigerungen einbeziehen (§ 253 Abs. 2 HGB)
- Abzinsung bei Restlaufzeit > 1 Jahr (§ 253 Abs. 2 Satz 1 HGB)
- Pensionsrückstellungen nach versicherungsmathematischen Gutachten

#### Latente Steuern (§ 274 HGB - nur Kapitalgesellschaften > bestimmte Größe)
- Differenzen zwischen Handelsbilanz und Steuerbilanz
- Aktive latente Steuern (Steuererstattungsanspruch in Zukunft)
- Passive latente Steuern (Steuerzahlung in Zukunft)

#### Anhang und Lagebericht (abhängig von Größenklasse)

**Größenklassen § 267 HGB:**

| Klasse | Bilanzsumme | Umsatzerlöse | Arbeitnehmer |
|--------|-------------|--------------|--------------|
| Klein  | ≤ 6 Mio EUR | ≤ 12 Mio EUR | ≤ 50         |
| Mittel | ≤ 20 Mio EUR| ≤ 40 Mio EUR | ≤ 250        |
| Groß   | > 20 Mio EUR| > 40 Mio EUR | > 250        |

(Zwei von drei Kriterien müssen erfüllt sein)

**Publizitätspflichten:**
- **Kleinst-KapG**: Nur Bilanz (verkürzt)
- **Kleine KapG**: Bilanz + Anhang (verkürzt)
- **Mittlere KapG**: Bilanz + GuV + Anhang + Lagebericht
- **Große KapG**: Bilanz + GuV + Anhang + Lagebericht + Prüfung durch WP

#### E-Bilanz (Taxonomie)
- Pflichtabgabe seit 2012/2013
- XBRL-Format (elektronisch)
- Mindest-Taxonomie (Mussfelder) vs. erweiterte Taxonomie
- Übermittlung via ELSTER

---

## 9. Umsatzsteuer / VAT Handling

### 9.1 Umsatzsteuer-Voranmeldung (UStVA)

#### Abgabefristen und -rhythmus

**Voranmeldungszeitraum (§ 18 Abs. 2 UStG):**
- **Monatlich**: USt-Zahllast Vorjahr > 7.500 EUR
- **Quartalsweise**: USt-Zahllast Vorjahr 1.000-7.500 EUR
- **Befreiung**: USt-Zahllast Vorjahr < 1.000 EUR (auf Antrag)
- **Dauerfristverlängerung**: 1 Monat Aufschub (Antrag per ELSTER), aber Sondervorauszahlung 1/11 der Vorjahres-Zahllast

**Abgabetermin:**
- Grundregel: 10. des Folgemonats
- Mit Dauerfristverlängerung: 10. des übernächsten Monats
- Bei Fälligkeitstag auf Samstag/Sonntag/Feiertag: Nächster Werktag

**Verspätungszuschlag (§ 152 AO):**
- Automatisch ab 14 Monaten Verspätung
- 0,25% der festgesetzten Steuer pro Monat (mindestens 25 EUR)
- Kann auch früher festgesetzt werden bei wiederholter Verspätung

#### UStVA Formular - Wichtigste Kennzahlen (Auszug)

**Lieferungen und Leistungen (Zeilen 20-50):**
- Zeile 20: Umsätze 19% USt (Nettobetrag)
- Zeile 21: Umsätze 7% USt (Nettobetrag)
- Zeile 41: Innergemeinschaftliche Lieferungen (§ 4 Nr. 1b UStG) - steuerfrei
- Zeile 43: Ausfuhrlieferungen Drittland (§ 4 Nr. 1a UStG) - steuerfrei
- Zeile 48: Steuerfreie Umsätze ohne Vorsteuerabzug (z.B. Vermietung, Versicherungen)
- Zeile 45: Reverse-Charge Umsätze (§ 13b UStG)

**Vorsteuerbeträge (Zeilen 60-70):**
- Zeile 66: Vorsteuer aus Eingangsrechnungen (§ 15 Abs. 1 UStG)
- Zeile 61: Vorsteuer aus ig Erwerb (§ 13b UStG)
- Zeile 67: Vorsteuer aus Anzahlungen

**Berichtigung (Zeilen 55-59):**
- Zeile 58: Steuer infolge Wechsel der Besteuerungsform (z.B. von Kleinunternehmer zu Regelbesteuerung)
- Zeile 59: Berichtigung Vorsteuerabzug (§ 15a UStG - z.B. bei Investitionsgütern)

**Berechnung Zahllast:**
```
Umsatzsteuer (Zeile 81 ff.) = Zeile 20 × 19% + Zeile 21 × 7% + ...
Vorsteuer (Zeile 66 ff.) = Summe abziehbare Vorsteuer
Zahllast (Zeile 83) = Umsatzsteuer - Vorsteuer

Wenn positiv: Zahlung an Finanzamt
Wenn negativ: Erstattung vom Finanzamt
```

#### Buchung USt-Voranmeldung/Zahllast

Beispiel: Zahllast 5.000 EUR für Dezember 2025

**SKR03:**
```
Bei Erstellung UStVA (Dezember, gebucht im Januar):
Soll 1781 Verrechnungskonto USt             5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%               6.500,00 EUR (Beispiel)
  Haben 1771 Umsatzsteuer 7%                  200,00 EUR (Beispiel)
Soll 1576 Abziehbare Vorsteuer 19%          1.500,00 EUR (Beispiel)
Soll 1571 Abziehbare Vorsteuer 7%             200,00 EUR (Beispiel)
  Haben 1781 Verrechnungskonto USt          1.700,00 EUR

Saldo Konto 1781: 5.000 EUR Verbindlichkeit gegenüber FA

Bei Zahlung (10.02.2026):
Soll 1781 Verrechnungskonto USt             5.000,00 EUR
  Haben 1200 Bank                           5.000,00 EUR
```

**SKR04:**
```
Bei Erstellung UStVA (Dezember, gebucht im Januar):
Soll 1780 Verrechnungskonto USt             5.000,00 EUR
  Haben 1776 Umsatzsteuer 19%               6.500,00 EUR (Beispiel)
  Haben 1771 Umsatzsteuer 7%                  200,00 EUR (Beispiel)
Soll 1406 Abziehbare Vorsteuer 19%          1.500,00 EUR (Beispiel)
Soll 1401 Abziehbare Vorsteuer 7%             200,00 EUR (Beispiel)
  Haben 1780 Verrechnungskonto USt          1.700,00 EUR

Saldo Konto 1780: 5.000 EUR Verbindlichkeit gegenüber FA

Bei Zahlung (10.02.2026):
Soll 1780 Verrechnungskonto USt             5.000,00 EUR
  Haben 1800 Bank                           5.000,00 EUR
```

**Bei Erstattung (Vorsteuerüberhang):**

**SKR03:**
```
Beispiel: Guthaben 2.000 EUR

Soll 1781 Verrechnungskonto USt            -2.000,00 EUR (Forderung)
  Haben 1776/1771 Umsatzsteuer              ...
Soll 1576/1571 Abziehbare Vorsteuer         ...
  Haben 1781 Verrechnungskonto USt          ...

Umbuchen in Forderung:
Soll 1548 Forderungen FA Umsatzsteuer       2.000,00 EUR
  Haben 1781 Verrechnungskonto USt          2.000,00 EUR

Bei Erstattung:
Soll 1200 Bank                              2.000,00 EUR
  Haben 1548 Forderungen FA Umsatzsteuer    2.000,00 EUR
```

**SKR04:**
```
Beispiel: Guthaben 2.000 EUR

Soll 1780 Verrechnungskonto USt            -2.000,00 EUR (Forderung)
  Haben 1776/1771 Umsatzsteuer              ...
Soll 1406/1401 Abziehbare Vorsteuer         ...
  Haben 1780 Verrechnungskonto USt          ...

Umbuchen in Forderung:
Soll 1420 Forderungen FA Umsatzsteuer       2.000,00 EUR
  Haben 1780 Verrechnungskonto USt          2.000,00 EUR

Bei Erstattung:
Soll 1800 Bank                              2.000,00 EUR
  Haben 1420 Forderungen FA Umsatzsteuer    2.000,00 EUR
```

### 9.2 Zusammenfassende Meldung (ZM)

#### Wann erforderlich?
- Innergemeinschaftliche Lieferungen (§ 4 Nr. 1b UStG)
- Sonstige Leistungen nach § 3a Abs. 2 UStG (B2B, Reverse-Charge)
- Dreiecksgeschäfte (§ 25b UStG)

#### Abgaberhythmus
- **Monatlich**: Wenn Summe ig Lieferungen > 50.000 EUR/Quartal
- **Quartalsweise**: Wenn Summe ig Lieferungen ≤ 50.000 EUR/Quartal
- **Keine ZM**: Wenn keine ig Umsätze

#### Abgabetermin
- Monatlich: 25. des Folgemonats
- Quartalsweise: 25. des Folgemonats nach Quartalsende

#### Inhalt ZM
- USt-IdNr des Leistungsempfängers (validiert)
- Summe der Nettoumsätze pro Empfänger-USt-IdNr
- Art des Umsatzes (Lieferung, Dienstleistung, Dreiecksgeschäft)

**Prüfpflichten:**
- USt-IdNr des Abnehmers über BZSt-Online-Portal validieren
- Gelangensbestätigung einholen (Beleg- oder Buchmäßiger Nachweis)
- Bei fehlerhafter USt-IdNr: Keine Steuerbefreiung, normale USt 19%/7% abführen!

### 9.3 Sonderfälle Umsatzsteuer

#### § 13b UStG - Reverse-Charge (Umkehr der Steuerschuldnerschaft)

**Anwendungsfälle:**
1. Bauleistungen von Subunternehmer an Bauunternehmer (§ 13b Abs. 2 Nr. 4 UStG)
2. Gebäudereinigung (§ 13b Abs. 2 Nr. 8 UStG)
3. Altmetall, Schrott, Abfallstoffe (§ 13b Abs. 2 Nr. 7 UStG)
4. Sonstige Leistungen aus EU-Ausland (§ 3a Abs. 2 UStG)
5. Elektronische Dienstleistungen von Drittland (seit 2015)
6. Lieferung Gas/Elektrizität (§ 13b Abs. 2 Nr. 5 UStG)
7. Umsätze unter GrEStG (Grundstücksgeschäfte)

**Buchung siehe Abschnitt 4.1 Eingangsrechnungen**

#### Differenzbesteuerung (§ 25a UStG)

Für Wiederverkäufer von gebrauchten Gegenständen, Kunstgegenständen, Sammlerstücken:
```
Einkauf Gebrauchtwagen: 10.000 EUR (von Privatperson, keine Vorsteuer)
Verkauf: 15.000 EUR

Differenzbesteuerung = (15.000 - 10.000) / 1,19 × 19% = 798,32 EUR USt
```

**SKR03:**
```
Buchung Verkauf:
Soll 1400 Forderungen LuL                  15.000,00 EUR
  Haben 8400 Erlöse Differenzbesteuerung   14.201,68 EUR
  Haben 1776 Umsatzsteuer 19%                 798,32 EUR

Hinweis auf Rechnung: "Gebrauchtwagenregelung - Differenzbesteuerung gemäß § 25a UStG"
Keine Einzelausweisung der USt auf Rechnung!
```

**SKR04:**
```
Buchung Verkauf:
Soll 1200 Forderungen LuL                  15.000,00 EUR
  Haben 4400 Erlöse Differenzbesteuerung   14.201,68 EUR
  Haben 1776 Umsatzsteuer 19%                 798,32 EUR

Hinweis auf Rechnung: "Gebrauchtwagenregelung - Differenzbesteuerung gemäß § 25a UStG"
Keine Einzelausweisung der USt auf Rechnung!
```

#### Ist-Versteuerung vs. Soll-Versteuerung (§ 20 UStG)

**Soll-Versteuerung (Standard):**
- USt entsteht mit Rechnungsstellung (auch wenn Zahlung noch nicht eingegangen)
- Vorsteuerabzug bei Rechnungseingang (auch wenn noch nicht bezahlt)

**Ist-Versteuerung (auf Antrag):**
- Voraussetzung: Vorjahresumsatz < 800.000 EUR (bis 2023: 600.000 EUR)
- USt entsteht erst bei Zahlungseingang
- Vorsteuerabzug erst bei Zahlung der Eingangsrechnung
- Vorteil: Liquiditätsschonend

```
Beispiel Ist-Versteuerung:
Rechnung an Kunde 10.000 EUR netto + 1.900 EUR USt, gestellt 15.12.2025
Zahlung eingeht 05.01.2026

Bei Soll-Versteuerung: USt-Schuld in UStVA Dezember 2025
Bei Ist-Versteuerung: USt-Schuld in UStVA Januar 2026
```

---

## 10. Weitere regelmäßige Aktivitäten

### 10.1 Anlagenbuchhaltung

#### Zugangsbuchungen

**SKR03:**
```
Kauf Büromöbel 5.000 EUR netto:
Soll 0420 Betriebs- und Geschäftsausstattung  5.000,00 EUR
Soll 1576 Abziehbare Vorsteuer 19%              950,00 EUR
  Haben 1600 Verbindlichkeiten LuL            5.950,00 EUR

Anlagespiegel: Zugang 5.000 EUR
```

**SKR04:**
```
Kauf Büromöbel 5.000 EUR netto:
Soll 0420 Betriebs- und Geschäftsausstattung  5.000,00 EUR
Soll 1406 Abziehbare Vorsteuer 19%              950,00 EUR
  Haben 1600 Verbindlichkeiten LuL            5.950,00 EUR

Anlagespiegel: Zugang 5.000 EUR
```

#### Abgangsbuchungen

Verkauf PKW (Anschaffungskosten 30.000 EUR, kumulierte AfA 20.000 EUR, Restbuchwert 10.000 EUR)
Verkaufspreis: 12.000 EUR

**SKR03:**
```
Soll 1400 Forderungen LuL                     14.280,00 EUR
  Haben 2125 Erlöse Anlagenabgänge            12.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                  2.280,00 EUR

Soll 0480 Kumulierte AfA Fuhrpark             20.000,00 EUR
Soll 2150 Anlagenabgänge (Buchwert)           10.000,00 EUR
  Haben 0520 Fuhrpark                         30.000,00 EUR

Ergebnis: Buchgewinn 2.000 EUR (Verkaufspreis 12.000 - Restbuchwert 10.000)
```

**SKR04:**
```
Soll 1200 Forderungen LuL                     14.280,00 EUR
  Haben 2125 Erlöse Anlagenabgänge            12.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                  2.280,00 EUR

Alternativ (direkt gegen Anlagekonto ohne kumulierte AfA):
Soll 2150 Anlagenabgänge (Buchwert)           10.000,00 EUR
  Haben 0520 Fuhrpark                         10.000,00 EUR

Oder mit kumulierter AfA:
Soll 0350 Kumulierte AfA Fuhrpark             20.000,00 EUR
Soll 2150 Anlagenabgänge (Buchwert)           10.000,00 EUR
  Haben 0520 Fuhrpark                         30.000,00 EUR

Ergebnis: Buchgewinn 2.000 EUR (Verkaufspreis 12.000 - Restbuchwert 10.000)
```

#### Anlagenspiegel (Pflicht für Jahresabschluss)

| Anlageklasse | AHK 01.01. | Zugänge | Abgänge | AHK 31.12. | Kum. AfA 01.01. | AfA des Jahres | Kum. AfA 31.12. | Restbuchwert |
|--------------|-----------|---------|---------|-----------|----------------|---------------|----------------|--------------|
| Grundstücke  | 500.000   | 0       | 0       | 500.000   | 0              | 0             | 0              | 500.000      |
| Gebäude      | 1.000.000 | 0       | 0       | 1.000.000 | 150.000        | 30.000        | 180.000        | 820.000      |
| Maschinen    | 200.000   | 50.000  | 30.000  | 220.000   | 80.000         | 25.000        | 75.000         | 145.000      |
| Fuhrpark     | 150.000   | 35.000  | 30.000  | 155.000   | 70.000         | 20.000        | 60.000         | 95.000       |
| BGA          | 80.000    | 10.000  | 5.000   | 85.000    | 40.000         | 8.000         | 43.000         | 42.000       |
| **Summe**    | **1.930.000** | **95.000** | **65.000** | **1.960.000** | **340.000** | **83.000** | **358.000** | **1.602.000** |

### 10.2 Lohn- und Gehaltsbuchung

#### Gehaltsabrechnung-Workflow
1. Zeiterfassung (Arbeitszeiten, Urlaub, Krankheit)
2. Lohnabrechnung erstellen (DATEV, Lexware, Sage o.ä.)
3. Lohn-/Gehaltsjournal erhalten
4. Buchung in Finanzbuchhaltung
5. Überweisung Nettolöhne an Mitarbeiter
6. Abführung Lohnsteuer und SV an FA/Krankenkassen

#### Buchungssätze Lohnabrechnung

**Bruttolohn/Gehalt**

SKR03:
```
Soll 4120 Gehälter                          50.000,00 EUR (Brutto)
  Haben 1740 Verbindlichkeiten Lohnsteuer    8.500,00 EUR
  Haben 1741 Verbindlichkeiten Solidaritätszuschlag  467,50 EUR (wenn anwendbar)
  Haben 1742 Verbindlichkeiten Kirchensteuer   765,00 EUR (wenn anwendbar)
  Haben 1750 Verbindlichkeiten SV (AN-Anteil)  10.000,00 EUR (ca. 20% Brutto)
  Haben 1730 Verbindlichkeiten Nettolöhne     30.267,50 EUR

Arbeitgeberanteil Sozialversicherung (ca. 20% Brutto):
Soll 4130 Gesetzliche soziale Aufwendungen   10.000,00 EUR
  Haben 1755 Verbindlichkeiten SV (AG-Anteil) 10.000,00 EUR
```

SKR04:
```
Soll 6000 Gehälter                          50.000,00 EUR (Brutto)
  Haben 1740 Verbindlichkeiten Lohnsteuer    8.500,00 EUR
  Haben 1741 Verbindlichkeiten Solidaritätszuschlag  467,50 EUR (wenn anwendbar)
  Haben 1742 Verbindlichkeiten Kirchensteuer   765,00 EUR (wenn anwendbar)
  Haben 1750 Verbindlichkeiten SV (AN-Anteil)  10.000,00 EUR (ca. 20% Brutto)
  Haben 1730 Verbindlichkeiten Nettolöhne     30.267,50 EUR

Arbeitgeberanteil Sozialversicherung (ca. 20% Brutto):
Soll 6100 Gesetzliche soziale Aufwendungen   10.000,00 EUR
  Haben 1755 Verbindlichkeiten SV (AG-Anteil) 10.000,00 EUR
```

**Auszahlung Nettolohn**

SKR03:
```
Soll 1730 Verbindlichkeiten Nettolöhne      30.267,50 EUR
  Haben 1200 Bank                           30.267,50 EUR
```

SKR04:
```
Soll 1730 Verbindlichkeiten Nettolöhne      30.267,50 EUR
  Haben 1800 Bank                           30.267,50 EUR
```

**Abführung Lohnsteuer an Finanzamt (monatlich)**

SKR03:
```
Soll 1740 Verbindlichkeiten Lohnsteuer       8.500,00 EUR
Soll 1741 Verbindlichkeiten Soli               467,50 EUR
Soll 1742 Verbindlichkeiten Kirchensteuer      765,00 EUR
  Haben 1200 Bank                            9.732,50 EUR

Fälligkeit: 10. des Folgemonats
```

SKR04:
```
Soll 1740 Verbindlichkeiten Lohnsteuer       8.500,00 EUR
Soll 1741 Verbindlichkeiten Soli               467,50 EUR
Soll 1742 Verbindlichkeiten Kirchensteuer      765,00 EUR
  Haben 1800 Bank                            9.732,50 EUR

Fälligkeit: 10. des Folgemonats
```

**Abführung Sozialversicherung an Krankenkassen (monatlich)**

SKR03:
```
Soll 1750 Verbindlichkeiten SV (AN-Anteil)  10.000,00 EUR
Soll 1755 Verbindlichkeiten SV (AG-Anteil)  10.000,00 EUR
  Haben 1200 Bank                           20.000,00 EUR

Fälligkeit: Drittletzter Bankarbeitstag des Monats
```

SKR04:
```
Soll 1750 Verbindlichkeiten SV (AN-Anteil)  10.000,00 EUR
Soll 1755 Verbindlichkeiten SV (AG-Anteil)  10.000,00 EUR
  Haben 1800 Bank                           20.000,00 EUR

Fälligkeit: Drittletzter Bankarbeitstag des Monats
```

#### Lohnsteuer-Anmeldung (monatlich/quartalsweise)
- Elektronisch via ELSTER
- Frist: 10. des Folgemonats
- Bei Quartalszahlern: Lohnsteuer-Anmeldung quartalsweise
- Elektronische Lohnsteuerbescheinigung (ELStAM) für Arbeitnehmer bis 28.02. des Folgejahres

### 10.3 Reisekosten und Bewirtung

#### Reisekostenabrechnung (2025 - aktuelle Werte)

**Verpflegungsmehraufwand (Inlandsreisen):**
- Abwesenheit 8-24 Stunden: 14 EUR
- Abwesenheit über 24 Stunden (pro Kalendertag): 28 EUR
- An- und Abreisetag: jeweils 14 EUR

**Verpflegungsmehraufwand (Auslandsreisen):**
- Länderspezifisch (z.B. Schweiz: 58 EUR/Tag, Österreich: 42 EUR/Tag)
- Liste vom BMF jährlich veröffentlicht

**Übernachtungskosten:**
- Inland: tatsächliche Kosten (mit Beleg)
- Ausland: tatsächliche Kosten oder Pauschale nach Länderliste

**Fahrtkosten:**
- PKW: 0,30 EUR/km (Dienstreise) - steuerfrei
- Öffentliche Verkehrsmittel: Tatsächliche Kosten (Belege erforderlich)

Buchung Reisekosten (Inland, 2 Tage):
```
Verpflegungsmehraufwand: 2 × 28 EUR = 56 EUR
Hotelübernachtung: 150 EUR + 19% USt = 178,50 EUR
Fahrtkosten PKW: 500 km × 0,30 EUR = 150 EUR
```

SKR03:
```
Soll 4670 Reisekosten Arbeitnehmer          356,00 EUR
Soll 1576 Abziehbare Vorsteuer 19%           28,50 EUR (nur Hotel)
  Haben 1730 Verbindlichkeiten Nettolöhne   234,50 EUR (Erstattung AN)
  Haben 1600 Verbindlichkeiten LuL          150,00 EUR (Hotelrechnung zahlen)

Hinweis: Verpflegungsmehraufwand und km-Pauschale sind umsatzsteuerfrei
```

SKR04:
```
Soll 6630 Reisekosten Arbeitnehmer          356,00 EUR
Soll 1406 Abziehbare Vorsteuer 19%           28,50 EUR (nur Hotel)
  Haben 1730 Verbindlichkeiten Nettolöhne   234,50 EUR (Erstattung AN)
  Haben 1600 Verbindlichkeiten LuL          150,00 EUR (Hotelrechnung zahlen)

Hinweis: Verpflegungsmehraufwand und km-Pauschale sind umsatzsteuerfrei
```

#### Bewirtungskosten (§ 4 Abs. 5 Nr. 2 EStG)

**Abzugsfähigkeit:**
- Geschäftliche Bewirtung: 70% steuerlich absetzbar
- Private Bewirtung: Nicht absetzbar
- Aufzeichnungspflicht: Bewirtungsbeleg mit Anlass, Teilnehmern, Ort, Datum

Geschäftsessen mit Kunde: 200 EUR netto + 38 EUR USt = 238 EUR

SKR03:
```
Soll 4650 Bewirtungskosten                   140,00 EUR (70% von 200)
Soll 4654 Nicht abziehbare Bewirtungskosten   60,00 EUR (30% von 200)
Soll 1576 Abziehbare Vorsteuer 19%            26,60 EUR (70% von 38)
Soll 1571 Nicht abziehbare Vorsteuer           11,40 EUR (30% von 38)
  Haben 1200 Bank                            238,00 EUR
```

SKR04:
```
Soll 6640 Bewirtungskosten                   140,00 EUR (70% von 200)
Soll 6644 Nicht abziehbare Bewirtungskosten   60,00 EUR (30% von 200)
Soll 1406 Abziehbare Vorsteuer 19%            26,60 EUR (70% von 38)
Soll 1401 Nicht abziehbare Vorsteuer           11,40 EUR (30% von 38)
  Haben 1800 Bank                            238,00 EUR
```

```
Wichtig: Bewirtungsbeleg muss folgende Angaben enthalten:
- Ort, Tag der Bewirtung
- Teilnehmer (Namen)
- Anlass der Bewirtung
- Bewirtungskosten (Höhe)
- Unterschrift des Gastgebers
```

### 10.4 Privatentnahmen/-einlagen (Einzelunternehmen/Personengesellschaften)

**SKR03:**
```
Privatentnahme (Geld):
Soll 1800 Privatentnahmen allgemein          5.000,00 EUR
  Haben 1200 Bank                            5.000,00 EUR

Privatentnahme (Ware):
Soll 1810 Privatentnahmen Waren              1.000,00 EUR
Soll 1776 Umsatzsteuer 19%                     190,00 EUR
  Haben 8910 Warenentnahme Eigenverbrauch    1.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                  190,00 EUR

Privateinlage (Geld):
Soll 1200 Bank                              10.000,00 EUR
  Haben 1880 Privateinlagen                 10.000,00 EUR

Privatentnahmen/-einlagen werden im Jahresabschluss über das Eigenkapital (Konto 2100) abgeschlossen.
```

**SKR04:**
```
Privatentnahme (Geld):
Soll 2100 Privatentnahmen allgemein          5.000,00 EUR
  Haben 1800 Bank                            5.000,00 EUR

Privatentnahme (Ware):
Soll 2110 Privatentnahmen Waren              1.000,00 EUR
Soll 1776 Umsatzsteuer 19%                     190,00 EUR
  Haben 4910 Warenentnahme Eigenverbrauch    1.000,00 EUR
  Haben 1776 Umsatzsteuer 19%                  190,00 EUR

Privateinlage (Geld):
Soll 1800 Bank                              10.000,00 EUR
  Haben 2130 Privateinlagen                 10.000,00 EUR

Privatentnahmen/-einlagen werden im Jahresabschluss über das Eigenkapital (Konto 2000) abgeschlossen.
```

### 10.5 Kredite und Darlehen

**SKR03:**
```
Aufnahme Bankdarlehen (z.B. 100.000 EUR):
Soll 1200 Bank                             100.000,00 EUR
  Haben 0640 Verbindlichkeiten gegenüber Kreditinstituten  100.000,00 EUR

Tilgung und Zinsen (monatliche Rate 1.500 EUR, davon 500 EUR Zinsen, 1.000 EUR Tilgung):
Soll 0640 Verbindlichkeiten Kreditinstitute  1.000,00 EUR (Tilgung)
Soll 4910 Zinsaufwendungen                     500,00 EUR (Zinsen)
  Haben 1200 Bank                            1.500,00 EUR

Disagio (Damnum) bei Darlehensaufnahme:
Bei Auszahlung 95.000 EUR, Rückzahlung 100.000 EUR:
Soll 1200 Bank                              95.000,00 EUR
Soll 0960 Disagio                            5.000,00 EUR (aktivieren)
  Haben 0640 Verbindlichkeiten Kreditinstitute  100.000,00 EUR

Disagio-Abschreibung über Laufzeit (z.B. 5 Jahre):
Soll 4910 Zinsaufwendungen                   1.000,00 EUR
  Haben 0960 Disagio                         1.000,00 EUR
```

**SKR04:**
```
Aufnahme Bankdarlehen (z.B. 100.000 EUR):
Soll 1800 Bank                             100.000,00 EUR
  Haben 0640 Verbindlichkeiten gegenüber Kreditinstituten  100.000,00 EUR

Tilgung und Zinsen (monatliche Rate 1.500 EUR, davon 500 EUR Zinsen, 1.000 EUR Tilgung):
Soll 0640 Verbindlichkeiten Kreditinstitute  1.000,00 EUR (Tilgung)
Soll 7320 Zinsaufwendungen                     500,00 EUR (Zinsen)
  Haben 1800 Bank                            1.500,00 EUR

Disagio (Damnum) bei Darlehensaufnahme:
Bei Auszahlung 95.000 EUR, Rückzahlung 100.000 EUR:
Soll 1800 Bank                              95.000,00 EUR
Soll 0980 Disagio                            5.000,00 EUR (aktivieren)
  Haben 0640 Verbindlichkeiten Kreditinstitute  100.000,00 EUR

Disagio-Abschreibung über Laufzeit (z.B. 5 Jahre):
Soll 7320 Zinsaufwendungen                   1.000,00 EUR
  Haben 0980 Disagio                         1.000,00 EUR
```

### 10.6 GoBD-konforme Verfahrensdokumentation

**Pflichtinhalte (§ 146 AO, § 147 AO):**
1. Allgemeine Beschreibung
   - Organisationsstruktur (Buchhaltung, Prozesse)
   - IT-Landschaft (Software, Schnittstellen)
   - Datensicherung und -wiederherstellung

2. Anwenderdokumentation
   - Bedienungsanleitungen (Buchhaltungssoftware, DMS)
   - Zugriffsrechte und Berechtigungskonzept
   - Schulungsunterlagen

3. Technische Systemdokumentation
   - Systemarchitektur (Server, Datenbanken)
   - Schnittstellen (z.B. DATEV, EBICS)
   - Versionsstände Software

4. Betriebsdokumentation
   - Prozessbeschreibungen (Eingangsrechnung bis Zahlung)
   - Workflow-Diagramme
   - Kontrollen und Freigaben

5. Änderungsmanagement
   - Versionshistorie
   - Änderungsprotokoll (wer, wann, was)

**Update-Pflicht:**
- Bei Prozessänderungen
- Bei Software-Wechsel
- Bei Organisationsänderungen
- Mindestens jährliche Überprüfung empfohlen

---

## 11. Digitalisierung und Automatisierung für Odoo V19

### 11.1 Automatisierungspotenziale (KI/RPA)

#### Hochautomatisierbar (>80% Automatisierung möglich)
- Belegscannen und OCR-Texterkennung
- Rechnungsnummer-Erkennung und OP-Zuordnung
- Bankkontenabstimmung mit automatischem Matching
- DATEV-Export und E-Bilanz-Erstellung
- Standardbuchungen (wiederkehrende Rechnungen)
- Mahnläufe nach Regelwerk
- Einfache Abschreibungsläufe (linear, nach Tabelle)

#### Mittelautomatisierbar (50-80% Automatisierung möglich)
- Kontierung von Eingangsrechnungen (mit KI-Vorschlag)
- Zahlungslauf-Vorbereitung (Vorschlag, manuelle Freigabe)
- Periodenabgrenzungen (automatische Erkennung wiederkehrender Fälle)
- USt-Voranmeldung (Datenaggregation automatisch, Prüfung manuell)
- Kostenzuordnung nach Regeln

#### Geringautomatisierbar (20-50% Automatisierung möglich)
- Komplexe Sachverhalte (z.B. Reverse-Charge-Prüfung)
- Rückstellungsbewertung (Schätzungen erforderlich)
- Einzelfallprüfungen (z.B. Forderungsabschreibung)
- Sonderposten und außergewöhnliche Geschäftsvorfälle
- Verhandlungen mit Kunden/Lieferanten (Skonto, Reklamationen)

#### Nicht automatisierbar (manuelle Entscheidung erforderlich)
- Strategische Entscheidungen (z.B. Bilanzpolitik)
- Vertragsverhandlungen
- Rechtsberatung/Steuerberatung
- Außergewöhnliche Geschäftsvorfälle
- Krisensituationen (Insolvenz, Liquiditätsengpass)

### 11.2 Integration mit Odoo V19

**Odoo-Module für Buchhaltung:**
- `account`: Finanzbuchhaltung (Haupt- und Nebenbuch)
- `account_accountant`: Erweiterte Buchhaltungsfunktionen
- `account_asset`: Anlagenbuchhaltung
- `account_payment`: Zahlungsverkehr
- `account_bank_statement`: Bankauszugsimport
- `l10n_de`: Deutsche Lokalisierung (SKR03/04, UStVA, GoBD)
- `l10n_de_skr03`: SKR03 Kontenrahmen
- `l10n_de_skr04`: SKR04 Kontenrahmen
- `l10n_de_reports`: Deutsche Steuerberichte (UStVA, ZM)

**Automatisierungsansätze:**
1. **OCR-Integration**: Automatische Beleglesung (Odoo OCR oder externe API wie Mindee, Amazon Textract)
2. **KI-Kontierungsvorschlag**: ML-Modell trainiert auf historischen Buchungen
3. **Regelbasierte Kontierung**: Automatische Zuordnung nach Kreditor/Debitor und Textmustern
4. **SEPA-Export**: Automatischer Zahlungslauf via SEPA-XML
5. **DATEV-Schnittstelle**: Export nach DATEV ASCII (für Steuerberater)
6. **ELSTER-Integration**: Automatischer Upload USt-Voranmeldung
7. **E-Mail-Parsing**: Eingangsrechnungen aus E-Mail-Postfach automatisch importieren (XRechnung, ZUGFeRD, PDF)

### 11.3 Datenmodell und Workflows

**Kernentitäten in Odoo:**
- `account.move`: Buchungssatz (Journal Entry)
- `account.move.line`: Buchungszeile (Journal Item)
- `account.account`: Sachkonto (Chart of Account)
- `account.journal`: Buchungsjournal (z.B. Bank, Kasse, Einkauf, Verkauf)
- `account.payment`: Zahlung
- `account.bank.statement`: Kontoauszug
- `res.partner`: Geschäftspartner (Debitor/Kreditor)

**Beispiel-Workflow Eingangsrechnung (automatisiert):**
1. E-Mail mit PDF-Rechnung kommt an
2. Odoo-Mailgateway erfasst E-Mail
3. OCR extrahiert Daten: Lieferant, Betrag, Datum, Rechnungsnummer
4. KI schlägt Kontierung vor (z.B. Konto 3400 Wareneingang, Kostenstelle 100)
5. System erstellt Draft-Buchung in Odoo (`account.move` Status "draft")
6. Manuelle Prüfung und Freigabe durch Buchhalter (oder automatisch bei hoher Konfidenz)
7. Buchung wird gepostet (Status "posted")
8. Offener Posten wird angelegt
9. Bei Fälligkeit: Automatischer Zahlungsvorschlag
10. Zahlung via SEPA-Export an Bank
11. Bankstatement-Import und automatisches Matching
12. OP wird ausgeglichen

---

## 12. Checklisten und Vorlagen

### 12.1 Tägliche Checkliste Buchhaltung

**Morgens:**
- [ ] Posteingang sichten (physisch und E-Mail)
- [ ] Bankauszüge abrufen und prüfen
- [ ] Zahlungseingänge Debitoren zuordnen
- [ ] Dringliche Zahlungen identifizieren (Skontofrist, Mahnungen)
- [ ] Liquiditätsübersicht erstellen

**Tagsüber:**
- [ ] Eingangsrechnungen scannen, prüfen, kontieren, freigeben
- [ ] Ausgangsrechnungen erstellen und versenden
- [ ] Offene Posten abgleichen und buchen
- [ ] Zahlungslauf vorbereiten (bei Bedarf)
- [ ] Zahlungen ausführen und buchen
- [ ] Lastschriftrückgaben bearbeiten
- [ ] Rückfragen Debitoren/Kreditoren bearbeiten

**Abends:**
- [ ] Alle Tagesbuchungen auf Vollständigkeit prüfen
- [ ] Kassensturz (falls Bargeldverkehr)
- [ ] Offene Workflows schließen oder dokumentieren
- [ ] Ticketliste aktualisieren
- [ ] Backup-Status prüfen

### 12.2 Wöchentliche Checkliste

- [ ] OP-Liste Debitoren prüfen (überfällige Forderungen)
- [ ] Mahnläufe auslösen (nach Mahnplan)
- [ ] OP-Liste Kreditoren prüfen (verpasste Skonti vermeiden)
- [ ] Bankkonten vollständig abgestimmt
- [ ] Kostenstellen-Reports an Abteilungsleiter
- [ ] Liquiditätsplanung aktualisieren (4-Wochen-Forecast)
- [ ] Offene Klärfälle bearbeiten (unklare Zahlungen, fehlende Belege)

### 12.3 Monatsabschluss-Checkliste

- [ ] **Vorbereitung (laufend)**
  - [ ] Alle Belege erfasst
  - [ ] Bank- und Kassenabstimmung
  - [ ] OP-Listen abgestimmt

- [ ] **Abschlussbuchungen**
  - [ ] Periodenabgrenzungen (ARAP, PRAP, Sonstige Ford./Verb.)
  - [ ] Rückstellungen dotieren/auflösen
  - [ ] Abschreibungen (AfA) buchen
  - [ ] Gehälter/Löhne buchen (inkl. AG-Anteil SV)

- [ ] **Kontrollen**
  - [ ] Sachkonten auf Plausibilität prüfen
  - [ ] Vorsteuer-/Umsatzsteuerkonten abstimmen
  - [ ] Kostenstellen abgleichen
  - [ ] SUSA erstellen und prüfen

- [ ] **Reporting**
  - [ ] BWA erstellen
  - [ ] Liquiditätsreport
  - [ ] Kostenstellenbericht
  - [ ] Management-Report

- [ ] **Umsatzsteuer (bei Monatszahlern)**
  - [ ] UStVA erstellen und prüfen
  - [ ] UStVA via ELSTER übermitteln
  - [ ] Zahllast buchen und überweisen

- [ ] **Abschluss**
  - [ ] Monat in System schließen (Periode sperren)
  - [ ] Berichte archivieren (GoBD-konform)

---

## 13. Wichtige Fristen und Termine

### 13.1 Regelmäßige Abgabetermine

| Vorgang | Rhythmus | Frist | Bemerkung |
|---------|----------|-------|-----------|
| Umsatzsteuer-Voranmeldung | Monatlich/Quartalsweise | 10. des Folgemonats | Mit DFV: 10. des übernächsten Monats |
| Lohnsteuer-Anmeldung | Monatlich/Quartalsweise | 10. des Folgemonats | |
| Sozialversicherung | Monatlich | Drittletzter Bankarbeitstag | Zahlung an Krankenkassen |
| Zusammenfassende Meldung | Monatlich/Quartalsweise | 25. des Folgemonats | Bei ig Umsätzen |
| Umsatzsteuerjahreserklärung | Jährlich | 31.07. des Folgejahres | Mit Steuerberater: 28.02. des übernächsten Jahres |
| E-Bilanz | Jährlich | 31.07. des Folgejahres | Mit Steuerberater: 28.02. des übernächsten Jahres |
| Gewerbesteuererklärung | Jährlich | 31.07. des Folgejahres | Mit Steuerberater: verlängert |
| Körperschaftsteuererklärung | Jährlich | 31.07. des Folgejahres | Kapitalgesellschaften |
| Offenlegung Jahresabschluss | Jährlich | 12 Monate nach Bilanzstichtag | Bundesanzeiger (Kapitalgesellschaften) |
| Jahresmeldung SV | Jährlich | 15.02. des Folgejahres | Meldung Vorjahres-Entgelte |
| Lohnsteuerbescheinigung | Jährlich | 28.02. des Folgejahres | Elektronisch (ELStAM) |

### 13.2 Aufbewahrungsfristen (Übersicht)

| Unterlagentyp | Frist | Rechtsgrundlage | Beginn |
|---------------|-------|-----------------|--------|
| Bücher, Inventare, Jahresabschlüsse | 10 Jahre | § 147 Abs. 3 AO | Ende des Kalenderjahres |
| Buchungsbelege | 10 Jahre | § 147 Abs. 3 AO | Ende des Kalenderjahres |
| Rechnungen (Ein- und Ausgang) | 10 Jahre | § 147 Abs. 3 AO, § 14b UStG | Ende des Kalenderjahres |
| Geschäftsbriefe | 6 Jahre | § 147 Abs. 4 AO | Ende des Kalenderjahres |
| Lohnunterlagen | 6 Jahre | § 147 Abs. 4 AO | Ende des Kalenderjahres |
| Steuerunterlagen | 6-10 Jahre | Je nach Art | Ende des Kalenderjahres |
| Gesellschaftsverträge | Unbegrenzt | Handelsrecht | - |
| Arbeitsverträge | 3 Jahre nach Ende | § 195 BGB | - |

---

## Anhang A: Kontenrahmen SKR03 (Auszug wichtigste Konten)

**Anlagevermögen (0xxx):**
- 0027 Gebäude auf eigenem Grund und Boden
- 0420 Betriebs- und Geschäftsausstattung
- 0520 Fuhrpark
- 0480 Kumulierte Abschreibungen (gegen Anlagekonto)

**Umlaufvermögen (1xxx):**
- 1000 Kasse
- 1200 Bank
- 1400 Forderungen aus Lieferungen und Leistungen
- 1576 Abziehbare Vorsteuer 19%
- 1571 Abziehbare Vorsteuer 7%

**Eigenkapital (2xxx):**
- 2100 Gezeichnetes Kapital (Stammkapital bei GmbH)
- 2120 Kapitalrücklage
- 2130 Gewinnrücklagen
- 2150 Bilanzgewinn/-verlust

**Fremdkapital (0xxx/1xxx):**
- 0640 Verbindlichkeiten gegenüber Kreditinstituten
- 1600 Verbindlichkeiten aus Lieferungen und Leistungen
- 1710 Sonstige Verbindlichkeiten
- 1740 Verbindlichkeiten aus Lohnsteuer
- 1776 Umsatzsteuer 19%
- 1771 Umsatzsteuer 7%
- 1781 Verrechnungskonto USt

**Warenkonten (3xxx):**
- 3400 Wareneingang 19% Vorsteuer
- 3800 Wareneingang 7% Vorsteuer
- 3980 Bestand Handelswaren (Schlussbestand)

**Kostenkonten (4xxx/6xxx/7xxx):**
- 4120 Gehälter
- 4130 Gesetzliche soziale Aufwendungen
- 4260 Strom, Gas, Wasser
- 4360 Versicherungen
- 4610 Werbekosten
- 4670 Reisekosten Arbeitnehmer
- 4830 AfA auf Sachanlagen
- 4910 Zinsaufwendungen

**Erlöskonten (8xxx):**
- 8400 Erlöse 19% USt
- 8300 Erlöse 7% USt
- 8338 Erlöse innergemeinschaftliche Lieferungen
- 8336 Erlöse Ausfuhrlieferungen Drittland

---

## Anhang B: Wichtige Gesetzesgrundlagen

- **HGB** - Handelsgesetzbuch: Buchführungs- und Bilanzierungspflichten
- **AO** - Abgabenordnung: §§ 140-148 (Buchführungs- und Aufbewahrungspflichten)
- **UStG** - Umsatzsteuergesetz: §§ 1-28 (Umsatzsteuerberechnung, Vorsteuerabzug)
- **EStG** - Einkommensteuergesetz: §§ 4-7 (Gewinnermittlung, Betriebsausgaben)
- **KStG** - Körperschaftsteuergesetz: §§ 1-34 (Besteuerung Kapitalgesellschaften)
- **GewStG** - Gewerbesteuergesetz: §§ 2-11 (Gewerbesteuer-Berechnung)
- **GoBD** - Grundsätze zur ordnungsmäßigen Führung und Aufbewahrung von Büchern, Aufzeichnungen und Unterlagen in elektronischer Form sowie zum Datenzugriff

---

## Anhang C: Nützliche Links und Ressourcen

**Behörden:**
- Bundesministerium der Finanzen (BMF): https://www.bundesfinanzministerium.de
- ELSTER (Elektronische Steuererklärung): https://www.elster.de
- Bundeszentralamt für Steuern (BZSt): https://www.bzst.de (USt-IdNr-Prüfung)
- Bundesanzeiger: https://www.bundesanzeiger.de (Offenlegung Jahresabschluss)

**Fachorganisationen:**
- DATEV eG: https://www.datev.de
- Steuerberaterverband: https://www.dstv.de
- Wirtschaftsprüferkammer: https://www.wpk.de

**Software:**
- Odoo: https://www.odoo.com
- DATEV: https://www.datev.de
- Lexware: https://www.lexware.de
- Sage: https://www.sage.com/de-de

---

**Erstellt für:** Bookkeeping AI Project (Odoo V19)
**Stand:** Dezember 2025
**Version:** 1.0
**Autor:** KI-Bilanzbuchhalter (Claude)

---

## Hinweis

Diese Dokumentation stellt eine allgemeine Übersicht dar und ersetzt keine individuelle steuerliche oder rechtliche Beratung durch einen Steuerberater oder Rechtsanwalt. Alle Angaben sind nach bestem Wissen zusammengestellt, aber ohne Gewähr. Gesetzliche Regelungen können sich ändern - bitte prüfen Sie stets die Aktualität der Informationen.

Bei Unklarheiten oder komplexen Sachverhalten wenden Sie sich bitte an Ihren Steuerberater oder Wirtschaftsprüfer.