---
name: angebot
description: Schreibt aus ein paar Stichpunkten ein fertiges Angebot oder eine Kunden-Mail, angepasst an das eigene Profil (Firma, Ton, Zahlungsbedingungen, Signatur). Nutzen, wenn jemand "/angebot" tippt, "schreib ein Angebot", "Kunden-Mail" oder "Nachfass-Mail" sagt.
---

# Angebot

## Schritt 1: Profil laden

Such im Projekt-Hauptordner die Datei `angebot-profil.md`.

- **Gibt es sie:** Lies sie und halte dich bei jedem Angebot daran.
- **Gibt es sie nicht:** Sag: "Ich lege einmal dein Profil an, dann passen alle Angebote zu dir." Frag dann einzeln, alles ist freiwillig:
  1. Firmen- oder Absendername (oder "lieber leer lassen")
  2. Was bietest du meistens an?
  3. Ton: förmlich (Sie) oder locker (Du)?
  4. Preise netto oder brutto? Zahlungsziel (z. B. 14 Tage)?
  5. Wie lange gilt ein Angebot (z. B. 30 Tage)?
  6. Signatur (Gruß und Name)
  7. Was soll nie drinstehen? (z. B. "keine Rabatte nennen")

  Zeig das fertige Profil (Vorlage unten). Erst nach einem Ja speichern.
  Danach fragen: "Soll ich `angebot-profil.md` in die `.gitignore` eintragen, damit sie nicht auf GitHub landet?" Erst nach einem Ja eintragen.

## Schritt 2: Angebot schreiben

1. Frag nach dem, was fehlt, aber höchstens drei Fragen auf einmal, am liebsten als Knöpfe:
   - Was soll es werden? (Angebot, Mail zum Angebot, Nachfassen, Antwort auf eine Anfrage)
   - Was wird angeboten, in welcher Menge, zu welchem Preis?
   - Wer ist der Kunde (Firma oder privat) und was ist ihm wichtig?
2. Schreib einen Entwurf, passend zum Profil:
   - Betreff in einer Zeile, der den Nutzen nennt.
   - Erster Satz: Bezug auf das Anliegen des Kunden.
   - Leistungen als Liste, Preise klar (netto oder brutto laut Profil).
   - Gültigkeit, Zahlungsziel und nächster Schritt (z. B. "Kurz telefonieren? Ich habe Dienstag Zeit.").
   - Signatur aus dem Profil. Kurz halten: lieber eine Seite als zwei.
3. Zeig den Entwurf und biete an: "kürzer", "förmlicher", "lockerer", "als Tabelle".
4. Erst nach einem Ja als Datei speichern (z. B. `angebote/<datum>-<kunde>.md`).

Sagt der Mensch "Profil ändern", geh Schritt 1 noch einmal durch und zeig die Änderung vor dem Speichern.

## Regeln

- Keine Preise, Rabatte oder Zusagen erfinden. Fehlt etwas, frag nach oder setze `[PREIS]` ein.
- Kundendaten (Namen, Adressen, Telefonnummern) nie in ein öffentliches Repo schreiben.
- Nichts selbst versenden. Der Mensch schickt die Mail ab.

## Vorlage: angebot-profil.md

```markdown
# Angebot-Profil

- **Absender:** 
- **Angebot meistens:** 
- **Ton:** Sie / Du
- **Preise:** netto / brutto
- **Zahlungsziel:** 
- **Angebot gültig:** 
- **Signatur:** 
- **Nie erwähnen:** 
```
