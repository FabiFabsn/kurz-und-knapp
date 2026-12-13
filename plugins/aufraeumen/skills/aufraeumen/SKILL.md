---
name: aufraeumen
description: Fasst laufende Projekte und offene Punkte im Projekt kurz zusammen, schließt erledigte Threads und startet bei Bedarf einen frischen Thread, um Tokens zu sparen. Nutzen bei /aufraeumen oder 'räum auf'.
---

# Aufräumen

1. `list_threads` aufrufen (nur Threads, die nicht resolved sind).
2. Laufende Threads (in den letzten 24 Stunden aktiv oder blocked): `read_thread` mit `limit` 5.
3. Pro Thread festhalten: Stand, Offenes, Entscheidungen, Dateien.
4. Eine Zusammenfassung in den Projekt-Chat schreiben, höchstens 3 Zeilen je Projekt.
5. Erledigte Threads mit `set_thread_resolved` schließen. Offen lassen bei offenem PR, offener Karte oder laufender Arbeit.
6. Nur nach Ja: einen frischen Thread mit der Zusammenfassung als `instructions` starten und den alten schließen.

## Regeln

- Threads nur schließen, nie löschen.
- Keine Websuche.
- Kurz und auf Deutsch antworten.
- Vor Schritt 6 fragen.
