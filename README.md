# Rudolf Sarkany

Software Developer mit Schwerpunkt **Python, KI-Automatisierung, APIs & Integrationen und Security-/Ops-Tooling**. Bachelor Ingenieur Informatiker (TU Budapest), davor viele Jahre Industrieautomation, Sondermaschinenbau und Inbetriebnahme. Ich baue kleine, getestete Werkzeuge, deren Ergebnisse nachvollziehbar sind.

Wohnort Finning (Großraum München) · Arbeit zu 100 % remote · Deutsch C1, Englisch A2

**Profile:** [freelancermap](https://www.freelancermap.de/profil/rudolf-sarkany) · [freelance.de](https://www.freelance.de/freelancer/436653-) · [Upwork](https://www.upwork.com/freelancers/~012c8a0bee72eee845) · [Malt](https://www.malt.com/profile/rudolfsarkany) · [LinkedIn](https://www.linkedin.com/in/rudolf-sarkany-39a2b435b) · [Fiverr](https://www.fiverr.com/dragonect) · [YouTube](https://www.youtube.com/@AIITECrs) · [Gumroad](https://aiitec.gumroad.com)

## Referenzprojekt: secops-automation

**[github.com/bullpowerhubgit/secops-automation](https://github.com/bullpowerhubgit/secops-automation)**

Prüft Rechner unter macOS, Linux und Windows nur lesend auf grundlegende Sicherheitseinstellungen (Festplattenverschlüsselung, Firewall, Patch-Stand, Autostart, Backup) und liefert das Ergebnis als JSON-Bericht. Entfernte Linux-Rechner werden per SSH geprüft.

- **Nutzen:** ein einheitlicher Prüfvertrag für drei Betriebssysteme; fehlende Rechte ergeben `unknown` statt eines falschen Fehlers; Hostnamen und Benutzer werden im Bericht pseudonymisiert.
- **Technik:** Python · Linux · SSH · JSON-Reporting · Bash · automatisches Quality Gate (Syntax, shellcheck, gitleaks, Tests, HTTP-Rauchtest)
- **Qualität:** 57 automatische Tests; schreibende Änderungen nur nach Dry-Run und Einmal-Token.
- **Arbeitsweise:** zeigt, wie ich mit Coding Agents (Claude Code, lokale Modelle über Ollama) strukturiert und überprüfbar arbeite.

## Weitere öffentliche Projekte

| Projekt | Worum es geht | Technik |
|---|---|---|
| [ssl-check](https://github.com/bullpowerhubgit/ssl-check) | Kommandozeilen-Werkzeug, das TLS-Zertifikate prüft: Restlaufzeit, saubere Exit-Codes, JSONL-Ausgabe für Pipelines. 60 Tests, MIT-Lizenz | Python, cryptography |
| [Dienstplan-Wächter](https://github.com/bullpowerhubgit/dienstplan-waechter) · [live](https://bullpowerhubgit.github.io/dienstplan-waechter/) | Prüft Pflege-Dienstpläne gegen Ruhezeiten nach § 5 ArbZG, Mindestbesetzung und Qualifikation; findet Einspringer bei Krankmeldung. 63 Tests | JavaScript, PWA, Service Worker |
| [FallKlar](https://github.com/bullpowerhubgit/fallklar) · [live](https://bullpowerhubgit.github.io/fallklar/) | Gleicht Unterlagen mit einer Checkliste ab und zeigt jede Fundstelle; bewusst regelbasiert, damit jedes Ergebnis nachvollziehbar bleibt | Python, Streamlit, JavaScript |

## Womit ich arbeite

- **Sprachen:** Python · TypeScript / JavaScript (Node.js) · Bash · SQL
- **APIs & Integrationen:** REST-APIs · Webhooks (HMAC-Signatur, Zeitfenster) · JSON / XML · OAuth
- **KI-Automatisierung:** Coding Agents (Claude Code) · lokale Modelle über Ollama · Claude API · regelbasierte Abläufe, bei denen am Ende ein Mensch entscheidet
- **Security & Betrieb:** Secret-Scans (gitleaks) · TLS-Prüfungen · Linux, macOS, Windows · SSH · Docker · Git / GitHub
- **Qualität:** automatisierte Tests (pytest) · Quality Gates vor jedem Commit · Runbooks je Skript

Meine Security-Werkzeuge sind defensiv und nur lesend. Ich prüfe ausschließlich eigene Systeme oder Ziele mit schriftlicher Freigabe.

## Kontakt

Rudolf Sarkany · 86923 Finning · [bullpowerhubgit.github.io](https://bullpowerhubgit.github.io/)
