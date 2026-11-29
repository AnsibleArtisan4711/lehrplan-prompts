# Lehrplan: Microsoft Defender

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Windows, Active Directory und Microsoft 365, in der Befehlszeile und im Umgang mit Tabellen und Protokollen; Erfahrung mit Sicherheitswerkzeugen ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 110 UE (zu 45 Minuten; 82,5 Stunden) |
| **Fokus-Technologien** | Defender-XDR-Zielbild, Defender for Endpoint, Schwachstellenverwaltung und Exposure, Defender for Office 365, Defender for Identity, Defender for Cloud Apps, Defender for Cloud, Incident-Management und automatisierte Reaktion, Advanced Hunting mit KQL, Governance und Betriebsmodell, Automation mit APIs, Sentinel und SOAR sowie Migration, Kosten, Resilienz und BCDR |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die Microsoft-Dokumentation. **Es lief kein Microsoft Defender, kein Microsoft 365, kein Entra ID, kein Active Directory, kein Sentinel, kein Azure und kein KQL-Dienst.** Die Übungsskripte sind **Python-Modelle mit erfundenen Daten** (Alarme, Geräte, Ereignisse, Rollen, Kosten); echt sind nur einzelne Auswertungen von Textdateien, Joins in pandas und Aufrufe eines **lokalen Testservers** auf `127.0.0.1`. **KQL-Abfragen stehen als Text und wurden nicht ausgeführt**; die gleichwertige Auswertung läuft in pandas. Aussagen zu Funktionen, Namen, Lizenzen und Grenzwerten von Microsoft sind Fachwissen und **nicht bestätigt**. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Architektur und Defender-XDR-Zielbild | 1 | 8 |
| 2 | Defender for Endpoint und Endpoint Security | 1 | 10 |
| 3 | Defender Vulnerability Management und Exposure | 1 | 9 |
| 4 | Defender for Office 365 und Collaboration Security | 1 | 9 |
| 5 | Defender for Identity und Identitätsschutz | 1 | 9 |
| 6 | Defender for Cloud Apps und SaaS Security | 1 | 9 |
| 7 | Defender for Cloud und Cloud Workload Protection | 1 | 10 |
| 8 | Incident Management und Automated Response | 1 | 9 |
| 9 | Advanced Hunting, KQL und Threat Hunting | 1 | 10 |
| 10 | Governance, RBAC, Compliance und Betriebsmodell | 2 | 8 |
| 11 | Automation, APIs, Sentinel und SOAR | 2 | 10 |
| 12 | Migration, Kosten, Resilienz und BCDR | 2 | 9 |
| **Gesamt** | 12 Module | 9 × Priorität 1, 3 × Priorität 2 | **110** |

