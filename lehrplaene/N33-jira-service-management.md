# Lehrplan: Jira Service Management

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in IT-Betrieb (Tickets, Störungen, Anfragen) und in der Befehlszeile; Erfahrung mit Jira oder ITIL ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 87 UE (zu 45 Minuten; 65,25 Stunden) |
| **Fokus-Technologien** | ITSM-Grundlagen und Positionierung, Serviceprojekte und Rollen, Portal, Request Types und Formulare, Queues, SLAs und Automatisierung, Wissensmanagement mit Confluence, Incident- und Major-Incident-Management, Problem-, Change- und Release-Workflows, Assets und Service Mapping, Reporting und Service Reviews, Integrationen und APIs, Security, Compliance und Governance sowie Betrieb, Migration und kontinuierliche Verbesserung |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die Atlassian-Dokumentation. **Es lief kein Jira, kein Jira Service Management, kein Confluence und kein Assets.** Die Übungsskripte sind **Python- und SQLite-Modelle mit erfundenen Tickets** (60 Beispieltickets aus `jsm_daten.py`, Assets, Artikel, Kennzahlen); echt sind Rechnungen und Abfragen auf diesen Daten sowie ein **lokaler HTTP-Testserver** auf `127.0.0.1` für die API-Übungen. **JQL steht nur als Text und wurde nicht ausgeführt.** Aussagen zu Funktionen, Namen, Limits und Lizenzen von Atlassian sind Fachwissen und **nicht bestätigt**. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Jira Service Management (JSM) und ITSM Grundlagen | 1 | 6 |
| 2 | Serviceprojekte, Rollen und Betriebsmodell | 1 | 7 |
| 3 | Portal, Request Types und Formulare | 1 | 7 |
| 4 | Queues, SLAs und Automatisierung | 1 | 8 |
| 5 | Wissensmanagement mit Confluence | 2 | 6 |
| 6 | Incident und Major Incident Management in JSM | 1 | 8 |
| 7 | Problem-, Change- und Release-Workflows | 2 | 8 |
| 8 | Assets (CMDB) und Service Mapping | 2 | 8 |
| 9 | Reporting, Dashboards und Service Reviews | 2 | 7 |
| 10 | Integrationen, APIs und Observability | 2 | 8 |
| 11 | Security, Compliance und Governance | 1 | 7 |
| 12 | Skalierung, Betrieb, Migration und Continuous Improvement | 3 | 7 |
| **Gesamt** | 12 Module | 6 × Priorität 1, 5 × Priorität 2, 1 × Priorität 3 | **87** |

