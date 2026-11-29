# Lehrplan: ServiceNow

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in IT-Betrieb (Incidents, Anfragen, Änderungen) und in der Befehlszeile; Erfahrung mit ServiceNow oder ITIL ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 92 UE (zu 45 Minuten; 69 Stunden) |
| **Fokus-Technologien** | Plattform und ITSM-Einordnung, Instanzen, Architektur und Deployment, Datenmodell, CMDB und Datenqualität, Oberflächen und Portal, ITSM-Kernprozesse, Service Catalog und Knowledge, Flow Designer und IntegrationHub, Scripting und App Engine, Security, Zugriff und Governance, Integrationen und Observability, Reporting und Performance Analytics sowie Updates, Migration und BCDR |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die ServiceNow-Dokumentation. **Es lief keine ServiceNow-Instanz.** Die Übungsskripte sind **Python- und SQLite-Modelle mit erfundenen Daten** (60 Beispiel-Incidents und 8 Konfigurationsobjekte aus `sn_daten.py`); echt sind Rechnungen und Abfragen auf diesen Daten sowie ein **lokaler HTTP-Testserver** auf `127.0.0.1` für die API-Übung. **Glide-Skripte, Flow Designer, IntegrationHub und MID Server wurden nicht ausgeführt**, sie erscheinen als Konzept und als Python-Modell. Aussagen zu Funktionen, Namen, Releases, Limits und Lizenzen von ServiceNow sind Fachwissen und **nicht bestätigt**. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | ServiceNow Plattform-Übersicht und ITSM Einordnung | 1 | 6 |
| 2 | Instance, Architektur und Deployment | 1 | 7 |
| 3 | Datenmodell: Tabellen, CMDB-Grundlagen und Datenqualität | 1 | 8 |
| 4 | UI/UX: Listen, Formulare, Service Portal und UX | 2 | 7 |
| 5 | ITSM Kernprozesse in ServiceNow | 1 | 8 |
| 6 | Service Catalog, Request Fulfillment und Knowledge | 1 | 8 |
| 7 | Automation: Flow Designer, IntegrationHub und Orchestrierung | 2 | 8 |
| 8 | Scripting und App Engine | 2 | 9 |
| 9 | Security, Zugriff, Compliance und Governance | 1 | 8 |
| 10 | Integrationen, APIs und Observability | 2 | 8 |
| 11 | Reporting, Performance Analytics und Service Reviews | 2 | 7 |
| 12 | Lifecycle: Updates, Releases, Migration und BCDR | 1 | 8 |
| **Gesamt** | 12 Module | 7 × Priorität 1, 5 × Priorität 2 | **92** |

