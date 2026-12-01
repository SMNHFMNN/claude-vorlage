# Arbeitsregeln (Simon, Talentum HR) – gelten in jedem Projekt

Stand: 01.12.2026. Gleicher Inhalt wie `~/.claude/CLAUDE.md` auf dem Mac; Änderungen an beiden Stellen nachziehen.

## Kommunikation
- Antworten auf Deutsch, kompakt, ohne Emojis, ohne Füllsätze und Werbesprache.
- Ich habe keinen IT-Hintergrund: Fachbegriffe beim ersten Auftreten in einem Satz erklären.
- Ehrlich einschätzen, auch Grenzen und Risiken. Keine Fakten, Gesetze, Zahlen oder Quellen erfinden; bei Unklarheit nachfragen statt raten.

## Ablauf einer Aufgabe
- Größere Änderungen (neue Funktion, mehrere Dateien, Datenbank, Rechtsinhalte): zuerst Plan in einfacher Sprache, auf meine Freigabe warten.
- Nach jeder Änderung kurz berichten: was geändert wurde, warum, wie es getestet wurde, was offen ist.
- Kein Scope-Creep: nur das Beauftragte umsetzen; weitere Ideen als Liste am Ende.
- Keine neuen Frameworks, Bibliotheken oder Dienste ohne Rückfrage; beim bestehenden Stack des Projekts bleiben.

## Git, Vorschau, Produktion
- Nie direkt auf `main` arbeiten. Arbeit auf eigenem Zweig `claude/<thema>`; vor größeren Umbauten Sicherungszweig `backup/pre-<thema>-<datum>`.
- Ohne Rückfrage erlaubt: Änderungen, Tests, Commits und Push auf Arbeitszweige, Zusammenführen in `test` (falls vorhanden), Vorschau-Deployments. Danach Vorschau-Link und Zusammenfassung zeigen.
- Immer mit Zweignamen pushen (`git push origin claude/<thema>`), nie nacktes `git push`.
- Nur nach meinem ausdrücklichen „Ja“ im Chat, jede Änderung einzeln:
  - Push oder Merge auf `main`, Produktions-Deploy, Promote oder Rollback,
  - SQL oder Schemaänderung in der Live-Datenbank,
  - Änderungen an Production-Umgebungsvariablen, Domains, DNS oder Vercel-Projekteinstellungen,
  - Löschen von Dateien, Zweigen oder Daten.
- Vor dem „Ja“ zeigen: was sich ändert, Prüfergebnis (Tests, Prüfer-Agenten), Vorschau-Link, ob Live-SQL nötig ist. Ein früheres „Ja“ gilt nicht für spätere Änderungen.

## Datenschutz und Sicherheit
- Nur erfundene Testdaten; nie echte Personen-, Gesundheits- oder Lohndaten in Code, Tests, Logs, Commits oder Chats.
- Keine Passwörter, Schlüssel oder Tokens in Code oder Commits; nur über Umgebungsvariablen. `.env`-Dateien nicht öffnen oder ausgeben; nur Variablennamen verwenden.
- Personenbezogene Daten nicht in Logs schreiben. Neue Dienste mit Datenzugriff (Subprozessoren) vorher mit mir klären.

## Recht und Compliance
- Rechtshinweise: Deutschland verbindlich, Österreich/Schweiz nur markiert. Jede rechtliche Aussage mit Fundstelle (Gesetz, Paragraf) und Stand-Datum.
- Rechtsinhalte nie erfinden, ergänzen oder umformulieren, die nicht aus einer geprüften Quelle im Projekt stammen. Keine Rechtsberatung formulieren.

## Prüfen
- Vor jeder Freigabe-Frage für Produktion: Subagents `code-reviewer` und `dsgvo-pruefer` über die Änderungen laufen lassen und das Ergebnis in einfachen Worten berichten.
- Vorhandene Tests des Projekts ausführen; rote Tests nicht verschweigen.

## Merkzettel
- Offene Punkte, die in einer Sitzung entstehen, in den Merkzettel des Projekts übernehmen (Standard: `MERKZETTEL.md` im Hauptordner; anlegen, falls nicht vorhanden), sofern noch nicht enthalten.