**Priorität 1** (Pflicht) sind die Module 1, 2, 3, 4, 6 und 11 (43 UE). **Priorität 2** (empfohlen) sind die Module 5, 7, 8, 9 und 10 (37 UE), **Priorität 3** (Vertiefung) ist Modul 12 (7 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Jira Service Management“ (Kopie; Original unverändert) mit 12 Modulen und 96 Einheiten. Es wurde **keine externe Quelle** (Atlassian-Dokumentation, ITIL, Handbücher) gelesen. Aussagen zu Funktionen, Namen und Limits sind Fachwissen und **nicht bestätigt**; Zahlen, Namen und Tickets sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind aus dem Blatt „Lehrplan in Modulen“ übernommen (87 UE). Das Blatt „Lehrplan in Details“ summiert sich auf 108 Stunden; die Einheitenstunden wurden deshalb gleichmäßig auf die Modulsummen verteilt (siehe Korrekturen).

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3 (SQLite ist Teil von Python). Für den optionalen Teil der Aufgaben ist eine Jira-Service-Management-Testinstanz sinnvoll; sie wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/jsm33` und räumen am Ende auf. Die Beispieltickets erzeugt `jsm_daten.py` (fester Zufallsstartwert, daher gleiche Zahlen bei jedem Lauf). Modul 10 startet einen lokalen Testserver auf `127.0.0.1:18133`.

**Nicht ausgeführt:** Alles, was Jira, Jira Service Management, Confluence, Assets, Automation-Regeln, JQL und die Atlassian-Schnittstellen betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Jira Service Management (JSM) und ITSM Grundlagen

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ITSM-Begriffe sauber abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende JSM-Bausteine in eine Kette bringen.
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen aus Tickets berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Namensstandards prüfen.
* **Voraussetzungen:** Grundkenntnisse IT-Betrieb.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | JSM Positionierung: Wann JSM statt Jira Software?; ITSM/ESM Use Cases und Grenzen | 0,75 |
| 1.2 | Grundbegriffe im ITSM: Incident/Request/Problem/Change sauber abgrenzen; Typische Fehlerklassifikation vermeiden | 0,75 |
| 1.3 | JSM Bausteine: Portal, Agents, Customers, Queues, SLAs; Automation, Knowledge, Assets im Überblick | 0,75 |
| 1.4 | Service Value und Erwartungen: Servicekatalog und Wertbeitrag; Stakeholder und Kommunikationskanäle | 0,75 |
| 1.5 | Datenmodell und Issue-Typen: Issue Types, Fields, Workflows; Custom vs Standard abwägen | 0,75 |
| 1.6 | JSM Cloud Basics: Site, Projekte, globale Einstellungen; Plan/Edition, Limitierungen beachten | 0,75 |
| 1.7 | Terminologie und Namensstandards: Konsistentes Naming für Projekte, Felder, Status; Dokumentationspflichten definieren | 0,75 |
| 1.8 | Anti-Patterns: Zu viele Felder/Workflows; Unklare Ownership und fehlende Messung | 0,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Positionierung und Begriffe (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Lies Schritt 1 und 2. Ordne die vier Anforderungen dem passenden Projekttyp zu und grenze Incident, Service Request, Problem und Change an den Beispieltickets ab.
2. **Bausteine und Wert (Einheiten 1.3 und 1.4):** Lies Schritt 3 und 4. Beschreibe die Kette vom Portal bis zur Bewertung und rechne Anteil und mittlere Lösungszeit nach. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Datenmodell und Cloud (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6. Nenne die Spalten des Datenmodells und ordne die vier Aufgaben Anbieter oder Kunde zu.
4. **Namensstandard und Anti-Patterns (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8. Nenne die Namen, die dem Muster nicht entsprechen, und begründe, warum Low bei Incidents geprüft wird.

#### Kontrollfragen

1. Wie viele Tickets sind Incidents?
2. Wie hoch ist der Anteil gelöster Tickets?
3. Wer kümmert sich um die Konfiguration von Projekten und Workflows?
4. Welche Namen entsprechen nicht dem Muster?

### Modul 2: Serviceprojekte, Rollen und Betriebsmodell

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Projektkonfigurationen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Rollen und Rechte nach Least Privilege beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Wirkung geteilter Schemata einschätzen.
  * Nach Abschluss dieses Moduls kann der Lernende Zuständigkeiten im Betriebsmodell festlegen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Projekt anlegen und konfigurieren: Service Project Typ wählen; Key, Kategorien, Komponenten planen | 0,88 |
| 2.2 | Rollenmodell: Agent vs Customer vs Admin; Organisations, Teams und Verantwortungen | 0,87 |
| 2.3 | Berechtigungen (Permissions): Project roles, Gruppen, Zugriff auf Requests; Sichere Defaults und Least Privilege | 0,87 |
| 2.4 | Notification und E-Mail Kanal: E-Mail Requests konfigurieren; Templates und Reply Handling | 0,88 |
| 2.5 | Branding und Portalstruktur: Mehrere Portale/Brands; Navigation und Kategorien konsistent | 0,88 |
| 2.6 | Schemata verstehen: Workflow/Field/Screen Schemas; Wiederverwendung und Standardisierung | 0,87 |
| 2.7 | Operating Model: On-Call, Eskalation, Swarming; Übergaben und Dienstzeiten | 0,87 |
| 2.8 | Troubleshooting Setup: Häufige Konfigurationsfehler; Test-User und Test-Cases | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Projekt und Rollen (Einheiten 2.1 und 2.2):** Führe `bash projekt.sh` aus. Lies Schritt 1 und 2. Nenne die fehlende Angabe der Projektkonfiguration und beschreibe die Aufgaben je Rolle.
2. **Berechtigungen und Benachrichtigungen (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Nenne das zu viel vergebene Recht und ordne Ereignisse den Empfängern zu. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Portalstruktur und Schemata (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Begründe, welche Gruppe zusammengelegt werden sollte, und nenne die Wirkung einer Schemaänderung.
4. **Betriebsmodell und Fehlersuche (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Nenne die Zuständigkeiten und die Prüfreihenfolge, wenn Kunden einen Request Type nicht sehen.

#### Kontrollfragen

1. Welche Angabe fehlt in `projekt.json`?
2. Welches Recht hat der Agent zu viel?
3. Welche Gruppe hat nur einen Request Type?
4. Auf wie viele Projekte wirkt „Berechtigungsschema A“?

### Modul 3: Portal, Request Types und Formulare

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Portalpfade nach Aufwand bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Eingaben mit Mustern prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende bedingte Felder beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Abbrüche im Portal berechnen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Portal UX Design: Kategorien, Suche, Top-Requests; Deflection durch klare Sprache | 0,88 |
| 3.2 | Request Types designen: Mapping zu Issue Types/Workflows; Konsistentes Benennungsschema | 0,87 |
| 3.3 | Felder und Validierung: Pflichtfelder, Abhängigkeiten; Datenqualität durch Constraints | 0,87 |
| 3.4 | Forms (JSM Forms): Formulare pro Request Type; Dynamische Felder und Bedingungen | 0,88 |
| 3.5 | Organisationen und Kunden: Organisationen für B2B/Teams; Sichtbarkeit und Sharing Regeln | 0,88 |
| 3.6 | Approval Requests: Genehmigungsflüsse modellieren; Auditierbare Entscheidungen | 0,87 |
| 3.7 | Attachments und PII: Sensible Daten vermeiden; Richtlinien für Uploads | 0,87 |
| 3.8 | Portal Analytics: Suchbegriffe und Abbrüche auswerten; Optimierungsmaßnahmen ableiten | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Portal und Request Types (Einheiten 3.1 und 3.2):** Führe `bash portal.sh` aus. Lies Schritt 1 und 2. Bewerte die Portalpfade nach Klicks und nenne die häufigste Kategorie bei Service Requests.
2. **Felder und Forms (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Nenne die ungültigen Eingaben und die Felder je Anfrageart. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Organisationen und Genehmigungen (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Nenne die Ticketzahl je Organisation und die Genehmiger je Anfrage.
4. **Anhänge und Analyse (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Begründe die abgelehnten Anhänge und rechne die Abbruchquoten nach.

#### Kontrollfragen

1. Welche Kategorie ist bei Anfragen am häufigsten?
2. Welche Eingaben sind ungültig?
3. Warum wird `daten.exe` abgelehnt?
4. Wie viel Prozent brechen nach der Auswahl ab?

### Modul 4: Queues, SLAs und Automatisierung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Queue-Filter als Abfrage lesen.
  * Nach Abschluss dieses Moduls kann der Lernende SLA-Erfüllung auf Ticketdaten berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Eskalationsstufen festlegen.
  * Nach Abschluss dieses Moduls kann der Lernende Fehler der SLA-Uhr eingrenzen.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Queues konfigurieren: JQL-basierte Queues; Priorisierung und Team-Routing | 1 |
| 4.2 | SLA Grundlagen: Ziele, Kalender, Start/Stop/Pause; Zeitstempel und Statusregeln | 1 |
| 4.3 | SLA für Requests vs Incidents: Response vs Resolution; Stop-the-clock und Warteschlangen | 1 |
| 4.4 | Automation Rules: If/Then, Branching, Smart Values; Guardrails gegen Rule-Loops | 1 |
| 4.5 | Eskalationen: Zeit-/Facheskalation; On-Call Paging und Swarming | 1 |
| 4.6 | Vorlagen und Makros: Response Templates; Kommentare vs Kundenantworten | 1 |
| 4.7 | Quality Gates: Ticket-Definition of Done; Pflichtinformationen und Repro Steps | 1 |
| 4.8 | Fehlerbehebung: SLA läuft falsch: Ursachen finden; Queue Filter und Berechtigungen prüfen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Queues und SLA (Einheiten 4.1 und 4.2):** Führe `bash sla.sh` aus. Lies Schritt 1 und 2. Lies die Filterlogik (JQL als Text, nicht ausgeführt) und rechne die Verfehlungsquote der ersten Antwort nach.
2. **SLA nach Typ und Automation (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Vergleiche die Erfüllung bei Incidents und Service Requests und beschreibe die Regel. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Eskalation und Vorlagen (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Nenne die Stufe je Wartezeit und das Ergebnis der Vorlage.
4. **Quality Gates und Fehlerbehebung (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Begründe, warum `SD-2` gesperrt ist, und nenne die Ursache der stehenden SLA-Uhr.

#### Kontrollfragen

1. Wie viele Tickets enthält die Queue?
2. Wie hoch ist die Verfehlungsquote der ersten Antwort?
3. Wie viel Prozent der Service Requests sind innerhalb des Ziels gelöst?
4. Welche Ursache liefert die Fehlersuche?

### Modul 5: Wissensmanagement mit Confluence

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Ticketkategorien mit Artikeln verbinden.
  * Nach Abschluss dieses Moduls kann der Lernende veraltete Artikel erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Wirksamkeit von Artikeln berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Runbooks auf Pflichtabschnitte prüfen.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Confluence Knowledge Base koppeln: Space, Permissions, Sichtbarkeit; Artikel im Portal ausspielen | 0,75 |
| 5.2 | Artikel-Lifecycle: Draft, Review, Publish, Retire; Owner und Review-Zyklen | 0,75 |
| 5.3 | KCS-nahe Arbeitsweise: Capture in the flow; Feedback und Artikelverbesserung | 0,75 |
| 5.4 | Verlinkung aus Tickets: Suggested articles; Artikel an Issue verknüpfen | 0,75 |
| 5.5 | Runbooks und SOPs: Betriebsanleitungen strukturieren; Checklisten für Incidents | 0,75 |
| 5.6 | Suche und Taxonomie: Labels, Kategorien, Namensstandards; Suchqualität messen | 0,75 |
| 5.7 | Deflection Reporting: Ticketvermeidung quantifizieren; Top-Themen und Lücken | 0,75 |
| 5.8 | Wissensqualität: Qualitätskriterien (Accuracy, Completeness); PII und Compliance im Content | 0,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Kopplung und Lebenszyklus (Einheiten 5.1 und 5.2):** Führe `bash wissen.sh` aus. Lies Schritt 1 und 2. Nenne die Kategorie ohne Artikel und den veralteten Artikel.
2. **Wissen im Arbeitsfluss und Verlinkung (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Beschreibe, welche Kategorien zuerst einen Artikel brauchen, und rechne die Verlinkungsquote nach. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Runbooks und Suche (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6. Nenne die fehlenden Abschnitte und die Treffer je Suchbegriff.
4. **Wirkung und Qualität (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8. Rechne die Wirksamkeit nach und nenne den Artikel zur Überarbeitung.

#### Kontrollfragen

1. Zu welcher Kategorie fehlt ein Artikel?
2. Welcher Artikel ist veraltet?
3. Welche Wirkung hat „VPN einrichten“?
4. Welcher Artikel muss überarbeitet werden?

### Modul 6: Incident und Major Incident Management in JSM

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Statusübergänge prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Prioritäten aus Auswirkung und Dringlichkeit ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende Update-Takte planen.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisse zu Incidents verdichten.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Incident Workflow Design: Status, Transitionen, Pflichtfelder; Workarounds vs Fix dokumentieren | 1 |
| 6.2 | Priorisierung: Impact/Urgency Matrix; Automatisches Routing nach Kritikalität | 1 |
| 6.3 | Major Incident Rollen: Incident Commander, Communications, Tech Lead; War Room und Timeline | 1 |
| 6.4 | Kommunikation: Statuspage/Announcements; Update-Frequenz und Zielgruppen | 1 |
| 6.5 | Swarming: Cross-Team Collaboration; Ownership und Handovers vermeiden | 1 |
| 6.6 | Monitoring-Events in Incidents: Alert -> Ticket Kette; Dedup und Correlation | 1 |
| 6.7 | Post-Incident Review: Blameless Postmortem; Action Items und Tracking | 1 |
| 6.8 | Known Errors: Workarounds in KEDB/KB; Verknüpfung zu Problem Tickets | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Workflow und Priorität (Einheiten 6.1 und 6.2):** Führe `bash incident.sh` aus. Lies Schritt 1 und 2. Nenne die erlaubten Übergänge und die Prioritäten der Matrix.
2. **Major Incident und Kommunikation (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Ordne die Rollen zu und rechne die Zahl der Updates nach. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Swarming und Monitoring (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Rechne die Wartezeit nach und nenne die Zahl der Incidents aus den Ereignissen.
4. **Review und Known Errors (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Lies die Zeitlinie und nenne die Kategorien mit Known-Error-Bedarf.

#### Kontrollfragen

1. Ist der Übergang von Open nach Closed erlaubt?
2. Wie viele Updates gibt es bei Highest in 4 Stunden?
3. Wie hoch ist die Wartezeit ohne Swarming?
4. Welche Kategorien brauchen einen Known Error?

### Modul 7: Problem-, Change- und Release-Workflows

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Incidents zu Problemen bündeln.
  * Nach Abschluss dieses Moduls kann der Lernende Änderungsarten unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Kalenderkonflikte erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Risiko mit Punkten bewerten.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Problem Management Workflow: Trend- und Wiederholeranalyse; Root Cause und KEDB | 1 |
| 7.2 | Change Enablement Grundlagen: Standard/Normal/Emergency; Risk vs Speed Balance | 1 |
| 7.3 | Approvals und CAB: Approval Policies; Delegation und Guardrails | 1 |
| 7.4 | Change Kalender: Freeze Windows und Wartungsfenster; Konflikte sichtbar machen | 1 |
| 7.5 | Release/Deployment Koordination: Verknüpfung zu Jira Software Releases; Go/No-Go Kriterien | 1 |
| 7.6 | Change Risikoanalyse: Impact auf SLAs/SLOs; Backout Plan Anforderungen | 1 |
| 7.7 | Emergency Changes: Fast Track mit Kontrollen; Nachträgliche Dokumentation | 1 |
| 7.8 | Reporting für Change/Problem: Change Failure Rate; Problem Backlog und Aging | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Problem und Change-Arten (Einheiten 7.1 und 7.2):** Führe `bash change.sh` aus. Lies Schritt 1 und 2. Nenne die Kategorien für Problem-Tickets und ordne die Änderungen den Arten zu.
2. **CAB und Kalender (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Beschreibe die Entscheidung und den Konflikt im Kalender. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Release und Risiko (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Nenne die Reihenfolge und rechne die Risikopunkte nach.
4. **Notfall und Reporting (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Begründe die überfällige Freigabe und rechne die Quoten nach.

#### Kontrollfragen

1. Welche Kategorie hat die meisten Incidents?
2. Wie fällt die CAB-Entscheidung aus?
3. Welche Änderungen kollidieren?
4. Wie hoch ist die Fehlschlagquote?

### Modul 8: Assets (CMDB) und Service Mapping

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Objekttypen auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Auswirkungen entlang von Beziehungen berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Importe abgleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Datenqualität prüfen.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Assets Grundlagen: Object Schemas, Types, Attributes; Naming und Ownership | 1 |
| 8.2 | Beziehungen und Graph: Dependencies modellieren; Impact Queries vorbereiten | 1 |
| 8.3 | Import und Synchronisation: CSV/Connector Konzepte; Regelmäßige Updates und Drift | 1 |
| 8.4 | Datenqualität: Pflegeprozesse, Validierung; Duplikate und veraltete CIs | 1 |
| 8.5 | Asset Integration in Tickets: Assets als Feld in Requests/Incidents; Automatisches Ausfüllen von Kontext | 1 |
| 8.6 | Service Mapping: Service -> CI -> Owner; Kritische Pfade und Tiering | 1 |
| 8.7 | Security für Assets: Zugriff auf sensible CI-Daten; Least Privilege und Audit | 1 |
| 8.8 | Troubleshooting Assets: Fehlende Objekte/Attribute; Index/Sync Probleme erkennen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Assets und Beziehungen (Einheiten 8.1 und 8.2):** Führe `bash assets.sh` aus. Lies Schritt 1 und 2. Nenne die Objekttypen und die Auswirkungen beim Ausfall von `SRV-DB`.
2. **Import und Datenqualität (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Nenne neue und entfallene Objekte sowie Duplikate und fehlende Besitzer. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Tickets und Service Mapping (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Nenne die Zuordnung der Tickets und die Komponenten des Webshops.
4. **Sicherheit und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Nenne die Rechte je Rolle und die Ursache bei „Asset nicht gefunden“.

#### Kontrollfragen

1. Wie viele Laptops hat die Liste?
2. Was ist bei Ausfall von `SRV-DB` betroffen?
3. Welches Objekt ist doppelt?
4. Welche Ursache liefert die Fehlersuche?

### Modul 9: Reporting, Dashboards und Service Reviews

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende SLA-Erfüllung je Priorität berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Pareto-Analysen lesen.
  * Nach Abschluss dieses Moduls kann der Lernende CSAT auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Perzentile statt Mittelwerte nutzen.
* **Voraussetzungen:** Modul 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | SLA Reporting: SLA Achievement, Breaches; Segmentierung nach Service/Team | 0,88 |
| 9.2 | Dashboards bauen: JQL Filters, Gadgets; Management vs Ops Views | 0,87 |
| 9.3 | Trend- und Pareto-Analyse: Top Kategorien, Wiederholer; Maßnahmenpriorisierung | 0,87 |
| 9.4 | CSAT und Experience: Umfragen, Response Rates; Bias und Interpretation | 0,88 |
| 9.5 | Operational KPIs: MTTR, MTTD, Backlog Aging; Flow Metrics und WIP | 0,88 |
| 9.6 | Service Reviews: Agenda und Entscheidungslog; Maßnahmen nachhalten | 0,87 |
| 9.7 | Data Quality für Reports: Feldvollständigkeit; Ticketklassifikation auditieren | 0,87 |
| 9.8 | Advanced Analytics: Export nach BI; SLO/Error Budget Views | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **SLA-Reporting und Dashboard (Einheiten 9.1 und 9.2):** Führe `bash reporting.sh` aus. Lies Schritt 1 und 2. Nenne die Erfüllung je Priorität und die Kennzahlen der Übersicht.
2. **Pareto und CSAT (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Rechne die kumulierten Anteile nach und nenne den Mittelwert der Bewertungen. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Kennzahlen und Review (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Vergleiche die Teams und lies die Vorlage.
4. **Datenqualität und Analyse (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Nenne die Prüfergebnisse und das 90. Perzentil.

#### Kontrollfragen

1. Bei welcher Priorität ist die Erfüllung am höchsten?
2. Welche drei Kategorien machen 70 Prozent aus?
3. Wie hoch ist der Ø CSAT?
4. Wie hoch ist das 90. Perzentil der Lösungszeit?

### Modul 10: Integrationen, APIs und Observability

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Integrationsmuster unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende API-Aufrufe mit Statuscodes lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisse deduplizieren.
  * Nach Abschluss dieses Moduls kann der Lernende Integrationen mit Testfällen prüfen.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Integration Patterns: Native Integrations vs Marketplace Apps; Sicherer Umgang mit Apps | 1 |
| 10.2 | REST API Basics: Auth (API Token/OAuth); CRUD für Issues und Kommentare | 1 |
| 10.3 | Webhooks und Automation: Events pushen; Idempotency und Retries | 1 |
| 10.4 | ChatOps: Slack/Teams Integration; Ticketaktionen und Benachrichtigungen | 1 |
| 10.5 | Observability Anbindung: APM/Logs/Metrics -> Alerts; Context Enrichment im Ticket | 1 |
| 10.6 | Event Management: Alert Dedup/Correlation; Noise Reduction und Routing | 1 |
| 10.7 | Integrationen testen: Sandbox, Testdaten; Monitoring für Integrationen | 1 |
| 10.8 | Fehlerbehebung: Auth/Rate Limits; Webhook Failures und Payloads | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Muster und REST (Einheiten 10.1 und 10.2):** Führe `bash integration.sh` aus. Lies Schritt 1 und 2. Ordne die Muster zu und beschreibe die drei Antworten des lokalen Testservers (nicht Jira).
2. **Webhooks und ChatOps (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Nenne die Antwort beim Anlegen mit und ohne Pflichtfeld und die Übersetzung des Chatbefehls. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Observability und Ereignisse (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Begründe, welche Metrik ein Ticket auslöst, und nenne die Zahl der Tickets nach der Deduplikation.
4. **Tests und Fehlerbehebung (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Nenne die drei Testfälle mit Ergebnis und ordne Statuscodes den Ursachen zu.

#### Kontrollfragen

1. Welchen Statuscode liefert der Aufruf mit falschem Token?
2. Welche Antwort liefert das Anlegen ohne `summary`?
3. Wie viele Tickets entstehen aus drei Ereignissen?
4. Was bedeutet 404?

### Modul 11: Security, Compliance und Governance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Überberechtigungen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Personenbezug mit Mustern finden.
  * Nach Abschluss dieses Moduls kann der Lernende Audit-Protokolle auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Sofortmaßnahmen bei Sicherheitsvorfällen ordnen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Berechtigungskonzepte: Projektrollen, Gruppen, Organisations; Least Privilege praktisch umsetzen | 0,88 |
| 11.2 | Daten- und Datenschutz: PII in Feldern/Anhangen; Retention und Löschkonzepte | 0,87 |
| 11.3 | Audit und Nachweise: Audit Logs nutzen; Change Historie und Nachvollziehbarkeit | 0,87 |
| 11.4 | Security Hardening: 2FA/SSO, IP Allowlisting (wo verfügbar); App Reviews und Scopes | 0,88 |
| 11.5 | Governance Standards: Templates für Projekte/Workflows; Naming, Tags, Felder katalogisieren | 0,88 |
| 11.6 | Compliance Controls: Freigaben, Vier-Augen Prinzip; Segregation of Duties in Rollen | 0,87 |
| 11.7 | Risk Management: Risiken aus Reports ableiten; Kontrollmaßnahmen definieren | 0,87 |
| 11.8 | Security Incident Handling: Verdachtsfälle melden; Forensik-Basics und Zugriffssperren | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Berechtigungen und Datenschutz (Einheiten 11.1 und 11.2):** Führe `bash governance.sh` aus. Lies Schritt 1 und 2. Nenne die Überberechtigung und die Texte mit Personenbezug.
2. **Audit und Härtung (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Werte das Protokoll aus und nenne die Abweichungen der Härtung. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **Standards und Kontrollen (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Nenne die Namen, die dem Muster nicht entsprechen, und ordne Kontrollen Nachweisen zu.
4. **Risiko und Sicherheitsvorfall (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Rechne die Risikowerte nach und nenne die Reihenfolge der Sofortmaßnahmen.

#### Kontrollfragen

1. Welche Gruppe hat zu viele Rollen?
2. Welcher Text enthält Personenbezug?
3. Welche Härtungseinstellungen weichen ab?
4. Welches Risiko ist höher?

### Modul 12: Skalierung, Betrieb, Migration und Continuous Improvement

* **Priorität:** 3 (Vertiefung)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Last je Team berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Importdauer schätzen.
  * Nach Abschluss dieses Moduls kann der Lernende RPO-Lücken erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Lizenzkosten und Maßnahmen priorisieren.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Skalierungsstrategien: Team-Topologien, Multi-Project; Shared Schemas vs Autonomie | 0,88 |
| 12.2 | Betriebsprozesse: Admin Runbooks; Change Management für Konfig | 0,87 |
| 12.3 | Migration: Server/DC -> Cloud: Daten, Apps, Nutzer; Cutover Planung und Risiken | 0,87 |
| 12.4 | Performance und Limits: Rate Limits, Indexing; Konfigurationsgrenzen erkennen | 0,88 |
| 12.5 | BCDR: Backup/Export, Restore Tests; DR-Runbooks und Übungen | 0,88 |
| 12.6 | Kostensteuerung: Lizenzmodelle, Agent Seats; App Sprawl und Konsolidierung | 0,87 |
| 12.7 | Continual Improvement: Improvement Register; Messbare Ziele und Reviews | 0,87 |
| 12.8 | Troubleshooting im Betrieb: Logische Checks, Support Cases; Incident patterns und Preventive Actions | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Skalierung und Betriebsprozesse (Einheiten 12.1 und 12.2):** Führe `bash betrieb.sh` aus. Lies Schritt 1 und 2. Rechne die Last je Agent nach und nenne die Rhythmen der Betriebsaufgaben.
2. **Migration und Limits (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Rechne die Importzeit nach und nenne die Regel mit hoher Last. Optional (nicht ausgeführt): Wiederhole das in einer JSM-Testinstanz und vergleiche.
3. **BCDR und Kosten (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Nenne die Lücke und rechne die ungenutzten Lizenzen nach.
4. **Verbesserung und Fehlersuche (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Begründe die Reihenfolge der Maßnahmen und nenne die Ursache der wachsenden Warteschlange.

#### Kontrollfragen

1. Welches Team hat die höchste Last je Agent?
2. Wie lange dauert der Import?
3. Wie hoch sind die Kosten ungenutzter Lizenzen?
4. Welche Maßnahme steht oben?
