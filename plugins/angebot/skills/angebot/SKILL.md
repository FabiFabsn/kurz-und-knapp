---
name: angebot
description: Schreibt aus ein paar Stichpunkten ein fertiges Angebot als PDF (oder eine Kunden-Mail), im eigenen Design und passend zum eigenen Profil (Firma, Ton, Zahlungsbedingungen, Farbe, Schrift, Logo, Signatur). Nutzen, wenn jemand "/angebot" tippt, "schreib ein Angebot", "Angebot als PDF", "Kunden-Mail" oder "Nachfass-Mail" sagt.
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

  Zeig das fertige Profil (Vorlage unten). Erst nach einem Ja speichern.
  Danach fragen: "Soll ich `angebot-profil.md` und den Ordner `angebote/` in die `.gitignore` eintragen, damit sie nicht auf GitHub landen?" Erst nach einem Ja eintragen.

Sagt der Mensch "Profil ändern" oder "Design ändern", geh nur die betroffenen Fragen durch und zeig die Änderung vor dem Speichern.

## Schritt 2: Inhalt klären

Frag nach dem, was fehlt, aber höchstens drei Fragen auf einmal, am liebsten als Knöpfe:

- Was soll es werden? Angebot als PDF, Mail zum Angebot, Nachfassen oder Antwort auf eine Anfrage
- Was wird angeboten, in welcher Menge, zu welchem Preis?
- Wer ist der Kunde (Firma oder privat), was ist ihm wichtig, welche Anschrift?

## Schritt 3: Entwurf zeigen

Zeig den Text erst im Chat, kurz und übersichtlich:

- Betreff in einer Zeile, der den Nutzen nennt.
- Anrede passend zum Ton, dann Einleitung: ein bis zwei Sätze mit Bezug auf das Anliegen des Kunden.
- Positionen als Liste mit Menge, Einzelpreis und Gesamt. Rechne die Summen nach (Zwischensumme, MwSt., Gesamt laut Profil).
- Gültigkeit, Zahlungsziel und nächster Schritt (z. B. "Kurz telefonieren? Ich habe Dienstag Zeit.").
- Signatur aus dem Profil.

Biete an: "kürzer", "förmlicher", "lockerer", "passt so". Bei einer Mail ist hier Schluss: Text zum Kopieren ausgeben.

## Schritt 4: PDF bauen (erst nach Ja)

1. Kopiere `vorlage.html` aus dem Ordner dieses Skills nach `angebote/<JJJJ-MM-TT>-<kunde>.html` (Kundenname klein, ohne Leerzeichen und Umlaute).
2. Ersetze alle `{{…}}`-Platzhalter:
   - `{{FARBE}}` und `{{SCHRIFT}}` aus dem Profil (Farbe als sechsstelliger Code, z. B. `#1f3a8a`).
   - `{{LOGO}}`: `<img src="…">` mit dem Pfad aus dem Profil, relativ zur HTML-Datei (z. B. `../logo.png`), oder leer.
   - `{{POSITIONEN}}`: eine Tabellenzeile pro Position, danach Zwischensumme, MwSt. und eine Zeile `class="summe"`.
   - `{{ANREDE}}`: z. B. "Sehr geehrte Frau Muster," (Sie) oder "Hallo Anna," (Du). `{{EINLEITUNG}}` beginnt danach klein.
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
- Kundendaten (Namen, Adressen, Telefonnummern) nie in ein öffentliches Repo schreiben.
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
