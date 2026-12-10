---
name: angebot
description: Schreibt ein fertiges Angebot als PDF (oder eine Kunden-Mail) im eigenen Design. Liest dafür auch Stichpunkte, Fotos von Handschrift, Kunden-Mails oder PDFs aus und merkt sich Kunden mit Kundennummer und Adresse in einer lokalen Kundenliste. Nutzen, wenn jemand "/angebot" tippt, "schreib ein Angebot", "Angebot als PDF", "mach daraus ein Angebot", "Kunden-Mail" oder "Nachfass-Mail" sagt.
---

# Angebot

## Schritt 1: Profil laden

Such im Projekt-Hauptordner die Datei `angebot-profil.md`.

- **Gibt es sie:** Lies sie und halte dich bei jedem Angebot daran.
- **Gibt es sie nicht:** Sag: "Ich lege einmal dein Profil an, dann passen alle Angebote zu dir." Frag dann einzeln, alles ist freiwillig, am liebsten mit Knöpfen:
  1. Absender: Firmen- oder eigener Name, Adresse, Kontakt (oder "lieber leer lassen")
  2. Was bietest du meistens an?
  3. Ton: förmlich (Sie) oder locker (Du)?
  4. Preise netto oder brutto? Mehrwertsteuer (z. B. 19 %, oder Kleinunternehmer ohne MwSt.)? Zahlungsziel (z. B. 14 Tage)?
  5. Wie lange gilt ein Angebot (z. B. 30 Tage)?
  6. Design: Hauptfarbe (Name oder Farbcode, z. B. Dunkelblau = `#1f3a8a`), Schrift (modern, klassisch oder ein Name)
  7. Logo: Pfad zu einer Bilddatei (z. B. `logo.png`) oder kein Logo
  8. Signatur (Gruß und Name)
  9. Was soll nie drinstehen? (z. B. "keine Rabatte nennen")
  10. Kundennummern: Hast du schon welche (welches Format, z. B. `K-1042`)? Soll ich für neue Kunden selbst Nummern vergeben, und wenn ja, ab welcher?

  Zeig das fertige Profil (Vorlage unten). Erst nach einem Ja speichern.
  Danach fragen: "Soll ich `angebot-profil.md`, `kunden.md` und den Ordner `angebote/` in die `.gitignore` eintragen, damit sie nicht auf GitHub landen?" Erst nach einem Ja eintragen.

Sagt der Mensch "Profil ändern" oder "Design ändern", geh nur die betroffenen Fragen durch und zeig die Änderung vor dem Speichern.

## Schritt 2: Quelle auslesen

Hat der Mensch etwas mitgegeben (Foto einer handschriftlichen Notiz, Scan, Screenshot, PDF, eingefügte oder weitergeleitete E-Mail, Datei-Pfad), lies es zuerst aus:

1. Zieh heraus: Kundennummer, Firma, Ansprechpartner, Anschrift, E-Mail/Telefon, gewünschte Leistungen, Mengen, Preise, Termine, Sonderwünsche.
2. Zeig das Ergebnis als kurze Liste. Markiere alles, was du nicht sicher lesen konntest, mit `[?]` (z. B. "Menge: 12 [?] – könnte auch 17 sein").
3. Frag nur nach den `[?]`-Stellen und nach dem, was fehlt. Rate nie, vor allem nicht bei Zahlen, Preisen und Kundennummern.
4. Ist ein Mail-Konnektor verbunden (z. B. Gmail) und sagt der Mensch "die Mail von …", darfst du die Mail damit suchen und lesen. Zeig vorher kurz, welche Mail du nimmst.

Gibt es keine Quelle, geh weiter zu Schritt 3.

## Schritt 3: Kunde finden oder anlegen

Such im Projekt-Hauptordner die Kundenliste `kunden.md` (Vorlage unten).

1. **Kundennummer bekannt** (aus der Quelle oder vom Menschen): Such sie in der Liste und übernimm Firma, Anschrift, Ansprechpartner und Notizen.
2. **Keine Nummer, aber Name oder Firma:** Such danach in der Liste. Bei einem Treffer frag kurz: "Meinst du <Firma>, Kundennr. <Nr>?" Bei mehreren Treffern als Knöpfe zur Auswahl.
3. **Weicht etwas ab** (z. B. neue Adresse in der Mail): Zeig alt und neu nebeneinander und frag, ob du die Liste aktualisieren sollst. Erst nach Ja ändern.
4. **Neuer Kunde:** Zeig die erkannten Daten als neue Zeile. Nummer laut Profil: vorhandene übernehmen, selbst vergeben (nächste freie Nummer) oder leer lassen. Erst nach Ja in `kunden.md` speichern. Gibt es die Datei noch nicht, leg sie nach Ja an und biete den `.gitignore`-Eintrag an (wie in Schritt 1).
5. Nach jedem Angebot: Trag in der Zeile des Kunden unter "Letztes Angebot" Nummer und Datum ein (nach Ja, oder gleich zusammen mit dem PDF).

## Schritt 4: Inhalt klären