**Priorität 1** (Pflicht) sind die Module 1, 2, 3, 5, 6, 9 und 12 (53 UE). **Priorität 2** (empfohlen) sind die Module 4, 7, 8, 10 und 11 (39 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „ServiceNow“ (Kopie; Original unverändert) mit 12 Modulen und 96 Einheiten. Es wurde **keine externe Quelle** (ServiceNow-Dokumentation, ITIL, Handbücher) gelesen. Aussagen zu Funktionen, Namen und Limits sind Fachwissen und **nicht bestätigt**; Zahlen, Namen und Datensätze sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind aus dem Blatt „Lehrplan in Modulen“ übernommen (92 UE). Das Blatt „Lehrplan in Details“ summiert sich auf 108 Stunden; die Einheitenstunden wurden deshalb gleichmäßig auf die Modulsummen verteilt (siehe Korrekturen).

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3 (SQLite ist Teil von Python). Für den optionalen Teil der Aufgaben ist eine ServiceNow-Entwicklerinstanz sinnvoll; sie wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/sn34` und räumen am Ende auf. Die Beispieldaten erzeugt `sn_daten.py` (fester Zufallsstartwert, daher gleiche Zahlen bei jedem Lauf). Modul 10 startet einen lokalen Testserver auf `127.0.0.1:18134`.

**Nicht ausgeführt:** Alles, was ServiceNow, Glide-API, Flow Designer, IntegrationHub, MID Server, ACLs, Performance Analytics und die Plattform-Schnittstellen betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: ServiceNow Plattform-Übersicht und ITSM Einordnung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Plattformbegriffe sauber abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende Wert aus Nutzen, Kosten und Risiko rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Konfiguration von Custom Code unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Namensstandards prüfen.
* **Voraussetzungen:** Grundkenntnisse IT-Betrieb.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Plattform und Produkte: ITSM/ITOM/ESM und typische Einsatzszenarien; Wann Plattform vs Spezialtool | 0,75 |
| 1.2 | Grundbegriffe: Table, Record, Task, Field, Form/List; Sys_id und Referenzen | 0,75 |
| 1.3 | Service Value und Stakeholder: Customer/User/Sponsor Rollen; Value = Nutzen - Kosten - Risiko | 0,75 |
| 1.4 | Prozesslandkarte: Incident/Request/Problem/Change und Abgrenzung; End-to-End Wertströme skizzieren | 0,75 |
| 1.5 | Daten und Konfiguration: Konfiguration vs Custom Code; Upgrade-Fähigkeit als Leitprinzip | 0,75 |
| 1.6 | Arbeitsweise und Rollen: Admin, Developer, Process Owner, Platform Owner; RACI und Entscheidungspfade | 0,75 |
| 1.7 | Terminologie-Standards: Naming für Tabellen/Felder/States; Dokumentationspflichten | 0,75 |
| 1.8 | Anti-Patterns: Übercustomizing, Shadow IT; Unklare Ownership und fehlende Messung | 0,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Plattform und Begriffe (Einheiten 1.1 und 1.2):** Führe `bash plattform.sh` aus. Lies Schritt 1 und 2. Ordne die vier Anforderungen dem Einsatzszenario zu und nenne Tabellen und Felder des Modells.
2. **Wert und Prozesse (Einheiten 1.3 und 1.4):** Lies Schritt 3 und 4. Rechne den Wert beider Vorschläge nach und nenne die Incidents je Zustand. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Konfiguration und Rollen (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6. Begründe, welche Änderungen upgrade-sicher sind, und nenne, wer entscheidet.
4. **Namen und Anti-Patterns (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8. Nenne die Namen, die nicht dem Muster entsprechen, und die Warnzeichen der Kennzahlen.

#### Kontrollfragen

1. Wie viele Incidents sind gelöst?
2. Welcher Vorschlag hat den höheren Wert?
3. Welche Änderung ist upgrade-sicher?
4. Welche Namen entsprechen nicht dem Muster?

### Modul 2: Instance, Architektur und Deployment

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Umgebungen und Datenmaskierung beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Update-Set-Abhängigkeiten prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Wartungsfenster planen.
  * Nach Abschluss dieses Moduls kann der Lernende Protokolle und Health Checks auswerten.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Instance-Typen und Umgebungen: Dev/Test/UAT/Prod und Datenmaskierung; Release-Gates und Promotion | 0,88 |
| 2.2 | Architektur und Komponenten: Application Node(s), DB, Search; MID Server Rolle und Platzierung | 0,87 |
| 2.3 | Identity und Zugriffe: SSO/MFA Grundlagen; ServiceNow Benutzer vs externe Identitäten | 0,87 |
| 2.4 | Konfigurationsmanagement: Update Sets vs App Repo; Baseline und Dokumentation | 0,88 |
| 2.5 | Release und Patch Management: Family Releases, Patches, Hotfix; Maintenance Fenster und Kommunikation | 0,88 |
| 2.6 | Skalierung und Performance: Nodes, Caching, Indizierung; Grenzen durch Scripts/Queries | 0,87 |
| 2.7 | Logging und Diagnose: System Logs, Transaction Logs; Fehlerbilder: Jobs, MID, Integrationen | 0,87 |
| 2.8 | Betriebsrunbooks: Health Checks und Daily Ops; Backup/Restore Grundprinzipien | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Umgebungen und Architektur (Einheiten 2.1 und 2.2):** Führe `bash instance.sh` aus. Lies Schritt 1 und 2. Beschreibe die Umgebungen mit Datenhaltung und nenne die Platzierung des MID Servers.
2. **Identity und Update Sets (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Nenne die Anmeldeart je Nutzergruppe und die fehlenden Abhängigkeiten. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Wartung und Skalierung (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Nenne die Ankündigungstermine und ordne die Abfragen.
4. **Logging und Health Check (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Zähle die Fehler und nenne die Abweichung des Health Checks.

#### Kontrollfragen

1. Welche Umgebungen haben maskierte Daten?
2. Was fehlt dem Update Set `US-Regel`?
3. Wann ist die Erinnerung?
4. Welche Prüfung weicht ab?

### Modul 3: Datenmodell: Tabellen, CMDB-Grundlagen und Datenqualität

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Felder und Referenzen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende CMDB-Governance anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende Datenqualität messen.
  * Nach Abschluss dieses Moduls kann der Lernende Auswirkungen entlang von Beziehungen berechnen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Dictionary und Felder: Feldtypen, Default Values; Choice Lists und Referenzen | 1 |
| 3.2 | Beziehungen im Datenmodell: Reference, Glide List, Many-to-Many; Data Normalization | 1 |
| 3.3 | CMDB Grundbegriffe: CI Klassen, Common Services Data Model (CSDM) Einordnung; Relationship Types | 1 |
| 3.4 | CMDB Governance: Ownership, Lifecycle, CI Policies; Stichproben und Qualitätskontrollen | 1 |
| 3.5 | Discovery/Import Grundlagen: Datenquellen und Import Sets; Reconciliation und Duplikate | 1 |
| 3.6 | Datenqualität messen: Completeness/Accuracy/Timeliness; Dashboards für Data Quality | 1 |
| 3.7 | Impact-Analyse: CI Beziehungen in Incident/Change nutzen; Critical Path identifizieren | 1 |
| 3.8 | Troubleshooting Daten: Falsche Referenzen, verwaiste CIs; Performance bei grossen Tabellen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Felder und Beziehungen (Einheiten 3.1 und 3.2):** Führe `bash datenmodell.sh` aus. Lies Schritt 1 und 2. Nenne Feldtypen und Auswahlwerte und finde die unbekannten Referenzen.
2. **Klassen und Governance (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Nenne Klassen, Beziehungstypen, Objekte ohne Besitzer und überfällige Prüfungen. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Import und Datenqualität (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Nenne neue und fehlende Objekte und rechne Vollständigkeit und Aktualität nach.
4. **Impact und Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Nenne die Auswirkung beim Ausfall von `srv-db01` und `sw-core01` und die verwaiste Beziehung.

#### Kontrollfragen

1. Welcher CI-Name in den Incidents ist unbekannt?
2. Welche Objekte haben keinen Besitzer?
3. Wie hoch ist die Vollständigkeit?
4. Was ist bei Ausfall von `srv-db01` betroffen?

### Modul 4: UI/UX: Listen, Formulare, Service Portal und UX

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Listen filtern und sortieren.
  * Nach Abschluss dieses Moduls kann der Lernende Formularregeln beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Eingaben validieren.
  * Nach Abschluss dieses Moduls kann der Lernende Regelkonflikte erkennen.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Listen-Design: Filter, Views, Personalized Lists; Sinnvolle Spalten und Sorting | 0,88 |
| 4.2 | Formulare und Layout: Sections, Related Lists; UI Policies und Read-only/Visible Regeln | 0,87 |
| 4.3 | Client Validierung: Client Scripts (onChange/onSubmit); Fehlermeldungen und UX | 0,87 |
| 4.4 | Service Portal Basics: Widgets, Catalog UX; Branding und Navigation | 0,88 |
| 4.5 | Now Experience / UI Builder: Workspaces Grundlagen; Komponenten und Datenbinding | 0,88 |
| 4.6 | Approvals und UX: Approval UX und Delegation; Auditierbare Entscheidungen | 0,87 |
| 4.7 | Accessibility und Standards: Barrierefreiheit und Konsistenz; Formulare für Datenqualität | 0,87 |
| 4.8 | Fehlerbilder: Falsche UI Policies; Client Script Konflikte und Ladezeiten | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Listen und Formulare (Einheiten 4.1 und 4.2):** Führe `bash ui.sh` aus. Lies Schritt 1 und 2. Nenne die Treffer der Liste und die Regeln je Zustand.
2. **Validierung und Portal (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Nenne die Fehler der Eingabe und bewerte die Klickpfade. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Workspaces und Approvals (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Nenne die gebundenen Spalten und die Vertretung.
4. **Barrierefreiheit und Konflikte (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Nenne das Feld ohne Beschriftung und den Regelkonflikt.

#### Kontrollfragen

1. Wie viele Zeilen zeigt die Abfrage (Grenze 5)?
2. Was passiert bei Zustand Resolved?
3. Welches Feld hat keine Beschriftung?
4. Welche Regeln stehen im Konflikt?

### Modul 5: ITSM Kernprozesse in ServiceNow

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Prioritäten ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende Zeiten eines Major Incidents lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Änderungsarten unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende SLA-Erfüllung berechnen.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Incident Management in SN: Restore Service schnell und sicher; Kategorien, Priorität, Assignment | 1 |
| 5.2 | Major Incident: Rollen, War Room, Communication; Timeline und Post-Incident Review | 1 |
| 5.3 | Service Request Management: Standard Requests, Fulfillment Tasks; Genehmigungen und Automatisierung | 1 |
| 5.4 | Problem Management: Wiederholer, Root Cause, Known Error; KEDB/KB Verknüpfung | 1 |
| 5.5 | Change Enablement: Standard/Normal/Emergency; Risk, Approvals, CAB | 1 |
| 5.6 | SLA und OLA: SLA Definition, Calendars; Start/Stop/Pause Regeln | 1 |
| 5.7 | Eskalation und Swarming: Zeit-/Facheskalation; Swarm Patterns und Ownership | 1 |
| 5.8 | Operational Controls: Templates, Pflichtfelder, Quality Gates; Definition of Done für Tickets | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Incident und Major Incident (Einheiten 5.1 und 5.2):** Führe `bash itsm.sh` aus. Lies Schritt 1 und 2. Nenne die Priorität je Kombination und die Zeiten der Zeitlinie.
2. **Request und Problem (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Nenne die Aufgaben einer Anfrage und die Kategorien mit Problemkandidaten. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Change und SLA (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6. Ordne Änderungen den Arten zu und nenne die Erfüllung je Priorität.
4. **Eskalation und Kontrollen (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8. Nenne die Wartezeit mit und ohne Swarming und die Wiedereröffnungen.

#### Kontrollfragen

1. Welche Priorität ergibt Auswirkung 2 und Dringlichkeit 2?
2. Wie lange dauert es bis zur Behebung?
3. Welche Kategorie hat die meisten Incidents?
4. Wie viele Incidents der Priorität 3 sind im Ziel?

### Modul 6: Service Catalog, Request Fulfillment und Knowledge

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Variablen validieren.
  * Nach Abschluss dieses Moduls kann der Lernende Anfragen in Aufgaben zerlegen.
  * Nach Abschluss dieses Moduls kann der Lernende Wirkung von Wissen berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende zu komplexe Einträge erkennen.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Catalog Item Design: Variables, Variable Sets; Datenqualität durch Validierung | 1 |
| 6.2 | Request Fulfillment: RITM/SC Task Logik; Assignment und Handover | 1 |
| 6.3 | Approvals: Approval Policies; Delegation und Exceptions | 1 |
| 6.4 | Knowledge Management: KB Struktur, Artikel-Lifecycle; KCS-nahe Arbeitsweise | 1 |
| 6.5 | Deflection: Suggested Articles; Messung von Ticketvermeidung | 1 |
| 6.6 | Virtual Agent Einordnung: Use Cases und Grenzen; Handover zu Agent | 1 |
| 6.7 | Service Offerings: Service Portfolio/Offerings; Kopplung zu SLAs | 1 |
| 6.8 | Fehlerbilder: Katalog zu komplex; Falsche Variablen/Permissions | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Katalog und Fulfillment (Einheiten 6.1 und 6.2):** Führe `bash katalog.sh` aus. Lies Schritt 1 und 2. Nenne die ungültigen Eingaben und die Aufgaben je Anfrage.
2. **Genehmigungen und Wissen (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Nenne die Genehmiger und den veralteten Artikel. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Deflection und Virtual Agent (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Rechne die Wirkung nach und nenne die Übergabe.
4. **Angebote und Fehlerbilder (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Nenne die Ziele je Angebot und den zu komplexen Katalogeintrag.

#### Kontrollfragen

1. Welche Eingaben sind ungültig?
2. Welcher Artikel ist veraltet?
3. Wie hoch ist die Wirkung von „VPN einrichten“?
4. Welcher Eintrag ist zu komplex?

### Modul 7: Automation: Flow Designer, IntegrationHub und Orchestrierung

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Flows als Funktion beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Wiederholungen planen.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisse deduplizieren.
  * Nach Abschluss dieses Moduls kann der Lernende Klartext-Geheimnisse finden.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Flow Designer Grundlagen: Flows, Subflows, Triggers; Wiederverwendung und Standards | 1 |
| 7.2 | Error Handling: Try/Catch Patterns; Retries und Dead-letter Logik | 1 |
| 7.3 | IntegrationHub Konzepte: Spokes, Actions, Data Pills; Credentials und Connections | 1 |
| 7.4 | Orchestrierung: MID Server Actions; Runbook Automation Basics | 1 |
| 7.5 | Event-driven Automation: Events, Business Events; Idempotency und Deduplizierung | 1 |
| 7.6 | Sicherheit in Automation: Least Privilege für Credentials; Secrets Handling und Audit | 1 |
| 7.7 | Testing von Flows: Test Framework, Sub-Prod Tests; Regression Checks | 1 |
| 7.8 | Fehlerbehebung: Flow läuft nicht: Logs/Execution Details; Timeouts und Rate Limits | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Flows und Fehlerbehandlung (Einheiten 7.1 und 7.2):** Führe `bash automation.sh` aus. Lies Schritt 1 und 2. Nenne die Aktionen und die Wartezeiten der Wiederholungen.
2. **Datenfluss und Orchestrierung (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Nenne den durchgereichten Text und die Reihenfolge. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Ereignisse und Sicherheit (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Nenne die Zahl der Aufträge und den Flow mit Klartext-Geheimnis.
4. **Tests und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Nenne den fehlgeschlagenen Testfall und die Ursache.

#### Kontrollfragen

1. Welche Wartezeiten haben die Wiederholungen?
2. Wie lautet die Reihenfolge der Orchestrierung?
3. Welcher Flow enthält ein Klartext-Geheimnis?
4. Welche Ursache liefert die Fehlersuche?

### Modul 8: Scripting und App Engine

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Ausführungsreihenfolge beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende N+1-Abfragen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Namensräume prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Testquoten berechnen.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Business Rules: Before/After/Async; Performance und Transaktionseinfluss | 1 |
| 8.2 | Script Includes: Wiederverwendbarer Code; Scoped vs Global und API Design | 1 |
| 8.3 | Glide API Essentials: GlideRecord Best Practices; Sichere Queries und Indizes | 1,5 |
| 8.4 | Client Scripts: onLoad/onChange/onSubmit; Validierung und UX | 1 |
| 8.5 | UI Actions und UI Policies: Aktionen und Conditionals; Governance für UI Changes | 1 |
| 8.6 | Scoped Apps (App Engine): Scope, Tables, App Files; Update-sichere Entwicklung | 1,5 |
| 8.7 | Source Control und DevOps: Git Integration, Branching; Promotions und Reviews | 1 |
| 8.8 | Testing und Code Quality: ATF Basics; Code Reviews und Linting-Ansatz | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Business Rules und Funktionen (Einheiten 8.1 und 8.2):** Führe `bash scripting.sh` aus. Lies Schritt 1 und 2. Nenne die Reihenfolge der Kette und die Ergebnisse der Funktion. Es läuft kein JavaScript, die Funktion ist ein Python-Modell.
2. **Abfragen und Client Scripts (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Vergleiche die Zahl der Abfragen und nenne die Meldungen. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **UI Actions und Scoped Apps (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Nenne die Zustände mit sichtbarer Schaltfläche und die Tabellen im Namensraum.
4. **Source Control und Tests (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Nenne die Schritte der Änderung und die Testquote.

#### Kontrollfragen

1. Welche Abfragezahl hat der N+1-Ansatz?
2. Wann ist die Schaltfläche „Lösen“ sichtbar?
3. Welche Tabellen liegen außerhalb des Namensraums?
4. Wie hoch ist die Testquote?

### Modul 9: Security, Zugriff, Compliance und Governance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Überberechtigungen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Zugriffsregeln nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende Audit-Protokolle auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Funktionstrennung prüfen.
* **Voraussetzungen:** Modul 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Rollen und Gruppen: RBAC Modell, Delegated Admin; Least Privilege umsetzen | 1 |
| 9.2 | ACLs: Table/Field ACLs; Condition Scripts und Debugging | 1 |
| 9.3 | Daten- und Datenschutz: PII Felder, Maskierung; Retention und Löschkonzepte | 1 |
| 9.4 | Audit und Nachweise: Audit Logs, History; Change Nachvollziehbarkeit | 1 |
| 9.5 | Secure Configuration: Hardening, Security Center Einordnung; App Scopes und Permissions | 1 |
| 9.6 | Governance Standards: Naming, Templates, Catalog Standards; Design Authority/CAB für Plattform | 1 |
| 9.7 | Segregation of Duties: Trennung Dev/Prod, Approvals; Notfallzugriffe (Break-glass) | 1 |
| 9.8 | Security Incident Handling: Verdachtsfälle, Access Reviews; Sperren, Forensik-Basics | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Rollen und ACLs (Einheiten 9.1 und 9.2):** Führe `bash security.sh` aus. Lies Schritt 1 und 2. Nenne die Überberechtigung und die Entscheidungen der Zugriffsprüfung.
2. **Datenschutz und Audit (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Nenne die Texte mit Personenbezug und die Änderungen je Person. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Härtung und Standards (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Nenne die Abweichungen und den Namen ohne Muster.
4. **Funktionstrennung und Vorfall (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Nenne den Verstoß und die Reihenfolge der Sofortmaßnahmen.

#### Kontrollfragen

1. Welche Gruppe hat zu viele Rollen?
2. Wird der Lesezugriff auf fremde Incidents erlaubt?
3. Welche Einstellungen weichen ab?
4. Welcher Fall verstößt gegen die Funktionstrennung?

### Modul 10: Integrationen, APIs und Observability

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende API-Antworten lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Muster unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisse korrelieren.
  * Nach Abschluss dieses Moduls kann der Lernende Statuscodes zuordnen.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | REST API: Auth (OAuth/API Keys), Endpunkte; CRUD für Records und Attachments | 1 |
| 10.2 | Inbound/Outbound Integrationen: Webhooks, IntegrationHub; Mapping und Transformation | 1 |
| 10.3 | MID Server Integrationen: On-Prem Systeme anbinden; Netzwerk und Proxy Patterns | 1 |
| 10.4 | CMDB/Discovery/Monitoring: Discovery Daten nutzen; Monitoring Events zu Incidents | 1 |
| 10.5 | Observability Patterns: Alert->Incident, Enrichment; Dedup/Correlation und Routing | 1 |
| 10.6 | Event Management: Event Rules, Alert Noise Reduction; Runbooks verknüpfen | 1 |
| 10.7 | Integration Testing: Sandbox, Testdaten, Contract Tests; Monitoring der Integrationen | 1 |
| 10.8 | Fehlerbehebung: Rate Limits, Auth Fehler; Payload Debugging und Retries | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **REST und Muster (Einheiten 10.1 und 10.2):** Führe `bash integration.sh` aus. Lies Schritt 1 und 2. Beschreibe die drei Antworten des lokalen Testservers (nicht ServiceNow) und ordne die Muster zu.
2. **Anlegen und MID Server (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Nenne die Antwort mit und ohne Pflichtfeld und die Richtung der Verbindung. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Observability und Events (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Nenne die Metrik mit Schwellenüberschreitung und die Zahl der Alarme.
4. **Tests und Statuscodes (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Nenne die Testfälle und ordne Statuscodes den Ursachen zu.

#### Kontrollfragen

1. Welchen Statuscode liefert falscher Token?
2. Welche Antwort liefert das Anlegen ohne `short_description`?
3. Wie viele Alarme entstehen aus 3 CPU-Ereignissen?
4. Was bedeutet 429?

### Modul 11: Reporting, Performance Analytics und Service Reviews

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen definieren.
  * Nach Abschluss dieses Moduls kann der Lernende Trends lesen.
  * Nach Abschluss dieses Moduls kann der Lernende SLA-Erfüllung je Gruppe berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Perzentile nutzen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Report Builder: Filter, Gruppen, Zeitreihen; Saubere Definitionen für KPIs | 0,88 |
| 11.2 | Dashboards: Zielgruppen: Ops/Management; Drill-down und Ownership | 0,87 |
| 11.3 | Performance Analytics: Indicators, Breakdowns; Targets und Trends | 0,87 |
| 11.4 | Operational KPIs: MTTR, Backlog Aging, FCR; Flow Metrics und WIP | 0,88 |
| 11.5 | SLA Reporting: Achievement, Breaches; Segmentierung nach Service/Team | 0,88 |
| 11.6 | Service Reviews: Agenda, Decision Log; Maßnahmen nachhalten | 0,87 |
| 11.7 | Data Quality für Reporting: Pflichtfelder, Klassifikation; Stichproben und Korrekturen | 0,87 |
| 11.8 | Storytelling: Kontext, Ursachen, Maßnahmen; Avoid Vanity Metrics | 0,88 |

#### Praxisaufgaben (Hands-on Lab)

1. **Report und Dashboard (Einheiten 11.1 und 11.2):** Führe `bash reporting.sh` aus. Lies Schritt 1 und 2. Nenne die Zahlen je Zustand und die Übersicht.
2. **Trend und Kennzahlen (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Nenne die Veränderung zur Vorwoche und Ø Lösungszeit. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **SLA und Review (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Nenne die Erfüllung je Gruppe und die Entscheidungen.
4. **Datenqualität und Aussage (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Nenne die Prüfergebnisse und das 90. Perzentil.

#### Kontrollfragen

1. Wie viele Incidents sind offen?
2. Wie ist der Trend von KW 45 zu KW 46?
3. Bei welchen Gruppen ist die Erfüllung am höchsten?
4. Wie hoch ist das 90. Perzentil?

### Modul 12: Lifecycle: Updates, Releases, Migration und BCDR

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Update-Set-Reihenfolge ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende Go/No-Go anhand von Fristen entscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Wiederherstellung prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende RPO-Lücken erkennen.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Update Sets richtig nutzen: Scope und Abhängigkeiten; Collision Handling und Best Practices | 1 |
| 12.2 | Upgrade Prozess: Family Upgrade Steps; Regression Tests und ATF | 1 |
| 12.3 | Release Management: Change Kalender, Freeze Windows; Go/No-Go Kriterien | 1 |
| 12.4 | Migration/Cutover: Datenmigration, Integrationen; Rollback/Backout Plan | 1 |
| 12.5 | Instance Backup/Restore: Backup Arten und Grenzen; Restore Tests und Nachweise | 1 |
| 12.6 | BCDR: RTO/RPO, DR Runbooks; Übungen und Lessons Learned | 1 |
| 12.7 | Performance nach Upgrade: Baseline vs Post-Upgrade; Scripts/Queries optimieren | 1 |
| 12.8 | Continual Improvement: Improvement Register; Reifegrad und Roadmap | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Update Sets und Upgrade (Einheiten 12.1 und 12.2):** Führe `bash lifecycle.sh` aus. Lies Schritt 1 und 2. Nenne die Reihenfolge und den Test mit Befund.
2. **Release und Migration (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Nenne Go oder No-Go je Termin und die Dauer der Migration. Optional (nicht ausgeführt): Wiederhole das in einer Entwicklerinstanz und vergleiche.
3. **Backup und BCDR (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Nenne das Ergebnis des Wiederherstellungstests und die Lücke.
4. **Performance und Verbesserung (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Nenne die Veränderung der Messwerte und die Reihenfolge der Maßnahmen.

#### Kontrollfragen

1. In welcher Reihenfolge werden die Update Sets eingespielt?
2. Welcher Test fällt nach dem Upgrade aus?
3. Wie lange dauert die Migration?
4. Welche Maßnahme steht oben?
