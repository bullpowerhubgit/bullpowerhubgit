# Rudolf Sarkany

**DE —** Software-Entwickler im Raum München mit Fokus auf **IT-Security, Binary-/Firmware-Analyse, KI-Integration & Automatisierung**. Ich baue getestete, nachvollziehbare Werkzeuge — von Security-Auditing und DevSecOps über EU-Compliance (CRA, NIS2, EU AI Act, E-Rechnung) bis zu 100 % lokaler KI. Regelbasiert und transparent; am Ende entscheidet immer ein Mensch.

**EN —** Software engineer near Munich focused on **IT-security, binary/firmware analysis, AI integration & automation**. I build tested, auditable tools — security auditing and DevSecOps, EU compliance (CRA, NIS2, EU AI Act, e-invoicing) and 100 % local AI. Rule-based and transparent.

**[Portfolio → bullpowerhubgit.github.io](https://bullpowerhubgit.github.io/)** · **[AIITEC — Compliance & Lokale KI-Workstation → aiitec-compliance.vercel.app](https://aiitec-compliance.vercel.app/)**

## Öffentliche Projekte / Public projects

| Projekt | Worum es geht | Technik |
|---|---|---|
| [**ssl-check**](https://github.com/bullpowerhubgit/ssl-check) | Pipe-fähiges CLI, das TLS/SSL-Zertifikate prüft: Restlaufzeit, saubere Exit-Codes, JSONL-Ausgabe. 60 Tests, MIT-Lizenz | Python, cryptography |
| [AI Act Agents](https://github.com/bullpowerhubgit/ai-act-agents) | Agenten für die EU-KI-Verordnung: KI-Inventar, Risikoeinstufung per Regelwerk und Claude, Compliance-Report, RSS-Signale. 39 Tests | Node.js, Claude API, SQLite |
| [Dienstplan-Wächter](https://github.com/bullpowerhubgit/dienstplan-waechter) · [live](https://bullpowerhubgit.github.io/dienstplan-waechter/) | Prüft Pflege-Dienstpläne gegen Ruhezeiten nach § 5 ArbZG, Mindestbesetzung und Qualifikation; findet Einspringer bei Krankmeldung. 36 Tests | JavaScript, PWA, Service Worker |
| [FallKlar](https://github.com/bullpowerhubgit/fallklar) · [live](https://bullpowerhubgit.github.io/fallklar/) | Gleicht Unterlagen mit einer Checkliste ab und zeigt jede Fundstelle; regelbasiert und nachvollziehbar | Python, Streamlit, JavaScript |
| [Pflege-Telefonassistent](https://github.com/bullpowerhubgit/pflege-assistent) · [live](https://bullpowerhubgit.github.io/pflege-assistent/) | Konzept-Demo: digitaler Assistent nimmt Anrufe an und gibt Dringendes an Menschen weiter | JavaScript, Audio |

## Lokale Security- & Compliance-Produkte (AIITEC)

100 % lokal und **offline** laufende B2B-Werkzeuge (FastAPI · SQLite · lokales Ollama) — jedes getestet, mit SHA256-versiegelten Nachweis-Dossiers und sauberer Architektur (externe Abhängigkeiten injizierbar, Tests vollständig offline). Diese Repositories sind **privat/kommerziell** — Demo auf Anfrage.

**Dienstleistung — Lokale KI- & Security-Workstation:** Ich richte diese Werkzeuge als abgeschottete, 100 % lokale Offline-KI- und Sicherheits-Workstation auf einem Apple-Silicon-Mac ein — keine US-Cloud, keine laufenden Abo-Gebühren (DSGVO). Remote-Einrichtung ab 990 € Festpreis oder schlüsselfertige Offline-KI-Box. Details & Pakete: **[aiitec-compliance.vercel.app](https://aiitec-compliance.vercel.app/)**.

| Produkt | Zweck | Highlights |
|---|---|---|
| **firmware-xray** | Firmware-/Binary-Security (EU Cyber Resilience Act) | ELF/Mach-O-Parser, Shannon-Entropie, Weak-Crypto-/Backdoor-Erkennung, CycloneDX-SBOM, CRA-Dossier · 64 Tests |
| **erechnung-shield** | E-Rechnung & IBAN-Betrugsschutz | EN-16931-Validator, PDF-vs-XML-Forensik, XRechnung-Generator, Steuerberater-Protokoll · 35 Tests |
| **vendor-vault** | NIS2-/Lieferketten-Sicherheit | passiver Außenflächen-Scan (SPF/DMARC/MTA-STS/TLS), Risiko-Score, Compliance-Dossier · 75 Tests |
| **incident-forge** | Root-Cause- & Post-Mortem-Engine | Multi-Log-Korrelation, Mermaid-Zeitleiste, Runbook-PDF · 68 Tests |
| **pflegetresor** | Pflege-/Praxis-Compliance | Doku-/Abrechnungs-Prüfer, § 5 ArbZG-Check, EU-AI-Act-Nachweis · 52 Tests |

## Tech-Stack & Werkzeuge

- **Sprachen:** Python · TypeScript / JavaScript · Bash
- **Security & DevSecOps:** TLS-/Domain-Auditing · SPF/DMARC/MTA-STS/DNSSEC · Binary-/Firmware-Analyse (ELF/Mach-O, Entropie) · SBOM (CycloneDX), CVE- & Secret-Scans · YARA · Linux & Kali
- **Backend & Web:** FastAPI · Node.js · Next.js · SQLite · Docker
- **KI (lokal & API):** Ollama / lokale LLMs · Claude API · regelbasierte Agenten
- **Qualität:** automatisierte Tests (pytest/vitest) · ruff · injizierbare Architektur · reproduzierbare Nachweise (SHA256)

## Verantwortungsvolle Security-Praxis

Meine Security-Werkzeuge sind **defensiv und nur-lesend**. Ich prüfe ausschließlich
**autorisierte Ziele** (eigene Systeme oder Bug-Bounty mit schriftlicher Freigabe) und
halte mich an **Responsible Disclosure**.

> _Authorized testing & defensive security only — no scanning or testing of systems without permission._

## Kontakt

**AIITEC** · Rudolf Sarkany · 86923 Finning · [aiitecbuuss@gmail.com](mailto:aiitecbuuss@gmail.com) · [aiitec-compliance.vercel.app](https://aiitec-compliance.vercel.app/) · [bullpowerhubgit.github.io](https://bullpowerhubgit.github.io/)