**Priorität 1** (Pflicht) sind die Module 1 bis 9 (83 UE). **Priorität 2** (empfohlen) sind die Module 10 bis 12 (27 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan. Einzelne Einheiten innerhalb eines Moduls tragen im Excel eine abweichende Priorität (z. B. 2 oder 3); sie sind im Lehrplan nicht gesondert ausgewiesen.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Microsoft Defender“ (Kopie; Original unverändert) mit 12 Modulen, 96 Einheiten, 110 UE. Es wurde **keine externe Quelle** (Microsoft Learn, Handbücher) gelesen. Aussagen zu Funktionen, Namen und Lizenzen sind Fachwissen und **nicht bestätigt**; Zahlen, Namen und Adressen sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitentitel sind im Excel schematisch formuliert; die Aufgaben konkretisieren sie.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3 (für Modul 9 zusätzlich `pandas`). Für den optionalen Teil der Aufgaben ist ein Microsoft-365-Testtenant mit Defender-Testlizenzen sinnvoll; er wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/df11` und räumen am Ende auf. Modul 9 legt die Testtabellen in `tabellen.py` an, Modul 11 startet einen lokalen Testserver auf `127.0.0.1:18111`.

**Nicht ausgeführt:** Alles, was Defender, Microsoft 365, Entra ID, Sentinel, Azure, Graph, PowerShell und KQL-Dienste betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Architektur und Defender-XDR-Zielbild

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Signale aus mehreren Bereichen zu Vorfällen verbinden.
  * Nach Abschluss dieses Moduls kann der Lernende Pre-Breach und Post-Breach unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Rollen nach Least Privilege zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Rollout in Wellen planen.
* **Voraussetzungen:** Grundkenntnisse Microsoft 365.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Defender-XDR-Überblick: Schutzbereiche Endpoint, Identität, E-Mail, Apps und Cloud einordnen; XDR als Korrelation von Signalen über Angriffsketten verstehen | 1 |
| 1.2 | Unified Defender Portal: security.microsoft.com als zentrale Arbeitsoberfläche nutzen; Incidents, Alerts, Hunting und Einstellungen auffinden | 1 |
| 1.3 | Pre-Breach und Post-Breach: Prävention, Exposure Management, Detection und Response unterscheiden; SecOps-Prozesse an Angriffspfaden ausrichten | 1 |
| 1.4 | Lizenzierung und Komponenten: Defender for Endpoint, Office 365, Identity, Cloud Apps und Cloud abgrenzen; Funktionsumfang nach Lizenz realistisch planen | 1 |
| 1.5 | Tenant- und Rollenmodell: RBAC, Rollen und Zustandsverwaltung für Security Teams planen; Least Privilege für Defender-Administration anwenden | 1 |
| 1.6 | Datenfluss und Signale: Telemetriequellen und Korrelation verstehen; Signalqualität als Grundlage für Incident Response bewerten | 1 |
| 1.7 | Rolloutstrategie: Pilot, Wellenmodell und Betriebsübergabe planen; Auswirkungen auf SOC, IT und Fachbereiche berücksichtigen | 1 |
| 1.8 | Zielarchitektur: Defender-Baseline für Hybrid- und Cloud-Umgebung skizzieren; Governance, Monitoring und Automation direkt einplanen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **XDR und Portal (Einheiten 1.1 und 1.2):** Führe `bash xdr.sh` aus. Lies Schritt 1 und 2. Erkläre, warum die drei Alarme von `anna` zu einem Vorfall gehören, und ordne vier Aufgaben dem passenden Arbeitsbereich zu.
2. **Phasen und Pakete (Einheiten 1.3 und 1.4):** Lies Schritt 3 und 4. Ordne die Maßnahmen Pre-Breach oder Post-Breach zu und nenne, was dem Paket „Basis“ fehlt. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Rollen und Signale (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6. Nenne die kleinste Rolle je Aufgabe und begründe, welches Signal die Qualitätsprüfung nicht besteht.
4. **Rollout und Zielarchitektur (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8. Rechne die Wellen nach und nenne die offenen Punkte der Baseline.

#### Kontrollfragen

1. Warum werden die Alarme von `anna` zusammengefasst?
2. Was deckt „Paket Plus“ im Beispiel nicht ab?
3. Welches Signal hat zu geringe Qualität?
4. Wie viele Punkte der Baseline sind erfüllt?

### Modul 2: Defender for Endpoint und Endpoint Security

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Onboarding-Methoden wählen.
  * Nach Abschluss dieses Moduls kann der Lernende Geräteeinstellungen gegen eine Vorgabe prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Prozessbäume lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Isolation mit Audit-Eintrag begründen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | MDE-Architektur: Sensor, Cloud Service und Portal-Funktionen einordnen; Windows, macOS, Linux und Server-Szenarien unterscheiden | 1,25 |
| 2.2 | Onboarding-Methoden: Intune, Configuration Manager, GPO und Script-Deployment vergleichen; Pilotgruppen und Device-Tags planen | 1,25 |
| 2.3 | Next-Generation Protection: Cloud Protection, Real-time Protection und Tamper Protection bewerten; AV-Konfiguration sicher standardisieren | 1 |
| 2.4 | Attack Surface Reduction: ASR-Regeln, Network Protection und Controlled Folder Access einsetzen; Audit- und Block-Modus kontrolliert ausrollen | 1,25 |
| 2.5 | EDR und Alerts: Endpoint Alerts analysieren; Process Tree, Timeline und Evidence auswerten | 1,25 |
| 2.6 | Automated Investigation: AIR-Ergebnisse interpretieren; Remediation Actions freigeben oder automatisieren | 1 |
| 2.7 | Device Isolation und Live Response: Containment-Maßnahmen sicher anwenden; Live Response nur kontrolliert und auditiert nutzen | 1 |
| 2.8 | Endpoint Troubleshooting: Onboarding-Status, Sensor Health und Netzwerkverbindungen prüfen; Fehlerhafte Policies und fehlende Telemetrie beheben | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Architektur und Onboarding (Einheiten 2.1 und 2.2):** Führe `bash endpunkt.sh` aus. Lies Schritt 1 und 2. Beschreibe die Datenkette und wähle die Onboarding-Methode je Gerätegruppe.
2. **Schutz und ASR (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Nenne die Abweichungen von `PC-02` und begründe, welche ASR-Regel erst Ausnahmen braucht. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **EDR und Untersuchung (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Lies den Prozessbaum und bestimme die Auffälligkeit; ordne drei Dateiurteile dem Vorgehen zu.
4. **Isolation und Fehlersuche (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Beschreibe die Wirkung der Isolation und die Ursache je Prüffall.

#### Kontrollfragen

1. Wie groß ist der Pilot für die Büro-PCs?
2. Welche Einstellungen von `PC-02` weichen ab?
3. Was ist am Prozessbaum auffällig?
4. Welche Ursache liefert die erste Fehlersuche?

### Modul 3: Defender Vulnerability Management und Exposure

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Bestand und Schwachstellen verknüpfen.
  * Nach Abschluss dieses Moduls kann der Lernende Befunde nach Risiko ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Aufgaben mit Frist und Owner verfolgen.
  * Nach Abschluss dieses Moduls kann der Lernende Angriffspfade zu kritischen Assets erkennen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | TVM-Grundlagen: Asset Inventory, Weaknesses und Recommendations einordnen; Risiko nach Exposition und Kritikalität priorisieren | 1 |
| 3.2 | Inventar und Software: Softwarebestand, Versionen und betroffene Geräte analysieren; Schatten-IT auf Endpoints erkennen | 1 |
| 3.3 | Secure Score for Devices: Konfigurationslücken messbar machen; Verbesserungen in Massnahmenplan überführen | 1 |
| 3.4 | Vulnerability Priorisierung: CVSS, Exploitability und Business Impact kombinieren; Schnell wirksame Remediations identifizieren | 1,25 |
| 3.5 | Remediation Workflow: Aufgaben an IT-Teams delegieren; SLA, Owner und Nachverfolgung definieren | 1 |
| 3.6 | Security Baselines: Baseline-Abweichungen erkennen; Hardening-Maßnahmen mit Intune verbinden | 1 |
| 3.7 | Exposure Management Bezug: Angriffspfade und kritische Assets berücksichtigen; Priorisierung über reine CVE-Listen hinaus erweitern | 1 |
| 3.8 | Reporting: Trend, Risikoabbau und offene Maßnahmen berichten; Management- und Betriebsreports erstellen | 1,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Bestand und Inventar (Einheiten 3.1 und 3.2):** Führe `bash schwachstellen.sh` aus. Lies Schritt 1 und 2. Nenne den Befund und die nicht freigegebene Software.
2. **Score und Priorisierung (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Rechne den Score nach und begründe die Reihenfolge der drei Befunde. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Workflow und Baselines (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Nenne die überfällige Aufgabe und das Gerät mit den meisten Abweichungen.
4. **Exposure und Reporting (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Beschreibe den Angriffspfad und rechne die Trends nach.

#### Kontrollfragen

1. Wie hoch ist der Score im Beispiel?
2. Welcher Befund steht oben?
3. Welche Aufgabe ist überfällig?
4. Welche Komponenten sichern alle Pfade ab?

### Modul 4: Defender for Office 365 und Collaboration Security

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Spoofing und BEC an Kopfzeilen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Impersonation-Regeln beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Links nach Domäne bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Kampagnen über Empfänger bündeln.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | E-Mail-Bedrohungsmodell: Phishing, Malware, BEC und Spoofing unterscheiden; Angriffsketten über E-Mail nachvollziehen | 1 |
| 4.2 | Anti-Phishing Policies: Impersonation Protection und Spoof Intelligence einsetzen; VIPs und kritische Domains schützen | 1,25 |
| 4.3 | Safe Links: URL-Rewriting und Time-of-Click-Prüfung verstehen; Policies für Benutzergruppen abstufen | 1 |
| 4.4 | Safe Attachments: Detonation und Dynamic Delivery einordnen; Quarantäne- und Benutzerwirkung bewerten | 1 |
| 4.5 | Quarantäne und Submissions: Quarantäneprozesse und Benutzerfreigaben steuern; False Positives und False Negatives melden | 1 |
| 4.6 | Threat Explorer: Kampagnen, E-Mail-Entitäten und Zustellstatus analysieren; Nachträgliche Bereinigung planen | 1,25 |
| 4.7 | Teams und SharePoint Schutz: Collaboration-Risiken in XDR einordnen; Malicious Links und Dateien übergreifend untersuchen | 1 |
| 4.8 | Mailflow Troubleshooting: Header, Zustellpfad und Policy Match prüfen; Fehlklassifikationen strukturiert beheben | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Bedrohungsmodell und Phishing-Schutz (Einheiten 4.1 und 4.2):** Führe `bash office.sh` aus. Lies Schritt 1 und 2. Nenne die Merkmale der ersten Nachricht und die Regel für Impersonation.
2. **Links und Anhänge (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Erkläre die Entscheidung bei den zwei Links und den Nutzen von Dynamic Delivery. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Quarantäne und Threat Explorer (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Rechne Präzision und Trefferquote nach und nenne die Kampagne.
4. **Teams und Mailflow (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Beschreibe die Reaktion auf die Funde und den Weg der Nachricht.

#### Kontrollfragen

1. Woran erkennt man Spoofing in der Nachricht?
2. Welcher Link wird blockiert?
3. Wie hoch ist die Präzision?
4. Wie viele Hops hat die Nachricht?

### Modul 5: Defender for Identity und Identitätsschutz

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Sensorvoraussetzungen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Fehlanmeldungen und Ticketanforderungen auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Pfade zu privilegierten Konten erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende unsichere AD-Einstellungen finden.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | MDI-Architektur: Sensoren, Directory Service Accounts und Cloud Service verstehen; Domain Controller und AD FS Szenarien einordnen | 1,25 |
| 5.2 | Sensor Deployment: Sensorvoraussetzungen und Netzwerkzugriffe prüfen; Health Status und Updates überwachen | 1,25 |
| 5.3 | Identitätsangriffe: Reconnaissance, Lateral Movement und Credential Theft erkennen; Typische AD-Angriffsmuster einordnen | 1 |
| 5.4 | Lateral Movement Paths: Angriffspfade zu privilegierten Konten analysieren; Remediation priorisieren | 1 |
| 5.5 | Honeytoken und Sensitive Accounts: Sensible Konten markieren; Honeytoken für Erkennung konfigurieren | 1 |
| 5.6 | Identity Alerts: Alert Evidence und Timeline auswerten; Korrelation mit Endpoint und Sign-in Daten nutzen | 1 |
| 5.7 | AD-Hardening Bezug: Unsichere Delegierungen und Protokolle erkennen; Maßnahmen mit AD-Betrieb abstimmen | 1 |
| 5.8 | MDI Troubleshooting: Sensor Health, Event Collection und Berechtigungen prüfen; Fehlende oder verspätete Signale analysieren | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Architektur und Sensoren (Einheiten 5.1 und 5.2):** Führe `bash identity.sh` aus. Lies Schritt 1 und 2. Nenne die Voraussetzungen und welche Domänencontroller bereit sind.
2. **Angriffe und Pfade (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Beschreibe die Auffälligkeit im Ereignisprotokoll und den Pfad zum Administrator. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Honeytoken und Alarme (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6. Erkläre den Alarm und ordne die Zeitlinie.
4. **Härtung und Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8. Nenne die Risiken in der Liste und die Ursache je Domänencontroller.

#### Kontrollfragen

1. Welcher Domänencontroller ist bereit?
2. Wie viele Fehlanmeldungen kommen von 192.0.2.50?
3. Warum löst `svc-backup-alt` einen Alarm aus?
4. Welche drei Einstellungen sind riskant?

### Modul 6: Defender for Cloud Apps und SaaS Security

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Cloud-Apps aus Proxy-Protokollen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende OAuth-Zustimmungen bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Sitzungsregeln beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Fehlalarmquoten berechnen.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | CASB-Grundlagen: Discovery, Sanctioning und Session Control einordnen; SaaS-Risiko anhand App-Katalog bewerten | 1 |
| 6.2 | Cloud Discovery: Firewall- und Proxy-Logs auswerten; Shadow IT sichtbar machen | 1 |
| 6.3 | App Governance: OAuth-Apps und Berechtigungen analysieren; Riskante App-Zustimmungen reduzieren | 1 |
| 6.4 | Session Controls: Reverse-Proxy-Steuerung für Websessions nutzen; Download, Upload und Copy-Paste kontrollieren | 1,25 |
| 6.5 | Conditional Access Integration: CA App Control für riskante Sitzungen aktivieren; Geräte- und Standortsignale einbeziehen | 1 |
| 6.6 | Policies und Alerts: Aktivitäts-, Datei- und Anomalie-Policies konfigurieren; Alert-Qualität und False Positives optimieren | 1,25 |
| 6.7 | SaaS Incident Response: Kompromittierte OAuth-Apps und Datenexfiltration untersuchen; Benutzer- und App-Zugriffe remediieren | 1 |
| 6.8 | MCAS Troubleshooting: Proxy-Flows, Zertifikate und App-Kompatibilität prüfen; Discovery-Datenqualität verbessern | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **CASB und Discovery (Einheiten 6.1 und 6.2):** Führe `bash cloudapps.sh` aus. Lies Schritt 1 und 2. Ordne die Funktionen zu und nenne die nicht freigegebenen Apps des Proxy-Protokolls.
2. **Governance und Session (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Bewerte die OAuth-Apps und beschreibe die Regel für nicht verwaltete Geräte. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Conditional Access und Alarme (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Nenne die Behandlung je Risikostufe und rechne die Fehlalarmquoten nach.
4. **Incident Response und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Ordne die Maßnahmen und nenne den Prüfpunkt.

#### Kontrollfragen

1. Welche App hat die meisten Benutzer?
2. Welche App braucht eine Prüfung der Zustimmung?
3. Wie hoch ist die Fehlalarmquote der ersten Regel?
4. Welcher Prüfpunkt ist offen?

### Modul 7: Defender for Cloud und Cloud Workload Protection

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Haltung und Laufzeitschutz unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Abdeckung und Agentenlücken erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Empfehlungen nach Nutzen und Aufwand ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Risiken in Infrastrukturvorlagen früh finden.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Defender for Cloud Überblick: CSPM und CWPP unterscheiden; Cloud Security Posture und Workload Protection verbinden | 1 |
| 7.2 | Subscription Onboarding: Azure Subscriptions und Multicloud-Connectoren planen; Management Groups und Scopes berücksichtigen | 1,25 |
| 7.3 | Secure Score und Empfehlungen: Security Recommendations priorisieren; Regulatory Compliance Dashboards nutzen | 1,25 |
| 7.4 | Defender Plans: Server, Storage, SQL, Containers und Key Vault schützen; Plan-Auswahl nach Risiko und Kosten treffen | 1,25 |
| 7.5 | Agenten und Datenquellen: Azure Monitor Agent und Extensions einordnen; Log Analytics Abhängigkeiten bewerten | 1 |
| 7.6 | Cloud Alerts: Workload-Alerts untersuchen; Korrelation mit XDR-Incidents nutzen | 1 |
| 7.7 | DevSecOps Bezug: Container- und IaC-Risiken früh erkennen; Pipeline- und Runtime-Signale verbinden | 1 |
| 7.8 | Cloud Troubleshooting: Connectoren, Agent Health und Policy Assignments prüfen; Fehlende Empfehlungen und Alerts analysieren | 2,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **CSPM, CWPP und Onboarding (Einheiten 7.1 und 7.2):** Führe `bash cloud.sh` aus. Lies Schritt 1 und 2. Ordne die Beispiele CSPM oder CWPP zu und nenne die Abdeckung.
2. **Score und Pläne (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Begründe die Reihenfolge der Empfehlungen und die Planwahl. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Agenten und Alarme (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Nenne die Lücke in der Telemetrie und die Gruppierung der Alarme.
4. **DevSecOps und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Nenne die Befunde in der Vorlage und die Ursache je Abonnement.

#### Kontrollfragen

1. Wie hoch ist die Abdeckung der Ressourcen?
2. Welche Empfehlung hat den besten Wert je Aufwand?
3. Welche VM hat keinen Agenten?
4. Welche zwei Zeilen findet die Mustersuche?

### Modul 8: Incident Management und Automated Response

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Vorfälle nach Schwere und Owner steuern.
  * Nach Abschluss dieses Moduls kann der Lernende Alarme über Entitäten gruppieren.
  * Nach Abschluss dieses Moduls kann der Lernende Maßnahmen mit Wirkung dokumentieren.
  * Nach Abschluss dieses Moduls kann der Lernende Runbooks mit Eskalation beschreiben.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Incident Queue: Severity, Status, Owner und Klassifikation nutzen; Priorisierung nach Impact und Evidence vornehmen | 1 |
| 8.2 | Alert Correlation: Zusammengeführte Alerts als Angriffskette verstehen; Entitäten und Evidence über Workloads hinweg analysieren | 1,25 |
| 8.3 | Investigation Graph: Benutzer, Geräte, Dateien, E-Mails und Apps verbinden; Timeline für Root Cause nutzen | 1 |
| 8.4 | Containment: Device Isolation, Konto-Sperrung und Mail Remediation anwenden; Maßnahmen dokumentieren und freigeben | 1,25 |
| 8.5 | Automated Investigation and Response: AIR-Aktionen bewerten; Automatisierungslevel und Genehmigungsmodell festlegen | 1 |
| 8.6 | Attack Disruption: Automatische Unterbrechung aktiver Angriffe einordnen; Voraussetzungen und Grenzen verstehen | 1 |
| 8.7 | Post-Incident Activities: Lessons Learned und Verbesserungsmassnahmen ableiten; Controls, Policies und Playbooks anpassen | 1 |
| 8.8 | Incident Runbooks: Phishing, Malware, Identity Compromise und Cloud Incident als Runbooks beschreiben; Eskalation und Kommunikation standardisieren | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Queue und Korrelation (Einheiten 8.1 und 8.2):** Führe `bash vorfaelle.sh` aus. Lies Schritt 1 und 2. Ordne die Queue und beschreibe die Vorfallsgruppen.
2. **Graph und Eindämmung (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Nenne die Wurzelursache und die Wirkung jeder Maßnahme. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Automatisierung und Disruption (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Begründe, wann automatisch und wann nach Genehmigung gehandelt wird.
4. **Nachbereitung und Runbooks (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Ordne die Verbesserungen den Bereichen zu und nenne die Eskalation je Runbook.

#### Kontrollfragen

1. Welcher Vorfall steht an erster Stelle?
2. Welche Alarme gehören zusammen?
3. Was ist die Wurzelursache im Modell?
4. Warum wird das Notfallkonto nicht gesperrt?

### Modul 9: Advanced Hunting, KQL und Threat Hunting

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Hunting-Fragen als Abfrage formulieren.
  * Nach Abschluss dieses Moduls kann der Lernende Prozess- und Netzwerkdaten verbinden.
  * Nach Abschluss dieses Moduls kann der Lernende Kampagnen über Gruppierung erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Treffer in Regeln und Tickets überführen.
* **Voraussetzungen:** Modul 8; Grundkenntnisse in Tabellen und Abfragen.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Advanced Hunting Grundlagen: Schema, Tabellen und Zeitfenster verstehen; Hunting-Fragen in KQL überführen | 1,25 |
| 9.2 | Endpoint Tabellen: DeviceProcessEvents, DeviceNetworkEvents und DeviceFileEvents nutzen; Prozessketten und Netzwerkaktivität analysieren | 1,25 |
| 9.3 | Email und Identity Tabellen: EmailEvents, IdentityLogonEvents und AlertEvidence auswerten; Phishing- und Kontoangriffe korrelieren | 1,25 |
| 9.4 | Cloud App Events: SaaS-Aktivitäten und OAuth-Risiken analysieren; Ungewöhnliche Downloads und App-Zugriffe finden | 1 |
| 9.5 | Hunting Methodik: Hypothesen, TTPs und MITRE ATT&CK nutzen; False Positives systematisch reduzieren | 1 |
| 9.6 | Custom Detection Rules: Hunting Queries in Erkennungsregeln überführen; Alert-Logik, Entity Mapping und Frequenz planen | 1,25 |
| 9.7 | Threat Intelligence: IOCs und TI-Signale in Hunting einbeziehen; Indicators kontrolliert verwalten | 1 |
| 9.8 | Hunting Operationalisierung: Hunting-Ergebnisse in Incidents, Tickets und Verbesserungen überführen; Query-Bibliothek versionieren | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Grundlagen und Endpunkt-Tabellen (Einheiten 9.1 und 9.2):** Führe `bash hunting.sh` aus. Lies Schritt 1 und 2. Beschreibe die KQL-Abfragen Zeile für Zeile und die gleichwertigen Ergebnisse in pandas. Die KQL-Abfragen wurden nicht ausgeführt.
2. **E-Mail, Identität und Cloud-Apps (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Beschreibe die Gruppierung der Kampagne und den Schwellwert der Downloads. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Methodik und Custom Detection (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Beschreibe die Hypothese und die Felder der Regel im JSON-Dokument.
4. **Indikatoren und Operationalisierung (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Nenne den Treffer und die Schritte vom Treffer zur Erkennungsregel.

#### Kontrollfragen

1. Welcher Prozess startet unter `winword.exe`?
2. Welches Ziel hat `rclone.exe`?
3. Welches Konto ist beim Download auffällig?
4. Welcher Indikator trifft?

### Modul 10: Governance, RBAC, Compliance und Betriebsmodell

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Zuständigkeiten mit RACI festlegen.
  * Nach Abschluss dieses Moduls kann der Lernende Rechte gegen Least Privilege prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Ausnahmen befristen und zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen gegen Ziele auswerten.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | SecOps-Betriebsmodell: SOC, IT, IAM und Cloud-Teams klar abgrenzen; RACI für Detection, Response und Remediation definieren | 1 |
| 10.2 | RBAC und Berechtigungen: Defender-Rollen und Unified RBAC planen; Least Privilege für Analysten und Administratoren umsetzen | 1 |
| 10.3 | Policy Standards: Baseline für Endpoint, E-Mail, Identity, Apps und Cloud definieren; Abweichungen und Ausnahmen dokumentieren | 1 |
| 10.4 | Exception Management: Ausnahmen mit Risiko, Owner und Ablaufdatum fuehren; Regelmäßige Rezertifizierung etablieren | 1 |
| 10.5 | Compliance Nachweise: Incidents, Alerts, Recommendations und Reviews als Nachweise nutzen; Auditfragen strukturiert beantworten | 1 |
| 10.6 | Change Management: Policy-Aenderungen testen, freigeben und versionieren; Rollback und Kommunikationsplan vorbereiten | 1 |
| 10.7 | Management Reporting: Risikoreduktion, MTTR, Alert-Qualität und Secure Score berichten; Kennzahlen in Roadmap überführen | 1 |
| 10.8 | Betriebshandbuch: Runbooks, Eskalationen und Verantwortlichkeiten dokumentieren; Regelmäßige Service Reviews einplanen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Betriebsmodell und Rechte (Einheiten 10.1 und 10.2):** Führe `bash betriebsmodell.sh` aus. Lies Schritt 1 und 2. Lies die RACI-Tabelle und nenne die Rolle mit zu vielen Rechten.
2. **Standards und Ausnahmen (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Nenne die Bereiche mit Abweichungen und die ungültige Ausnahme. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Nachweise und Change (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Ordne die Belege den Fragen zu und beschreibe die Änderungsschritte.
4. **Reporting und Handbuch (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Bewerte die Kennzahlen gegen die Ziele und nenne die fehlenden Abschnitte.

#### Kontrollfragen

1. Wer ist für die Erkennung verantwortlich?
2. Welche Rolle hat zu viele Rechte?
3. Welche Ausnahme muss neu bewertet werden?
4. Welche Abschnitte fehlen im Handbuch?

### Modul 11: Automation, APIs, Sentinel und SOAR

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende API-Abfragen mit Token und Statuscodes lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Zuständigkeiten von SIEM und XDR trennen.
  * Nach Abschluss dieses Moduls kann der Lernende Playbooks mit Genehmigung ablaufen lassen.
  * Nach Abschluss dieses Moduls kann der Lernende Konfigurationsdrift erkennen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Defender APIs: Incidents, Alerts, Machines und Indicators per API einordnen; Berechtigungen und App-Registrierungen sicher planen | 1,25 |
| 11.2 | PowerShell und CLI: Reports und Statusabfragen automatisieren; Wiederkehrende Betriebsaufgaben skripten | 1 |
| 11.3 | Sentinel Integration: Defender XDR Incidents und Signale in Sentinel nutzen; SIEM- und XDR-Zuständigkeiten trennen | 1,25 |
| 11.4 | SOAR Playbooks: Logic Apps für Benachrichtigung, Ticketing und Remediation einsetzen; Genehmigungen für kritische Aktionen einbauen | 1,25 |
| 11.5 | Custom Detections: Automatisierte Erkennungen aus Hunting Queries erstellen; Entity Mapping und Alert Tuning betreiben | 1 |
| 11.6 | Ticketing Integration: Incidents mit ITSM-Systemen verbinden; Status, Owner und SLA synchronisieren | 1 |
| 11.7 | Automation Security: Secrets, Zertifikate und Managed Identities härten; Least Privilege und Audit für Automationen sicherstellen | 1 |
| 11.8 | Drift und Backup: Defender-Konfigurationen exportieren und versionieren; Soll-Ist-Abgleich und Rollback planen | 2,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **APIs und Skripte (Einheiten 11.1 und 11.2):** Führe `bash automation.sh` aus. Lies Schritt 1 und 2. Beschreibe die Antworten des lokalen Testservers (nicht Defender) bei gültigem, fehlendem Token und unbekanntem Pfad.
2. **Sentinel und SOAR (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Ordne Aufgaben SIEM oder XDR zu und beschreibe das Playbook mit Genehmigung. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Regeln und Ticketing (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Nenne die fehlenden Felder und die Abweichung zwischen XDR und Ticket.
4. **Sicherheit und Drift (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Beschreibe die bessere Lösung für Geheimnisse und die Abweichung vom Soll.

#### Kontrollfragen

1. Welchen Statuscode liefert der Aufruf ohne gültiges Token?
2. Welches Gerät ist inaktiv?
3. Was passiert im Playbook bei hoher Schwere ohne Genehmigung?
4. Welche Einstellung weicht vom Soll ab?

### Modul 12: Migration, Kosten, Resilienz und BCDR

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Überschneidungen von Werkzeugen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Migration in Wellen mit Koexistenz planen.
  * Nach Abschluss dieses Moduls kann der Lernende Kosten gegenüberstellen.
  * Nach Abschluss dieses Moduls kann der Lernende Fristen und Fallbacks für SecOps festlegen.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Ist-Analyse: Vorhandene Security Tools, Lizenzen und Datenquellen erfassen; Redundanzen und Integrationsbedarf bewerten | 1 |
| 12.2 | Migrationsstrategie: Koexistenz, Pilot und Ablösung alter Tools planen; Endpoint-, Mail-, Identity- und Cloud-Wellen definieren | 1,25 |
| 12.3 | Kostenmodell: Lizenzumfang, Defender Plans und Betriebsaufwand kalkulieren; Nutzen durch Konsolidierung und Automatisierung bewerten | 1 |
| 12.4 | Adoption und Training: SOC-Analysten, IT-Betrieb und Helpdesk schulen; Neue Runbooks und Arbeitsweisen einführen | 1 |
| 12.5 | Resilienz: Portal-, Log- und Response-Abhängigkeiten dokumentieren; Fallback-Prozesse für kritische Incidents definieren | 1 |
| 12.6 | BCDR für SecOps: Notfallkommunikation, Zugriff und Incident-Handling bei Ausfällen planen; Wiederherstellung von Konfigurationen testen | 1,25 |
| 12.7 | Kontinuierliche Optimierung: Alert Tuning, Secure Score und Hunting-Ergebnisse regelmäßig auswerten; Roadmap mit Kennzahlen steuern | 1 |
| 12.8 | 30-60-90-Tage-Roadmap: Schnelle Schutzmassnahmen priorisieren; Mittelfristig Integration und Automation ausbauen; Langfristig Unified SecOps etablieren | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Ist-Analyse und Strategie (Einheiten 12.1 und 12.2):** Führe `bash migration.sh` aus. Lies Schritt 1 und 2. Nenne die Überschneidung und die Reihenfolge der Migration.
2. **Kosten und Adoption (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Rechne die Kosten nach und den Schulungsaufwand je Rolle. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Resilienz und BCDR (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Nenne die Fallbacks und die Lücke bei den Fristen.
4. **Optimierung und Roadmap (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Rechne die Tuning-Wirkung nach und ordne die Roadmap.

#### Kontrollfragen

1. Welche Funktion ist doppelt besetzt?
2. Wie hoch ist der Unterschied der Jahreskosten?
3. Welcher Prozess verfehlt die Frist?
4. Was steht im Zeitfenster Tag 30?
