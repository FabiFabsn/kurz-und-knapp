# kurz-und-knapp

Skills für Claude Code:

- **`/kurz-und-knapp`:** Claude antwortet kurz, einfach und in Stichpunkten. Auf Wunsch merkt Claude sich den Stil fürs Projekt (in der `CLAUDE.md`).
- **`/angebot`:** Schreibt aus Stichpunkten Angebote als PDF im eigenen Design (Farbe, Schrift, Logo) oder als Kunden-Mail. Liest auch Fotos von Handschrift und E-Mails aus und merkt sich Kunden (Kundennummer, Adresse) in einer Liste `kunden.md`, die nur auf deinem Rechner bleibt. Beim ersten Mal legt Claude ein Profil an (Firma, Ton, Zahlungsbedingungen, Design, Signatur). Es bleibt bei dir und landet nicht in diesem Repo.
- **`/nachtschicht`:** Gib Claude abends einen großen Auftrag: Bauen, Bug oder Recherche (normal oder groß mit Deep Research). Passende Skills wie `tdd`, `code-review`, `diagnosing-bugs` oder `research` nutzt Claude, wenn sie installiert sind. Claude prüft ihn auf Gefahren, plant ihn als Cloud-Aufgabe für die Nacht und teilt die Arbeit auf Subagenten auf (mit dem Plugin 10x-Team, wenn installiert). Morgens liegt ein Pull Request bereit, `/nachtschicht ergebnis` fasst ihn zusammen.
- **`/aufraeumen`:** Fasst in einem Claude-Projekt alle laufenden Threads kurz zusammen, schließt erledigte und startet nach deinem Ja einen frischen Thread. Spart Tokens.

## Installieren

In Claude Code:

```
/plugin marketplace add FabiFabsn/kurz-und-knapp
/plugin install kurz-und-knapp@kurz-und-knapp
/plugin install angebot@kurz-und-knapp
/plugin install nachtschicht@kurz-und-knapp
/plugin install aufraeumen@kurz-und-knapp
```

## Automatisch aktuell bleiben

Einmal einschalten: In Claude Code `/plugin` öffnen, dann „Marketplaces“ → `kurz-und-knapp` → „Enable auto-update“.
Danach holt Claude Code Updates beim Start von selbst.

Von Hand geht es so: `/plugin marketplace update kurz-und-knapp`

## Benutzen

`/angebot` tippen und die Fragen beantworten. Das PDF landet im Ordner `angebote/`.
Für das PDF braucht es Google Chrome, Chromium oder Edge. Sonst öffnet Claude die Seite im Browser, und du speicherst sie mit „Drucken → Als PDF sichern“.

In einem Projekt `/kurz-und-knapp` tippen. Claude stellt sofort um und fragt,
ob es den Stil in die `CLAUDE.md` eintragen soll.

## Immer, in allen Projekten

Kopiere den Abschnitt aus `plugins/kurz-und-knapp/skills/kurz-und-knapp/SKILL.md`
in deine globale Datei `~/.claude/CLAUDE.md`.
