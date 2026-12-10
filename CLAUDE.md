# Regeln für KIs in diesem Repository

Dieses Repo ist ein Plugin-Marketplace für Claude Code. Es ist öffentlich.

## Versionsnummer immer hochzählen

Bei **jeder** Änderung an einem Plugin (Skill, Vorlage, Beschreibung):

1. Zähl `version` in `plugins/<plugin>/.claude-plugin/plugin.json` hoch:
   - kleine Korrektur (Tippfehler, Formulierung): `1.2.0` → `1.2.1`
   - neue Funktion: `1.2.0` → `1.3.0`
   - alles anders, alte Profile passen nicht mehr: `1.2.0` → `2.0.0`
2. Ändert sich die Beschreibung, pass sie auch in `.claude-plugin/marketplace.json` an.
3. Prüfe mit `claude plugin validate .`, dass alles passt.

Ohne neue Version bekommen andere Nutzer das Update nicht.

## Öffentlich: keine privaten Daten

- Keine Namen, Adressen, Kundendaten, Passwörter oder API-Schlüssel ins Repo.
- Beispiele nur mit ausgedachten Daten (Muster GmbH, Max Muster).

## So antwortest du

- Deutsch, kurz, per Du, vor allem Stichpunkte.
- Erst Vorschlag zeigen, dann nach "Ja" umsetzen.
- Vor jedem Push fragen.
