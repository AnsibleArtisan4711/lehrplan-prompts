# Lehrplan: Windows Server Hybrid Administrator

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Netzwerktechnik (IP, DNS) und im Umgang mit Windows und der Befehlszeile; Erfahrung mit Active Directory ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 115 UE (zu 45 Minuten; 86,25 Stunden) |
| **Fokus-Technologien** | Rollenbild und Hybrid-Betriebsmodell, Identitätsinfrastruktur mit AD DS und Hybrid Identity, Gruppenrichtlinien und Verwaltung, Hybrid-Serververwaltung mit Azure-Diensten, Virtualisierung und Container, Netzwerkinfrastruktur, Speicher und Dateidienste, Sicherheit, Hochverfügbarkeit, Disaster Recovery und Backup, Migration und Betrieb sowie eine eigene Lernplanung (ohne Prüfungsfragen) |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die Microsoft-Dokumentation und kein Prüfungsmaterial. **Es lief kein Windows, kein Active Directory, kein Azure und kein PowerShell.** Die Übungsskripte sind **Python-Modelle mit erfundenen Daten** (Rechnungen, Entscheidungsregeln, Prüflisten) und zeigen Prinzipien; sie sind **nicht auf Windows ausgeführt**. Windows-, PowerShell- und Azure-Aussagen sind Fachwissen und **nicht bestätigt**. Das Ausprobieren in einem echten Windows-Server-Labor (zum Beispiel Hyper-V-VMs) ist in den Aufgaben als optionaler Teil beschrieben. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Windows Server Hybrid Administrator Grundlagen | 1 | 8 |
| 2 | Identity Infrastructure mit AD DS und Hybrid Identity | 1 | 10 |
| 3 | Group Policy, Security Principals und Administration | 1 | 9 |
| 4 | Hybrid Server Management mit Azure Services | 1 | 10 |
| 5 | Virtualisierung, Azure VMs und Containers | 1 | 10 |
| 6 | On-Premises und Hybrid Networking Infrastructure | 1 | 10 |
| 7 | Storage and File Services Hybrid | 1 | 10 |
| 8 | Secure Windows Server Infrastructures | 1 | 10 |
| 9 | High Availability für Windows Server | 1 | 10 |
| 10 | Disaster Recovery und Backup | 1 | 10 |
| 11 | Migration, Upgrade, Monitoring und Troubleshooting | 1 | 10 |
| 12 | Windows Server Hybrid Administrator Exam Readiness | 3 | 8 |
| **Gesamt** | 12 Module | 11 × Priorität 1, 0 × Priorität 2, 1 × Priorität 3 | **115** |

