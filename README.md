<p align="center">
  <img src="assets/prozess-token.svg" width="100%" alt="Kim-Noah Kämpf, Business Analyst. Ein Prozess läuft von der Anforderung über BPMN und Workflow bis zur automatischen Prüfung.">
</p>

Ich bin Business Analyst aus Ingolstadt. Mein Handwerk ist, einen Ablauf erst sauber zu verstehen (Anforderungen nach IREB, Modell in BPMN 2.0) und ihn dann so weit zu automatisieren, wie es sich lohnt: mit n8n, Python und KI-Agenten. Was ich baue, prüfe ich mit Tests, bevor es jemand benutzt.

&nbsp;

### Fallstudien

| | Problem | Lösung | Stand |
|---|---|---|---|
| **01&nbsp;·&nbsp;Rechnungsversand** | Eine Tankstelle verschickt jeden Monat Rechnungen an ihre Stationskunden. | Python-Werkzeug: liest die Kundennummer aus der PDF, ordnet den Empfänger zu und verschickt je Rechnung eine Mail. Eingebettete E-Rechnungsdaten (ZUGFeRD) bleiben unverändert. Ein Protokoll verhindert doppelten Versand. | im Einsatz |
| **02&nbsp;·&nbsp;RAG-Chatbot** | Firmenwissen steckt in Ordnern, und Chatbots erfinden Antworten. | Läuft komplett lokal, antwortet nur aus den Unterlagen und sucht je Rolle nur in erlaubten Ordnern. Automatischer Prüfer: 30 von 30 Fragen richtig, 5 von 5 Wissenslücken abgelehnt (kleines Prüfset, erfundene Firma). [Zum Repo →](https://github.com/HeaddR-web/rag-chatbot-lokal) | öffentlich |
| **03&nbsp;·&nbsp;Agentic Workspace** | KI-Assistenten vergessen Regeln und prüfen sich nicht selbst. | Arbeitsumgebung für Claude Code mit eigenen Agenten, Skills, Prüf-Hooks, zeitgesteuerten Läufen und Gegenlesen durch ein zweites Modell. Ausgewählte Werkzeuge daraus sind öffentlich. [Zum Repo →](https://github.com/HeaddR-web/agentic-workspace) | läuft täglich |
| **04&nbsp;·&nbsp;JobRadar** | Viele Stellen kleiner Firmen stehen in keinem Jobportal. | Findet Firmen im Umkreis über OpenStreetMap, durchsucht ihre Karriereseiten und bewertet Treffer gegen ein Profil. Eigene Testsuite gegen SSRF und Regressionen. [Zum Repo →](https://github.com/HeaddR-web/kmu-jobradar) | öffentlich |
| **05&nbsp;·&nbsp;Ausschreibungs-Scout** | Ein Beratungsteam sichtet täglich Vergabeportale von Hand. | Web-Tool, entstanden in einer internen KI-Taskforce: holt Ausschreibungen aus mehreren öffentlichen Portalen, bewertet ihre Relevanz von 0 bis 100 und gibt dem Team einen gemeinsamen Bearbeitungsstatus. | Projekt beim Arbeitgeber |
| **06&nbsp;·&nbsp;Kundenwebsites** | Kleine Betriebe brauchen schnelle, rechtssichere Seiten. | Astro-Seiten mit messendem Qualitäts-Gate (Performance, SEO, Barrierefreiheit), z.&nbsp;B. [3ddib.de](https://www.3ddib.de). | live |
| **07&nbsp;·&nbsp;Website-Security-Check** | Sicherheitschecks liefern Vermutungen statt Belegen. | Deutschsprachiger Skill für autorisierte Website-Prüfungen mit belegten Befunden. [Zum Repo →](https://github.com/HeaddR-web/website-security-check) | öffentlich |

<sub>Code von Kunden- und Firmenprojekten bleibt privat. Eine Demo zeige ich gern im Gespräch.</sub>

&nbsp;

### Wie ich mit KI baue und prüfe

Ich arbeite täglich mit Claude Code. Problem, Regeln und Abnahmekriterien kommen von mir, den Code schreibt überwiegend die KI. Fertig ist etwas erst, wenn es gemessen ist:

1. **Erst der Ablauf, dann der Code.** Was soll passieren, was darf nie passieren, woran erkenne ich das?
2. **Tests mit Gegenprobe.** Ich lasse den Code absichtlich kaputt machen. Merkt der Test das nicht, taugt er nichts.
3. **Ein zweites Modell liest gegen.** Codex prüft, was Claude gebaut hat.
4. **Der Mensch entscheidet** bei Geld, Daten und allem, was nach außen geht.

Nachsehen kann man das in [agentic-workspace](https://github.com/HeaddR-web/agentic-workspace) und im Prüfer von [rag-chatbot-lokal](https://github.com/HeaddR-web/rag-chatbot-lokal).

&nbsp;

### Werkzeugkasten

**Analyse** &nbsp; Requirements Engineering (IREB) · BPMN 2.0 · Use Cases · Workshop-Moderation · PMO<br>
**Automatisierung** &nbsp; n8n · Python · Claude Code · Codex · RAG · Ollama · GitHub Actions<br>
**Web** &nbsp; Astro · HTML/CSS · SEO · Barrierefreiheit<br>
**Arbeitsweise** &nbsp; Scrum · Jira · Confluence · Tests vor Übergabe

### Zertifikate

CPRE Foundation Level (IREB) · Professional Scrum Master I · Professional Scrum Product Owner I · Generative AI (LinkedIn Learning)

### Kontakt

[LinkedIn](https://www.linkedin.com/in/kim-noah-k%C3%A4mpf/) · Ingolstadt · Deutsch und Englisch
