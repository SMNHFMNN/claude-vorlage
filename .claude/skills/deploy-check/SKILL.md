---
name: deploy-check
description: Fester Freigabe-Ablauf vor einer Veröffentlichung in Produktion (main/live). Nur auf ausdrücklichen Aufruf.
disable-model-invocation: true
argument-hint: "[thema oder zweig]"
---

Bereite die Veröffentlichung von $ARGUMENTS in Produktion vor. Führe die Schritte in dieser Reihenfolge aus und veröffentliche nichts ohne mein „Ja“.

1. **Projektablauf lesen.** Falls vorhanden, `docs/testumgebung.md` oder eine ähnliche Ablaufbeschreibung lesen und ihr folgen (z. B. Zweig `test` vor `main`).
2. **Stand sichern.** Alle Änderungen sind auf dem Arbeitszweig committet und gepusht. Zeige `git log main..HEAD --oneline`.
3. **Zusammenfassung** in einfachen Worten: was sich für Nutzer ändert, welche Dateien, ob Datenbank-SQL oder Umgebungsvariablen in Live nötig sind.
4. **Tests** des Projekts ausführen (z. B. `node tests/run.js`, `php artisan test`, `composer test`, `node tests/engine.test.js`). Ergebnis nennen.
5. **Prüfer** laufen lassen: Subagent `code-reviewer`, dann Subagent `dsgvo-pruefer`. Ergebnisse knapp wiedergeben.
6. **Vorschau**: Link der Vorschau bzw. Testumgebung nennen und was ich dort prüfen soll (konkrete Klickschritte).
7. **Freigabe-Frage** stellen, in diesem Format:
   - Änderung: …
   - Tests: grün/rot …
   - Prüfer: code-reviewer …, dsgvo-pruefer …
   - Vorschau: <Link>
   - Live-SQL nötig: ja/nein
   - Frage: „Soll ich das nach `main` übernehmen und live schalten?“
8. **Erst nach „Ja“**: nach `main` übernehmen, Deploy beobachten (Vercel-Status, Laufzeitfehler), Ergebnis mit Live-Link melden. Bei Kritisch-Befunden aus Schritt 5 nicht fragen, sondern zuerst beheben.
