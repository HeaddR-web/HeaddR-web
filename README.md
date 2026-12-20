<p align="center">
  <img src="assets/prozess-token.svg" width="100%" alt="Kim-Noah Kämpf, Business Analyst. Ein Prozess läuft von der Anforderung über BPMN und Workflow bis zur automatischen Prüfung.">
</p>

Ich bin Business Analyst aus Ingolstadt und baue KI-Automatisierungen. Erst kläre ich, wie ein Ablauf wirklich läuft (Anforderungen nach IREB, Modell in BPMN 2.0), dann automatisiere ich ihn mit n8n, Python und KI-Agenten. Bevor es jemand benutzt, wird es getestet.

&nbsp;

### [Rechnungsversand: im Einsatz an einer Tankstelle](https://github.com/HeaddR-web/rechnungs-versand)

**Früher:** jede Monatsrechnung einzeln ausdrucken, falten und per Brief verschicken, geschätzt 3 Minuten pro Rechnung.<br>
**Seit Dezember 2026:** Rechnungen als Ordner aus der Kasse ziehen, im Programm auswählen, senden.

Das Werkzeug ordnet jede PDF dem richtigen Kunden zu und schickt ihm eine Mail. Was nicht eindeutig ist, bleibt liegen, und nichts geht von selbst doppelt raus.

<a href="https://github.com/HeaddR-web/rechnungs-versand"><img src="assets/plakat-rechnungsversand.png" width="100%" alt="Ergebnis eines Versands: drei Rechnungen gesendet, eine Adresse abgelehnt, eine unklar, weil die Verbindung abgerissen ist."></a>

<sub>Bild: die neue Fassung 1.11.4 mit E-Rechnung, Demo mit erfundenen Firmen und Attrappen-Mailserver.</sub>

&nbsp;

### [RAG-Chatbot, der Rollen kennt](https://github.com/HeaddR-web/rag-chatbot-lokal)

Monteur und Chef stellen dieselbe Frage, nur der Chef bekommt die Antwort. Läuft komplett lokal und sagt lieber „weiß ich nicht“, als etwas zu erfinden.

<a href="https://github.com/HeaddR-web/rag-chatbot-lokal"><img src="assets/plakat-rag.gif" width="100%" alt="Aufnahme des Chatbots: Der Monteur fragt nach dem Materialaufschlag und bekommt keine Auskunft, der Chef bekommt auf dieselbe Frage die Zahlen samt Quelle."></a>

<sub>Automatischer Prüfer: 30 von 30 Fragen richtig, 5 von 5 Wissenslücken abgelehnt. Kleines Prüfset, erfundene Firma. Aufnahme in 1,5-facher Geschwindigkeit.</sub>

&nbsp;

### [Agentic Workspace: KI-Agenten, denen ich nicht glaube](https://github.com/HeaddR-web/agentic-workspace)

Agenten melden gern „fertig“, bevor es stimmt. Meine Werkzeuge messen nach, bevor ich es übernehme. Läuft täglich in meiner eigenen Arbeitsumgebung.

<a href="https://github.com/HeaddR-web/agentic-workspace"><img src="assets/plakat-beleg-check.gif" width="100%" alt="Ein Agent meldet drei Schritte als erledigt. Die Messung bestätigt einen, einer ist falsch, einer ließ sich nicht messen."></a>

&nbsp;

### [JobRadar: Stellen kleiner Firmen, die man sonst übersieht](https://github.com/HeaddR-web/kmu-jobradar)

Sammelt Stellen im Umkreis, von der Bundesagentur für Arbeit und direkt von den Karriereseiten kleiner Firmen, und bewertet jede gegen ein Profil.

<a href="https://github.com/HeaddR-web/kmu-jobradar"><img src="assets/plakat-jobradar.png" width="100%" alt="Job-Screener von JobRadar mit sieben erfundenen Stellen und ihrer Bewertung in Prozent"></a>

<sub>Demo-Modus mit erfundenen Firmen, die Bewertung rechnet echt.</sub>

&nbsp;

### Außerdem

- **Ausschreibungs-Scout:** Web-Tool aus einer internen KI-Taskforce beim Arbeitgeber. Sammelt Ausschreibungen aus mehreren Portalen und bewertet ihre Relevanz von 0 bis 100.
- **Kundenwebsites:** Astro-Seiten mit messendem Qualitäts-Gate, live zum Beispiel [3ddib.de](https://www.3ddib.de).
- **[Website-Security-Check](https://github.com/HeaddR-web/website-security-check):** Skill für autorisierte Prüfungen, jeder Befund mit Beleg.

<sub>Code aus anderen Kunden- und Firmenprojekten bleibt privat. Eine Demo zeige ich gern im Gespräch.</sub>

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