**Priorität 1** (Pflicht) sind die Module 1 bis 11 (107 UE). **Priorität 3** (nur bei Bedarf) ist Modul 12 mit 8 UE; es enthält ausdrücklich keine Prüfungsfragen, sondern Lernplanung. Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Windows Server Hybrid Administrator“ (Kopie; Original unverändert) mit 12 Modulen, 96 Einheiten, 115 UE. Es wurde **keine externe Quelle** (Microsoft Learn, Prüfungsbeschreibungen, Handbücher) gelesen. Aussagen zu Funktionen, Namen, Versionen und Befehlen sind Fachwissen und **nicht bestätigt**; Preise, Größen und Zahlen sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitentitel sind im Excel schematisch formuliert; die Aufgaben konkretisieren sie. Das Modul „Exam Readiness“ ist als Lernplanung ohne Prüfungsfragen umgesetzt.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3. Für den optionalen Teil der Aufgaben ist ein Windows-Server-Labor sinnvoll (zum Beispiel Hyper-V-VMs mit einem Domänencontroller, einem Mitgliedsserver und optional einem Azure-Testzugang); es wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/ws04` und räumen am Ende auf.

**Nicht ausgeführt:** Alles, was Windows, Active Directory, PowerShell, Hyper-V, Azure, Azure Arc, Defender und Sicherungssoftware betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Windows Server Hybrid Administrator Grundlagen

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende das Rollenbild eines Hybrid-Administrators und die Aufgabenbereiche beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Lasten nach einfachen Regeln lokal oder in der Cloud einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende das Objektprinzip der PowerShell-Pipeline erklären.
  * Nach Abschluss dieses Moduls kann der Lernende ein Minimalprinzip bei Rechten anwenden und eine einfache Prüfreihenfolge nutzen.
* **Voraussetzungen:** Grundkenntnisse in Windows und Netzwerk.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Zertifizierungsziel: Windows Server Hybrid Administrator Associate als Nachweis für Administration von Windows Server in On-Premises-, Hybrid- und Azure-IaaS-Umgebungen einordnen; Aktuellen Pfad mit AZ-800/AZ-801 sowie Umstellung auf AZ-802 in die Lernplanung aufnehmen | 1 |
| 1.2 | Rollenbild: Verantwortung für Identity, Security, Management, Compute, Networking, Storage, Monitoring, High Availability und Disaster Recovery verstehen; Zusammenarbeit mit Azure Admins, Architects, Security Engineers, Microsoft 365 Admins und Network Engineers einordnen | 1 |
| 1.3 | Hybrid Operating Model: On-Premises Windows Server, Azure IaaS, Azure Arc und Microsoft Entra als gemeinsames Betriebsmodell betrachten; Workloads nach Standort, Compliance, Latenz, Verfügbarkeit und Betriebsaufwand bewerten | 1 |
| 1.4 | Administrative Tools: Windows Admin Center, Server Manager, PowerShell, Azure Portal und Microsoft Learn Tools zielgerichtet nutzen; GUI- und Skriptverwaltung nach Wiederholbarkeit, Auditierbarkeit und Troubleshooting-Bedarf auswählen | 1 |
| 1.5 | PowerShell Fundamentals: PowerShell für AD DS, DNS, DHCP, Hyper-V, SMB, Clustering und Azure-nahe Verwaltung einsetzen; Objekte, Pipelines, Remoting und Module als Grundlagen effizienter Administration verstehen | 1 |
| 1.6 | Azure Integration: Azure Arc, Azure Policy, Azure Monitor, Azure Update Manager, Defender for Cloud und Azure Backup als Erweiterungen für Windows Server einordnen; Hybrid-Verwaltung als Schritt von lokaler Administration zu cloudgestütztem Betrieb verstehen | 1 |
| 1.7 | Security and Compliance Mindset: Least Privilege, Defense in Depth, Patch Management, Backup, Monitoring und Auditierung als Querschnittsthemen anwenden; Sichere Standardkonfigurationen und nachvollziehbare Betriebsprozesse priorisieren | 1 |
| 1.8 | Grundlagen-Troubleshooting: Probleme nach Identity, Management, Compute, Networking, Storage, Security, HA und DR strukturieren; Event Viewer, PowerShell, Windows Admin Center, Azure Activity Log und Azure Monitor als Diagnosequellen kombinieren | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Ziel und Rollenbild (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Lies Schritt 1 und beschreibe die Aufgabenlandkarte. Trage in einer Liste ein, welche Aufgaben du heute schon beherrschst und welche nicht.
2. **Betriebsmodell und Werkzeuge (Einheiten 1.3 und 1.4):** Lies Schritt 2 und 3. Ändere eine Regel im Modell (zum Beispiel „Latenz kritisch“) und beschreibe, wie sich die Zuordnung ändert. Nenne ein Werkzeug je Aufgabe aus Schritt 3 und begründe die Wahl.
3. **PowerShell und Azure-Anbindung (Einheiten 1.5 und 1.6):** Lies Schritt 4 und 5. Erkläre, was „Objekte statt Text“ in der Pipeline bedeutet. Nenne die Voraussetzungen für die Registrierung eines lokalen Servers bei Azure aus Schritt 5. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
4. **Sicherheitsdenken und Fehlersuche (Einheiten 1.7 und 1.8):** Lies Schritt 6 und 7. Beschreibe, warum die Zuweisung „dauerhaft Domänen-Admin“ ein Befund ist, und erstelle eine Prüfreihenfolge für „Anmeldung scheitert“.

#### Kontrollfragen

1. Was ist das Besondere an der PowerShell-Pipeline?
2. Wann gehört eine Last eher lokal?
3. Welche Voraussetzungen hat die Registrierung bei Azure im Modell?
4. Warum ist dauerhaftes Domänen-Admin ein Befund?

### Modul 2: Identity Infrastructure mit AD DS und Hybrid Identity

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Aufbau von Wald, Domäne und Standort beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Voraussetzungen für einen Domänencontroller prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende FSMO-Rollen nennen und Ausfallfolgen ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende Synchronisationsfilter und Replikationswege nachvollziehen.
* **Voraussetzungen:** Modul 1; Grundkenntnisse DNS.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | AD DS Architecture: Forests, Domains, OUs, Domain Controllers, Global Catalog und Schema auf Administrationsniveau verstehen; AD DS als Kernidentitätsplattform für klassische Windows Server Umgebungen einordnen | 1,25 |
| 2.2 | Domain Controller Deployment: Domain Controller On-Premises und in Azure IaaS bereitstellen und verwalten; DNS, SYSVOL, Time Sync, Backup und Standortzuordnung als kritische Abhängigkeiten beachten | 1,25 |
| 2.3 | FSMO und Global Catalog: FSMO-Rollen identifizieren, übertragen und bei Ausfall bewerten; Global Catalog Platzierung für Anmeldung und Suche in Multi-Site-Umgebungen planen | 1,25 |
| 2.4 | RODC: Read-only Domain Controllers für Standorte mit eingeschränkter physischer Sicherheit einordnen; Password Replication Policy und administrative Grenzen verstehen | 1,25 |
| 2.5 | Sites and Replication: AD DS Sites, Subnets, Site Links, Costs und Schedules für Replikation konfigurieren; Replikationsprobleme mit repadmin, dcdiag und Event Logs analysieren | 1,25 |
| 2.6 | Trusts and Multi-Forest: Forest Trusts, External Trusts und Selective Authentication für Multi-Forest-Szenarien verstehen; Sicherheits- und Namensauflösungsanforderungen bei Trusts beachten | 1,25 |
| 2.7 | Hybrid Identity: Microsoft Entra Connect Sync, Cloud Sync, Password Hash Sync, Pass-through Authentication und Seamless SSO unterscheiden; Hybrid Identity nach Verfügbarkeit, Sicherheit, Komplexität und Betriebsmodell auswählen | 1,25 |
| 2.8 | Identity Troubleshooting: Anmeldefehler, Replikationsfehler, Sync-Fehler, doppelte Attribute und DNS-Probleme strukturiert analysieren; dcdiag, repadmin, nltest, Entra Connect Health, Synchronization Service Manager und Sign-in Logs kombinieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **AD-DS-Architektur und Domänencontroller (Einheiten 2.1 und 2.2):** Führe `bash identitaet.sh` aus. Lies Schritt 1 und 2 und beschreibe Wald, Domäne und Standort. Nenne die fehlende Voraussetzung in Schritt 2 und ihre Folge. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
2. **FSMO, Globaler Katalog und RODC (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Nenne die fünf Rollen und ihre Gültigkeit und beschreibe, was bei Ausfall von `dc2` betroffen ist. Erkläre, warum ein RODC bestimmte Konten nicht zwischenspeichern soll.
3. **Standorte und Vertrauensstellungen (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Rechne den kürzesten Weg selbst nach und erkläre den Unterschied zwischen ein- und zweiseitigem Vertrauen.
4. **Hybrid Identity und Fehlersuche (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Beschreibe, welche Objekte synchronisiert werden und warum Dienstkonten oft lokal bleiben. Erstelle eine Prüfliste für „Replikation hängt“.

#### Kontrollfragen

1. Wie viele FSMO-Rollen gibt es und welche gelten für den Wald?
2. Wozu ein RODC?
3. Was entscheidet den Replikationsweg im Modell?
4. Wie steuert man, was in die Cloud synchronisiert wird?

### Modul 3: Group Policy, Security Principals und Administration

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende verschachtelte Gruppen und effektive Mitglieder nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende die Verarbeitungsreihenfolge von Gruppenrichtlinien anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende Delegierung und Dienstkonten bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Massenänderungen vorsichtig planen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Users and Groups: AD DS Benutzer, Gruppen und Computerobjekte erstellen, verwalten und delegieren; Gruppentypen und Gruppenbereiche für Berechtigungs- und Zugriffskonzepte korrekt einsetzen | 1 |
| 3.2 | Service Accounts: Standard Service Accounts, Managed Service Accounts und Group Managed Service Accounts unterscheiden; Dienstidentitäten nach Sicherheit, Passwortrotation und Betriebsaufwand auswählen | 1 |
| 3.3 | OUs and Delegation: Organizational Units für Struktur, Delegation und Gruppenrichtlinienplanung nutzen; Administrative Aufgaben mit Least Privilege an Helpdesk oder Fachadministratoren delegieren | 1 |
| 3.4 | Group Policy Processing: LSDOU, Inheritance, Enforced, Block Inheritance, Security Filtering und WMI Filtering verstehen; GPO-Verarbeitung mit gpresult, gpupdate und Event Logs prüfen | 1,25 |
| 3.5 | Group Policy Preferences: Group Policy Preferences für Laufwerke, Registry, Dateien, Drucker und lokale Einstellungen einordnen; Preferences von Policies hinsichtlich Durchsetzung und Benutzeranpassung unterscheiden | 1 |
| 3.6 | Security Baselines via GPO: Password Policies, Audit Policies, User Rights Assignment und Security Options mit GPOs umsetzen; Baseline-Auswirkungen testen und dokumentieren | 1,25 |
| 3.7 | PowerShell for AD: AD-PowerShell-Cmdlets für Benutzer, Gruppen, Computer, OUs und GPO-nahe Aufgaben nutzen; Bulk-Administration mit CSV, Filter und Pipeline sicher ausführen | 1 |
| 3.8 | GPO/Principal Troubleshooting: Fehler durch Gruppenmitgliedschaft, Vererbung, Replikation, DNS, Loopback oder Security Filtering analysieren; gpresult, Group Policy Modeling, Event Viewer und PowerShell zur Ursachenanalyse verwenden | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Benutzer, Gruppen und Dienstkonten (Einheiten 3.1 und 3.2):** Führe `bash gruppenrichtlinien.sh` aus. Lies Schritt 1 und 2 und erkläre das Gruppenmuster aus Schritt 1 sowie die Befunde bei den Dienstkonten.
2. **Organisationseinheiten und Verarbeitungsreihenfolge (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Beschreibe, welche Einstellung gewinnt und warum die erzwungene Richtlinie die OE-Einstellung überstimmt. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Preferences und Baselines (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Erkläre den Unterschied zwischen Policy und Preference und nenne die Abweichung der Baseline.
4. **Verwaltung mit Skript und Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Erkläre, warum ein Trockenlauf vor einer Massenänderung sinnvoll ist, und schreibe die Prüfreihenfolge bei „Einstellung wirkt nicht“ in eigenen Worten auf.

#### Kontrollfragen

1. Was ist das Muster A-G-DL-P?
2. Welche Einstellung gewinnt bei Standort, Domäne und OE?
3. Was unterscheidet Preference und Policy?
4. Wozu ein Trockenlauf?

### Modul 4: Hybrid Server Management mit Azure Services

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende einen Verwaltungsweg für lokale und Cloud-Server beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Konformität und Update-Wellen planen.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisdaten gruppiert auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Empfehlungen nach Schweregrad ordnen.
* **Voraussetzungen:** Modul 1 und 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Windows Admin Center: Windows Admin Center Gateway bereitstellen und Zielserver für Verwaltung vorbereiten; Server, VMs, Storage, Updates und Azure-Hybridfunktionen zentral bedienen | 1,25 |
| 4.2 | PowerShell Remoting: WinRM, PowerShell Remoting, CredSSP, Kerberos Delegation und JEA einordnen; Second-hop- und Firewall-Probleme in Remote-Management-Szenarien erkennen | 1,25 |
| 4.3 | Azure Arc-enabled Servers: On-Premises und Multicloud Windows Server mit Azure Arc verbinden; Arc als Inventar-, Policy-, Monitoring-, Update- und Security-Brücke nutzen | 1,25 |
| 4.4 | Azure Policy Guest Configuration: Azure Policy und Guest Configuration für hybride Server-Compliance einordnen; Abweichungen erkennen, bewerten und über Remediation-Prozesse behandeln | 1,25 |
| 4.5 | Azure Update Manager: Updates für Windows Server zentral planen, ausrollen und überwachen; Maintenance Configurations, Update Compliance und Wartungsfenster sicher einsetzen | 1,25 |
| 4.6 | Azure Monitor and Log Analytics: Log Analytics Workspaces, Agents/Data Collection Rules, Metrics und Alerts für Serverbetrieb einordnen; Monitoring-Daten für Troubleshooting, Compliance und Kapazitätsplanung nutzen | 1,25 |
| 4.7 | Defender for Cloud: Defender for Cloud für Security Posture, Recommendations und Server Protection verwenden; Empfehlungen priorisieren und Remediation operationalisieren | 1,25 |
| 4.8 | Hybrid Management Troubleshooting: Arc-Agent-Fehler, Policy-Noncompliance, Update-Failures oder Monitoring-Lücken analysieren; Windows Admin Center, Agent Logs, Azure Activity Log, Event Viewer und Azure Monitor kombinieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Windows Admin Center und Remoting (Einheiten 4.1 und 4.2):** Führe `bash hybridverwaltung.sh` aus. Lies Schritt 1 und 2 und beschreibe, was ein Remoting-Auftrag an mehrere Server braucht und wie ein Fehler eines Servers im Ergebnis erscheint.
2. **Azure Arc und Richtlinien (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Nenne die Server, die seit mehr als sieben Tagen keinen Kontakt hatten, und erkläre die Konformität „2 von 3“. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Update-Verwaltung und Protokolle (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Begründe die Reihenfolge der Update-Wellen und beschreibe, was ein Zählen und Gruppieren von Ereignissen zeigt.
4. **Defender for Cloud und Fehlersuche (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Ordne die Empfehlungen nach Dringlichkeit und beschreibe die Prüfschritte bei „Server erscheint nicht in der Cloud-Ansicht“.

#### Kontrollfragen

1. Wozu dient Azure Arc?
2. Was prüft eine Richtlinie mit Gastkonfiguration?
3. Warum Update-Wellen?
4. Was zeigt eine Gruppierung von Ereignissen?

### Modul 5: Virtualisierung, Azure VMs und Containers

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Hostkapazität und Überbuchung rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Switch-Typen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Abhängigkeiten bei der Migration ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Schichtenprinzip von Container-Abbildern erklären.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Hyper-V Grundlagen: Hyper-V Rolle, Hosts, virtuelle Switches, VHDX, Generation 1/2 und Integration Services verstehen; Virtualisierung als Basis für lokale und hybride Windows Server Workloads einordnen | 1,25 |
| 5.2 | VM Configuration: CPU, Dynamic Memory, Disks, NICs, Secure Boot, Checkpoints und Guest Services konfigurieren; Workload-Anforderungen auf passende VM-Konfigurationen abbilden | 1,25 |
| 5.3 | Virtual Switches: External, Internal und Private Switches unterscheiden; Netzwerkpfade für Host, VMs, Management und externe Kommunikation planen | 1,25 |
| 5.4 | Checkpoints and Recovery: Production Checkpoints von Standard Checkpoints unterscheiden; Checkpoints nicht als Ersatz für Backups missverstehen | 1,25 |
| 5.5 | Azure VMs running Windows Server: Windows Server als Azure IaaS VM bereitstellen und verwalten; Disks, Extensions, Availability, Backup, Monitoring und Security in Azure einordnen | 1,25 |
| 5.6 | VM Migration: Live Migration, Storage Migration, Export/Import und Azure-Migration auf hoher Ebene verstehen; Downtime, Netzwerk, Storage und Kompatibilität als Migrationsrisiken bewerten | 1,25 |
| 5.7 | Windows Containers: Windows Server Containers und Hyper-V-isolated Containers unterscheiden; Images, Registries, Volumes und Container Networking auf Administrationsniveau einordnen | 1,25 |
| 5.8 | Compute Troubleshooting: VM-Startfehler, Switch-Probleme, Checkpoint-Konflikte, Extension Errors oder Container-Startfehler analysieren; Hyper-V Manager, PowerShell, Event Logs, Azure VM Diagnostics und Container Logs verwenden | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Hyper-V-Grundlagen und VM-Konfiguration (Einheiten 5.1 und 5.2):** Führe `bash virtualisierung.sh` aus. Lies Schritt 1 und 2 und rechne das Verhältnis der virtuellen zu den echten Kernen nach. Nenne die Hinweise zur Datenbank-VM und zur Generation-1-VM.
2. **Virtuelle Switches und Prüfpunkte (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Wähle den Switch-Typ für ein privates Übungsnetz und begründe, warum lange Prüfpunktketten Leistung kosten. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Azure-VMs und Migration (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6. Prüfe, welche Größe zum Bedarf passt, und erkläre die Migrationsreihenfolge.
4. **Container und Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8. Erkläre, warum zwei Abbilder die Basisschichten teilen, und beschreibe die Prüfschritte bei „VM startet nicht“.

#### Kontrollfragen

1. Wann ist Überbuchung unkritisch?
2. Welcher Switch-Typ trennt VMs vom Host?
3. Warum ist die Reihenfolge bei der Migration wichtig?
4. Was teilen Container-Abbilder?

### Modul 6: On-Premises und Hybrid Networking Infrastructure

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den nächsten Hop nach der längsten Übereinstimmung bestimmen.
  * Nach Abschluss dieses Moduls kann der Lernende DHCP-Kapazität rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Adressräume auf Überschneidung prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Hybrid-Anbindungsarten vergleichen.
* **Voraussetzungen:** Modul 1; Subnetzrechnung.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | IP Addressing and Routing: IPv4/IPv6, Subnetze, Gateways, Routen und Interface-Konfiguration für Windows Server verwalten; Statische und dynamische Konfiguration nach Serverrolle und Standortanforderung auswählen | 1,25 |
| 6.2 | DHCP: DHCP Scopes, Reservations, Options und Failover konfigurieren; Lease-, Relay- und Failover-Probleme erkennen und beheben | 1,25 |
| 6.3 | DNS: AD-integrierte Zonen, Forwarders, Conditional Forwarders, Reverse Zones und SRV Records verwalten; DNS als kritische Grundlage für AD DS, Hybrid Identity und Applikationen behandeln | 1,25 |
| 6.4 | IPAM: IP Address Management für DHCP, DNS und IP-Adressräume einordnen; IPAM für Uebersicht, Delegation und Adresskonfliktvermeidung nutzen | 1,25 |
| 6.5 | Windows Firewall: Windows Defender Firewall Profile und Regeln für Serverrollen und Remote Management konfigurieren; Firewall-Fehler von Netzwerk- oder Dienstproblemen trennen | 1,25 |
| 6.6 | Hybrid Connectivity: Site-to-site VPN, ExpressRoute und Azure VNet Integration für Windows Server Workloads verstehen; Routing und Namensauflösung über Hybridgrenzen planen | 1,25 |
| 6.7 | Remote Access and RRAS: Routing and Remote Access Services für VPN- und Routing-Szenarien auf hoher Ebene einordnen; RRAS gegen moderne Azure-Konnektivitätsoptionen abwägen | 1,25 |
| 6.8 | Networking Troubleshooting: DNS-, DHCP-, IP-, Routing-, Firewall- und Hybrid-Konnektivitätsprobleme analysieren; ipconfig, nslookup, Resolve-DnsName, Test-NetConnection, route, netsh und Event Logs nutzen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Adressierung, Routing und DHCP (Einheiten 6.1 und 6.2):** Führe `bash netzwerk.sh` aus. Lies Schritt 1 und 2. Bestimme den nächsten Hop für drei Adressen und rechne die Auslastung des DHCP-Bereichs nach.
2. **DNS und IPAM (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Erkläre, was die Weiterleitung im DNS-Modell macht, und benenne die Überschneidung im Adressplan.
3. **Windows-Firewall und Hybrid-Anbindung (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Nenne die auffällige Regel und vergleiche die beiden Anbindungsarten (Fachwissen). Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
4. **Remotezugriff und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Beschreibe den Zugriff nach Benutzer und die Prüfreihenfolge „Client erreicht Server nicht“.

#### Kontrollfragen

1. Welche Route gewinnt?
2. Was bedeutet Auslastung 75 % im DHCP-Bereich?
3. Warum sind überlappende Adressräume bei Hybrid ein Problem?
4. Welches Profil der Windows-Firewall ist problematisch bei offenen Ports?

### Modul 7: Storage and File Services Hybrid

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende wirksame Rechte aus Freigabe und NTFS bestimmen.
  * Nach Abschluss dieses Moduls kann der Lernende Namespaces und Replikationskonflikte erklären.
  * Nach Abschluss dieses Moduls kann der Lernende nutzbare Kapazität rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Cloud-Ebenen als Prinzip beschreiben.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | File System Fundamentals: NTFS und ReFS nach Workload, Kompatibilität, Resilienz und Performance unterscheiden; Berechtigungen, Vererbung und Auditierung sauber planen | 1,25 |
| 7.2 | SMB File Shares: SMB Shares erstellen, absichern und Berechtigungen mit NTFS kombinieren; Access Based Enumeration und Share-Design für Benutzerfreundlichkeit und Sicherheit nutzen | 1,25 |
| 7.3 | DFS Namespace: DFS Namespaces für einheitliche Freigabepfade über mehrere Server oder Standorte implementieren; Namespace-Design nach Organisation und Standort planen | 1,25 |
| 7.4 | DFS Replication: DFS Replication für Dateireplikation zwischen Servern verstehen; Staging, Konflikte und Replikationsverzögerungen bewerten | 1,25 |
| 7.5 | Storage Spaces: Storage Pools, Virtual Disks und Resiliency Layouts wie Mirror und Parity einordnen; Kapazität, Performance und Ausfallsicherheit für lokale Storage-Workloads planen | 1,25 |
| 7.6 | Storage Migration Service: Storage Migration Service für Migration von File Servern nutzen; Inventory, Transfer und Cutover als Migrationsphasen verstehen | 1,25 |
| 7.7 | Azure File Sync: Azure File Sync, Storage Sync Service, Sync Groups, Server Endpoints und Cloud Tiering konfigurieren; Hybrid File Services und lokale Cache-Kapazität optimieren | 1,25 |
| 7.8 | Storage Troubleshooting: AccessDenied, SMB-Probleme, DFSR-Fehler, volle Volumes, Cloud-Tiering-Fehler oder Sync-Konflikte analysieren; icacls, Get-SmbShare, DFSRDiag, Event Logs, Azure File Sync Health und Windows Admin Center nutzen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Dateisystem und SMB-Freigaben (Einheiten 7.1 und 7.2):** Führe `bash speicher.sh` aus. Lies Schritt 1 und 2. Bestimme die wirksamen Rechte und erkläre, warum das strengere Recht gilt.
2. **DFS-Namespace und Replikation (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Beschreibe den Vorteil eines Namespace und wie das Modell Konflikte löst. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Speicherplätze und Migration (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Vergleiche die nutzbare Kapazität der Spiegelungsarten und beschreibe die Phasen der Migration.
4. **Azure File Sync und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Nenne die ausgelagerten Dateien und die Prüfreihenfolge bei „Zugriff verweigert“.

#### Kontrollfragen

1. Welches Recht gilt, wenn Freigabe und NTFS unterschiedlich sind?
2. Wozu ein DFS-Namespace?
3. Wie viel nutzbar bleibt bei dreifacher Spiegelung?
4. Was passiert bei Cloud-Ebenen mit selten genutzten Dateien?

### Modul 8: Secure Windows Server Infrastructures

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Härtung gegen eine Soll-Liste prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende auffällige Konten erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Zertifikatsablauf überwachen.
  * Nach Abschluss dieses Moduls kann der Lernende eingeschränkte Verwaltung beschreiben.
* **Voraussetzungen:** Modul 2 und 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | OS Hardening: Windows Server Security Baselines, Patch Management, Firewall und minimale Rolleninstallation anwenden; Angriffsoberfläche durch sichere Standardkonfigurationen reduzieren | 1,25 |
| 8.2 | Microsoft Defender for Servers: Defender for Servers und Defender for Cloud Empfehlungen für Windows Server nutzen; Vulnerability Findings, Endpoint Protection und Security Recommendations priorisieren | 1,25 |
| 8.3 | AD DS Security: Domain Controller, privilegierte Gruppen, Admin Workstations und Tiering-Modell auf hoher Ebene absichern; Laterale Bewegung und Credential Theft Risiken reduzieren | 1,25 |
| 8.4 | Defender for Identity: Microsoft Defender for Identity für AD DS Threat Detection einordnen; Alerts zu Reconnaissance, Lateral Movement und verdächtigen Identitätsaktivitäten verstehen | 1,25 |
| 8.5 | PKI and TLS: Zertifikate, Certificate Stores, Bindings, Trust Chains und AD CS Grundlagen verstehen; TLS für Dienste und Remote-Zugriffe sicher betreiben | 1,25 |
| 8.6 | SMB and IPsec Security: SMB Signing, SMB Encryption und IPsec-Regeln für sichere Kommunikation einordnen; Legacy-Protokolle und unsichere Kommunikationspfade reduzieren | 1,25 |
| 8.7 | JEA, LAPS and Privilege Control: Just Enough Administration und Windows LAPS für kontrollierte Administration einsetzen; Lokale Administratorrechte und Passwortrotation sicher gestalten | 1,25 |
| 8.8 | Security Troubleshooting: Defender Findings, TLS-Fehler, Berechtigungsprobleme, LAPS-Zugriff, IPsec-Blocks oder AD-Sicherheitsalarme analysieren; Security Logs, Defender Alerts, certutil, PowerShell und Event Viewer kombinieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Härtung und Server-Schutz (Einheiten 8.1 und 8.2):** Führe `bash sicherheit.sh` aus. Lies Schritt 1 und 2. Nenne die Abweichung der Härtung und die Befunde der Schutzliste.
2. **AD-Sicherheit und Identitätsschutz (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Begründe die Befunde je Konto und beschreibe das Muster „viele Fehlversuche, dann Erfolg“.
3. **PKI, TLS, SMB und IPsec (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Ordne die Zertifikate nach Restlaufzeit und bewerte die SMB-Einstellungen. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
4. **JEA, LAPS und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Erkläre den Nutzen eingeschränkter Verwaltung und wechselnder lokaler Kennwörter.

#### Kontrollfragen

1. Warum den Druckwarteschlangen-Dienst auf einem Domänencontroller abschalten?
2. Was ist an „Kennwort läuft nie ab“ riskant?
3. Wann ist ein Zertifikat „bald erneuern“?
4. Was bringt JEA?

### Modul 9: High Availability für Windows Server

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Reserve bei Knotenausfall rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Quorum mit der Mehrheitsregel nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende Update-Ablauf im Cluster planen.
  * Nach Abschluss dieses Moduls kann der Lernende synchrone und asynchrone Replikation unterscheiden.
* **Voraussetzungen:** Modul 5 und 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Failover Clustering: Failover Cluster Nodes, Networks, Roles und Resources verstehen; Cluster als HA-Grundlage für File Server, Hyper-V und andere Workloads einsetzen | 1,25 |
| 9.2 | Cluster Validation: Cluster Validation Tests für Hardware, Storage, Network und System interpretieren; Validation-Ergebnisse vor Produktivbetrieb und Erweiterungen auswerten | 1,25 |
| 9.3 | Quorum and Witness: Node Majority, File Share Witness, Cloud Witness und Disk Witness vergleichen; Quorum nach Knotenzahl, Standort und Ausfallszenario planen | 1,25 |
| 9.4 | Clustered Roles: Clustered Roles, Preferred Owners, Dependencies und Failover-Einstellungen verwalten; Workload-Failover und Wartung kontrolliert betreiben | 1,25 |
| 9.5 | Cluster-Aware Updating: Cluster-Aware Updating für Patch-Prozesse ohne lange Serviceunterbrechung einsetzen; Drain, Update, Reboot und Resume als Wartungsablauf verstehen | 1,25 |
| 9.6 | Storage Spaces Direct: Storage Spaces Direct für hyperkonvergente Cluster-Storage-Szenarien einordnen; Nodes, Drives, Volumes, ReFS und Health Monitoring verstehen | 1,25 |
| 9.7 | Storage Replica: Storage Replica für synchrone/asynchrone Volume-Replikation und Stretch-Szenarien einordnen; RTO/RPO, Netzwerk und Datenkonsistenz bewerten | 1,25 |
| 9.8 | HA Troubleshooting: Quorum Loss, Cluster Validation Errors, Failover-Probleme, CSV Issues oder Storage Replica Lag analysieren; Failover Cluster Manager, Cluster Logs, PowerShell, Event Logs und Storage Health Service nutzen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Failover-Cluster und Validierung (Einheiten 9.1 und 9.2):** Führe `bash hochverfuegbarkeit.sh` aus. Lies Schritt 1 und 2. Erkläre die Reserve-Rechnung und den Status „Warnung“ der Validierung.
2. **Quorum, Zeuge und Rollen (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Begründe die Ergebnisse der fünf Fälle und beschreibe die Rollenverteilung nach dem Ausfall von `k2`. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Cluster-Updates und Direkte Speicherplätze (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Beschreibe den Ablauf und die nutzbare Kapazität.
4. **Speicherreplikation und Fehlersuche (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Vergleiche synchron und asynchron und nenne die Prüfschritte bei „Cluster verliert Quorum“.

#### Kontrollfragen

1. Wann reicht die Reserve bei drei Knoten nicht?
2. Warum braucht ein Zwei-Knoten-Cluster einen Zeugen?
3. Wie viel nutzbar bleibt bei dreifacher Spiegelung nach Reparaturreserve?
4. Was ist der RPO bei synchroner Replikation?

### Modul 10: Disaster Recovery und Backup

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende RTO und RPO je Dienst festlegen.
  * Nach Abschluss dieses Moduls kann der Lernende Sicherungsspeicher abschätzen.
  * Nach Abschluss dieses Moduls kann der Lernende AD-Wiederherstellungsfälle unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Sicherungen selbst absichern.
* **Voraussetzungen:** Modul 2, 5 und 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | DR Planning: RTO, RPO, Workload-Kritikalität, Abhängigkeiten und Recovery-Reihenfolge erfassen; DR-Lösungen nach Business Impact, Kosten und technischer Umsetzbarkeit priorisieren | 1,25 |
| 10.2 | Windows Server Backup: Windows Server Backup für Files, Volumes, System State und Bare-Metal-nahe Recovery einordnen; Backup-Zeitpläne, Ziele und Restore-Tests planen | 1,25 |
| 10.3 | System State and AD Recovery: System State Recovery für AD DS und kritische Rollen verstehen; Domain Controller Recovery mit Replikation, Tombstone und FSMO-Rollen beachten | 1,25 |
| 10.4 | Hyper-V Replica: Hyper-V Replica für VM-Replikation zwischen Hosts oder Standorten konfigurieren; Planned, Test und Unplanned Failover unterscheiden | 1,25 |
| 10.5 | Azure Backup: Recovery Services Vault, MARS Agent, Azure VM Backup und Backup Policies einordnen; Retention, Soft Delete und Backup Security verstehen | 1,25 |
| 10.6 | Azure Site Recovery: Azure Site Recovery für Disaster Recovery nach Azure planen; Replication Policy, Mobility Service, Recovery Plans, Test Failover und Failback verstehen | 1,25 |
| 10.7 | Backup Security: Backups gegen Löschung, Ransomware und unbefugten Zugriff absichern; Immutable-/Offline-nahe Strategien und Zugriffskontrolle berücksichtigen | 1,25 |
| 10.8 | DR Troubleshooting: Backup Failures, Restore-Probleme, Replica Health Issues, ASR Agent Errors oder Failover-Probleme analysieren; Backup Reports, Event Logs, Hyper-V Replica Health, ASR Jobs und Recovery Services Vault verwenden | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **DR-Planung und Windows Server Backup (Einheiten 10.1 und 10.2):** Führe `bash wiederanlauf.sh` aus. Lies Schritt 1 und 2. Ordne die Dienste nach RTO und rechne den Speicherbedarf nach.
2. **System State, AD-Recovery und Replikat (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Ordne die drei Fälle zu und nenne die VM über dem Replikationsziel. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **Azure Backup und Site Recovery (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Rechne die Wiederherstellungspunkte und die Dauer des Failover-Plans.
4. **Sicherungsschutz und Fehlersuche (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Nenne die Lücken und die Prüfreihenfolge bei „Sicherung schlägt fehl“.

#### Kontrollfragen

1. Was drückt RTO aus?
2. Wann reicht eine nicht maßgebliche Wiederherstellung?
3. Warum ist die unveränderbare Kopie wichtig?
4. Wann übt man die Wiederherstellung?

### Modul 11: Migration, Upgrade, Monitoring und Troubleshooting

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Bestand nach Lebenszyklus bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Wellen planen.
  * Nach Abschluss dieses Moduls kann der Lernende Upgrade und Migration unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Alarme mit Dauer entwerfen.
* **Voraussetzungen:** Modul 2 bis 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Migration Assessment: Server-, App-, Storage- und Netzwerkabhängigkeiten inventarisieren; Migrationen nach Risiko, Downtime, Kosten, Kompatibilität und Rollback bewerten | 1,25 |
| 11.2 | Azure Migrate: Azure Migrate für Discovery, Assessment, Dependency Analysis und Server Migration einsetzen; Readiness, Sizing und Test Migration in Entscheidungsprozesse einbeziehen | 1,25 |
| 11.3 | Windows Server Upgrade: In-place Upgrade, Side-by-side Migration und Neuaufbau vergleichen; Kompatibilität, Backup, Rollback und Testumgebung vor Upgrade sicherstellen | 1,25 |
| 11.4 | AD DS Migration: Domain Controller und AD DS Infrastruktur auf neuere Windows Server Versionen migrieren; FSMO, DNS, SYSVOL, Replikation und Health Checks im Upgrade-Prozess absichern | 1,25 |
| 11.5 | IIS and App Migration: IIS Websites, App Pools, Bindings, Certificates und Dependencies erfassen; Migration zu Azure App Service, Azure VM oder neuer Windows Server Plattform bewerten | 1,25 |
| 11.6 | Monitoring: Azure Monitor, Log Analytics, Event Viewer, Performance Monitor und Alerts für Hybridumgebungen nutzen; Baselines, Trends und Kapazität in Monitoring-Konzepten berücksichtigen | 1,25 |
| 11.7 | Troubleshooting Methodik: Root Cause Analysis für AD DS, Network, VM, Storage, Security und App-Probleme strukturieren; Symptom, Scope, letzter Change, Logs, Tests und Mitigation dokumentieren | 1,25 |
| 11.8 | Migration/Monitoring Troubleshooting: Discovery-Fehler, Cutover-Probleme, Performance-Abweichungen, fehlende Logs oder fehlerhafte Alerts analysieren; Azure Migrate Logs, Event Viewer, PerfMon, Log Analytics, IIS Logs und Network Tests kombinieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Bestandsbewertung und Azure Migrate (Einheiten 11.1 und 11.2):** Führe `bash migration.sh` aus. Lies Schritt 1 und 2. Nenne die Server mit Priorität und die Wellen.
2. **Upgrade und AD-Migration (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Beschreibe den Weg je Fall und die falsche Reihenfolge. Optional (nicht ausgeführt): Wiederhole das im Windows-Labor und vergleiche.
3. **IIS-Migration und Monitoring (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Nenne die Abhängigkeiten einer Anwendung und erkläre den Alarm mit Dauer.
4. **Methodik und Fehlersuche (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Dokumentiere Hypothese, Test und Ergebnis für ein eigenes Beispiel.

#### Kontrollfragen

1. Warum Wellen nach Abhängigkeit?
2. Wie wird ein Domänencontroller aktualisiert?
3. Wozu eine Dauer im Alarm?
4. Was gehört in das Fehlersuchprotokoll?

### Modul 12: Windows Server Hybrid Administrator Exam Readiness

* **Priorität:** 3 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende einen Lernplan aus Themen und Zeit erstellen.
  * Nach Abschluss dieses Moduls kann der Lernende Lücken nach Selbsteinschätzung ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Wiederholungen planen.
  * Nach Abschluss dieses Moduls kann der Lernende einen Laufbahnplan mit Nachweisen entwerfen.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Certification Roadmap: Aktuelle Zwei-Prüfungsstruktur AZ-800 plus AZ-801 und künftige AZ-802-Umstellung in die Planung aufnehmen; Prüfungszeitpunkt, Lernfortschritt und Retirement-Termine konkret berücksichtigen | 1 |
| 12.2 | AZ-800 Domain Review: AD DS, Hybrid Management, Virtualization/Containers, Networking und Storage wiederholen; Core Infrastructure Themen mit Hands-on Labs und PowerShell festigen | 1 |
| 12.3 | AZ-801 Domain Review: Security, High Availability, Disaster Recovery, Migration sowie Monitoring/Troubleshooting wiederholen; Advanced Services Szenarien mit Design- und Fehleranalyse trainieren | 1 |
| 12.4 | Hybrid Scenario Lab: Beispielumgebung mit AD DS, Azure Arc, File Services, Hyper-V, VPN, Azure Backup und Azure Monitor entwerfen; Entscheidungen nach Sicherheit, Verfügbarkeit, Betrieb und Kosten begründen | 1 |
| 12.5 | PowerShell Drill: Wichtige Cmdlets für AD DS, DNS, DHCP, Hyper-V, SMB, Cluster, Backup und Monitoring wiederholen; Outputs interpretieren und typische Fehler mit PowerShell eingrenzen | 1 |
| 12.6 | Troubleshooting Drill: Mehrteilige Fehler mit DNS, AD Replication, GPO, Arc Agent, Hyper-V, SMB, Cluster und Backup analysieren; Logs, Tools und nächste beste Aktion prüfungstauglich ableiten | 1 |
| 12.7 | Exam Strategy: Szenariofragen nach Rolle, Umgebung, Constraint, Risiko und nächster bester Aktion beantworten; Case Studies, Multi-Select und technische Detailfragen mit Zeitbudget bearbeiten | 1 |
| 12.8 | Career Roadmap: Windows Server Hybrid Administrator als Brücke zwischen klassischer Infrastruktur und Azure Operations einordnen; Nächste Schritte wie AZ-104, AZ-800/801 bzw. AZ-802, AZ-500/SC-500, SC-300 oder AZ-305 ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Fahrplan und Lückenanalyse (Einheiten 12.1 und 12.2):** Führe `bash pruefungsvorbereitung.sh` aus. Lies Schritt 1 und 2. Passe die Zeiten an deinen Alltag an und trage deine eigene Einschätzung ein.
2. **Wiederholung und Szenarien (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Wähle drei Themen und plane Wiederholungstermine. Erstelle eine eigene Szenarien-Checkliste.
3. **Übung und Fehlersuche (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Schreibe die Lernkarten selbst und prüfe die Befehle in der Hilfe der Version. Übe die Fehlersuche an einem Beispiel aus dem Kurs.
4. **Strategie und Laufbahn (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Plane deine Zeit und lege Nachweise für die nächsten 24 Monate fest.

#### Kontrollfragen

1. Warum gehören keine Prüfungsfragen in das Material?
2. Wie ordnet die Lückenanalyse die Themen?
3. Was bringt verteilte Wiederholung?
4. Was gehört in einen Laufbahnplan?
