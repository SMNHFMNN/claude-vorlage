# Vorlage für neue Projekte

Neue Repos über GitHub „Use this template“ aus dieser Vorlage anlegen. Enthalten:

- `.claude/rules/arbeitsregeln.md` – allgemeine Arbeitsregeln (gelten auch in Cloud-Sitzungen)
- `.claude/settings.json` – Berechtigungen: Rückfrage nur für Produktion, Löschen, Datenbank; `.env` gesperrt
- `.claude/agents/` – Prüfer `code-reviewer` und `dsgvo-pruefer` (nur lesend)
- `.claude/skills/deploy-check/` – Freigabe-Ablauf vor Produktion (`/deploy-check`)
- `CLAUDE.md` – Steckbrief, nach dem Anlegen ausfüllen (oder Claude bitten: „Fülle den Steckbrief aus dem Projekt aus“)
- `MERKZETTEL.md` – offene Punkte

Statisch ausgelieferte Projekte (Dateien im Hauptordner): `.claude/`, `CLAUDE.md`, `MERKZETTEL.md` in `.vercelignore` eintragen.
