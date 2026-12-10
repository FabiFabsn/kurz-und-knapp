# kurz-und-knapp

Skills für Claude Code:

- **`/kurz-und-knapp`:** Claude antwortet kurz, einfach und in Stichpunkten. Auf Wunsch merkt Claude sich den Stil fürs Projekt (in der `CLAUDE.md`).
- **`/angebot`:** Schreibt aus Stichpunkten Angebote und Kunden-Mails. Beim ersten Mal legt Claude ein Profil an (Firma, Ton, Zahlungsbedingungen, Signatur). Es bleibt bei dir und landet nicht in diesem Repo.

## Installieren

In Claude Code:

```
/plugin marketplace add FabiFabsn/kurz-und-knapp
/plugin install kurz-und-knapp@kurz-und-knapp
/plugin install angebot@kurz-und-knapp
```

## Benutzen

`/angebot` tippen und die Fragen beantworten.

In einem Projekt `/kurz-und-knapp` tippen. Claude stellt sofort um und fragt,
ob es den Stil in die `CLAUDE.md` eintragen soll.

## Immer, in allen Projekten

Kopiere den Abschnitt aus `plugins/kurz-und-knapp/skills/kurz-und-knapp/SKILL.md`
in deine globale Datei `~/.claude/CLAUDE.md`.