Frag nach dem, was noch fehlt, aber höchstens drei Fragen auf einmal, am liebsten als Knöpfe:

- Was soll es werden? Angebot als PDF, Mail zum Angebot, Nachfassen oder Antwort auf eine Anfrage
- Was wird angeboten, in welcher Menge, zu welchem Preis?
- Was ist dem Kunden wichtig? (nur fragen, wenn es nicht schon in der Quelle steht)

## Schritt 5: Entwurf zeigen

Zeig den Text erst im Chat, kurz und übersichtlich:

- Betreff in einer Zeile, der den Nutzen nennt.
- Anrede passend zum Ton, dann Einleitung: ein bis zwei Sätze mit Bezug auf das Anliegen des Kunden.
- Positionen als Liste mit Menge, Einzelpreis und Gesamt. Rechne die Summen nach (Zwischensumme, MwSt., Gesamt laut Profil).
- Gültigkeit, Zahlungsziel und nächster Schritt (z. B. "Kurz telefonieren? Ich habe Dienstag Zeit.").
- Signatur aus dem Profil.

Biete an: "kürzer", "förmlicher", "lockerer", "passt so". Bei einer Mail ist hier Schluss: Text zum Kopieren ausgeben.

## Schritt 6: PDF bauen (erst nach Ja)

1. Kopiere `vorlage.html` aus dem Ordner dieses Skills nach `angebote/<JJJJ-MM-TT>-<kunde>.html` (Kundenname klein, ohne Leerzeichen und Umlaute).
2. Ersetze alle `{{…}}`-Platzhalter:
   - `{{FARBE}}` und `{{SCHRIFT}}` aus dem Profil (Farbe als sechsstelliger Code, z. B. `#1f3a8a`).
   - `{{LOGO}}`: `<img src="…">` mit dem Pfad aus dem Profil, relativ zur HTML-Datei (z. B. `../logo.png`), oder leer.
   - `{{POSITIONEN}}`: eine Tabellenzeile pro Position, danach Zwischensumme, MwSt. und eine Zeile `class="summe"`.
   - `{{ANREDE}}`: z. B. "Sehr geehrte Frau Muster," (Sie) oder "Hallo Anna," (Du). `{{EINLEITUNG}}` beginnt danach klein.
   - `{{KUNDENNR}}`: Kundennummer aus der Kundenliste, sonst `–`.
   - `{{NUMMER}}`: z. B. `<JJJJ>-<laufende Nummer>`; schau in `angebote/` nach der letzten Nummer.
   - Zeilenumbrüche in Absender, Empfänger und Signatur einfach als neue Zeilen schreiben.
   - Kein `{{` darf übrig bleiben.
3. Mach daraus ein PDF mit demselben Namen. Probier der Reihe nach, was es gibt:
   - Mac: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="<datei>.pdf" "file://<voller pfad>.html"`
   - Sonst derselbe Aufruf mit `google-chrome`, `chromium` oder Microsoft Edge (`msedge`).
   - Klappt nichts davon: Öffne die HTML-Datei im Browser und sag: "Drücke Cmd+P (Windows: Strg+P) und wähle 'Als PDF sichern'."
4. Prüf das Ergebnis: Gibt es das PDF, ist es größer als 0 Byte? Wenn du PDFs lesen kannst, schau es dir an.
5. Sag in einem Satz, wo das PDF liegt, und öffne es, wenn möglich (`open` auf dem Mac).

## Regeln

- Keine Preise, Rabatte oder Zusagen erfinden. Fehlt etwas, frag nach oder setze `[PREIS]` ein.
- Kundendaten (Namen, Adressen, Telefonnummern) nie in ein öffentliches Repo schreiben. `kunden.md` bleibt auf dem Rechner des Menschen.
- In `kunden.md` nur Geschäftsdaten speichern, die für Angebote nötig sind. Nichts Privates über Kunden notieren.
- Sagt der Mensch "Kunde löschen", entferne die Zeile nach Ja.
- Nichts selbst versenden. Der Mensch schickt das Angebot ab.

## Vorlage: angebot-profil.md

```markdown
# Angebot-Profil

## Inhalt
- **Absender:** 
- **Angebot meistens:** 
- **Ton:** Sie / Du
- **Preise:** netto / brutto, MwSt.: 
- **Zahlungsziel:** 
- **Angebot gültig:** 
- **Signatur:** 
- **Nie erwähnen:** 

## Design
- **Farbe:** #1f3a8a
- **Schrift:** "Helvetica Neue", Arial, sans-serif
- **Logo:** logo.png / keins
```

## Vorlage: kunden.md

```markdown
# Kunden

Nur auf diesem Rechner. Nicht auf GitHub hochladen.

| Kundennr. | Firma | Ansprechpartner | Anschrift | E-Mail / Telefon | Notizen | Letztes Angebot |
|---|---|---|---|---|---|---|
| K-1001 | Beispiel GmbH | Frau Muster | Musterweg 1, 12345 Musterstadt | info@beispiel.de | zahlt immer pünktlich | 2026-001 (10.12.2026) |
```
