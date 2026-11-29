# Lehrplan: CompTIA Security+ Grundlagen

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Netzwerktechnik (IP, DNS, Ports), im Umgang mit Linux oder Windows und der Befehlszeile; Python-Kenntnisse sind hilfreich, aber nicht nötig, weil die Skripte kommentiert sind |
| **Gesamtumfang** | 12 Module, 110 UE (zu 45 Minuten; 82,5 Stunden) |
| **Fokus-Technologien** | Sicherheitskonzepte und Kryptografie, Bedrohungen und Angriffe, Schwachstellenmanagement, Sicherheitsarchitektur, Netzwerksicherheit, Identität und Zugriff, Endpoint-, Anwendungs- und Datensicherheit, Security Operations, Incident Response und Forensik, Governance, Risiko und Compliance, Business Continuity und Sicherheitsprogramm sowie Wiederholung mit einem Abschluss-Lab (ohne Prüfungsfragen) |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die offizielle Prüfungsbeschreibung von CompTIA und kein Prüfungsmaterial. **Die Skripte laufen im Cloud-Container (Ubuntu 24.04.5) und verwenden, wo möglich, echte Werkzeuge** (openssl, gpg, nftables-Syntaxprüfung, nmap und tcpdump auf dem Loopback, sqlite3, hashlib, hmac, tar). Dazu kommen **Modelle und Rechnungen mit erfundenen Daten** (Risikoregister, Priorisierung, Playbooks). Es wurde **kein Netz außerhalb des Containers** gescannt, kein echtes System angegriffen und keine Schadsoftware benutzt; Angriffe sind harmlose Nachbildungen gegen Testdaten. Aussagen zu Normen, Gesetzen und Prüfungsinhalten sind Fachwissen und **nicht bestätigt**; Rechtsaussagen sind keine Rechtsberatung. Ob die Prüfung in dieser Form und mit diesen Themen aktuell angeboten wird, wurde **nicht geprüft**. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Security+ Grundlagen und Security Concepts | 1 | 8 |
| 2 | Threats, Attacks und Vulnerabilities | 1 | 10 |
| 3 | Vulnerability Management und Mitigations | 1 | 9 |
| 4 | Security Architecture und Secure Design | 1 | 10 |
| 5 | Network Security und Infrastructure Hardening | 1 | 10 |
| 6 | Identity, Access Management und Authentication | 1 | 9 |
| 7 | Endpoint, Application und Data Security | 1 | 9 |
| 8 | Security Operations und Monitoring | 1 | 10 |
| 9 | Incident Response, Forensics und Recovery | 1 | 10 |
| 10 | Governance, Risk und Compliance | 1 | 9 |
| 11 | BCDR, Security Program und Management Oversight | 2 | 8 |
| 12 | Security+ Exam Readiness und Abschluss-Lab | 3 | 8 |
| **Gesamt** | 12 Module | 10 × Priorität 1, 1 × Priorität 2, 1 × Priorität 3 | **110** |

**Priorität 1** (Pflicht) sind die Module 1 bis 10 (94 UE). **Priorität 2** (empfohlen) ist Modul 11 (8 UE), **Priorität 3** (Abschluss) ist Modul 12 (8 UE). Das ergibt 110 UE. Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „CompTIA Security+“ (Kopie; Original unverändert) mit 12 Modulen und 96 Einheiten. Es wurde **keine externe Quelle** (Prüfungsbeschreibung, Normen, Handbücher) gelesen. Aussagen zu Funktionen, Normen und Begriffen sind Fachwissen und **nicht bestätigt**; Zahlen, Namen und Adressen sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitentitel sind im Excel schematisch formuliert; die Aufgaben konkretisieren sie. Die Einheit „Domain Review“ (Modul 12) ist als eigene Zuordnung ohne Prüfungsgewichte umgesetzt.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Skripte laufen auf Ubuntu 24.04 (oder ähnlich) mit Bash, Python 3, `openssl`, `gpg`, `nmap`, `tcpdump`, `nft` und `tar`; fehlende Werkzeuge installiert man mit dem Paketmanager. Netzwerkteile benutzen nur `127.0.0.1` und Dokumentationsadressen.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/sp26` und räumen am Ende auf. Sie erwarten die Datei `lab.sh` im Kursordner.

**Nicht ausgeführt:** SIEM-, EDR-, Cloud- und Verzeichnisprodukte, Hardware-Firewalls, Funknetze, echte Schadsoftware und jede Prüfung fremder Systeme.

## B. Detaillierter Modulaufbau

### Modul 1: Security+ Grundlagen und Security Concepts

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Schutzziele und Nichtabstreitbarkeit an einem Beispiel prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Controls nach Kategorie und Funktion einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Zero-Trust-Entscheidungen aus Signalen ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende Hash, symmetrische und asymmetrische Verfahren unterscheiden.
* **Voraussetzungen:** Grundkenntnisse Linux.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | CIA Triad: Confidentiality, Integrity und Availability als zentrale Schutzziele erklären; Schutzziele in Szenarien wie Datenleck, Manipulation oder Ausfall zuordnen | 1 |
| 1.2 | AAA und Non-Repudiation: Authentication, Authorization und Accounting unterscheiden; Non-Repudiation durch Signaturen, Logs und Nachweise einordnen | 1 |
| 1.3 | Security Controls: Administrative, technische und physische Controls unterscheiden; Preventive, detective, corrective, deterrent, compensating und directive Controls zuordnen | 1 |
| 1.4 | Zero Trust Grundlagen: Never trust, always verify und least privilege als Grundprinzipien anwenden; Identity, Device Posture, Policy Engine und kontinuierliche Prüfung einordnen | 1 |
| 1.5 | Change Management: Security-Auswirkungen von Changes bewerten; Approval, Testing, Rollback, Documentation und Version Control als Prozessschritte verstehen | 1 |
| 1.6 | Kryptografie Basics: Symmetrische und asymmetrische Verschlüsselung, Hashing und Signaturen unterscheiden; PKI, Zertifikate und Key Management grundlegend einordnen | 1 |
| 1.7 | Deception und Disruption: Honeypots, Honeynets und Deception-Technologien als Erkennungsmittel verstehen; Nutzen und Grenzen solcher Technologien bewerten | 1 |
| 1.8 | Grundlagen-Troubleshooting: Security-Begriffe in Praxisfälle übersetzen; Kontrolltyp, Risiko und passende Gegenmassnahme bestimmen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Schutzziele, AAA und Signatur (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Lies Schritt 1 und 2. Beschreibe, welches Schutzziel jeweils verletzt wäre, wenn die Prüfsumme nicht stimmt oder die Signatur nach der Änderung scheitert, und nenne die drei A von AAA im Protokoll.
2. **Controls und Zero Trust (Einheiten 1.3 und 1.4):** Lies Schritt 3 und 4. Ordne jedem Control Kategorie und Funktion zu und begründe die Entscheidung bei der Anfrage von einem nicht konformen Gerät. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Change und Kryptografie (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6. Nenne die fehlenden Felder je Änderungsantrag und erkläre, warum das falsche Passwort bei der Entschlüsselung einen Fehlercode liefert.
4. **Köder und Fallbeispiele (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8. Erkläre, warum jeder Zugriff auf den Köder verdächtig ist, und ordne ein eigenes Szenario Schutzziel und Gegenmaßnahme zu.

#### Kontrollfragen

1. Welches Schutzziel prüft `sha256sum -c`?
2. Was beweist eine gültige Signatur?
3. Warum ist die Firewall-Regel ein „preventive“ Control?
4. Was ändert Zero Trust an der Entscheidung?

### Modul 2: Threats, Attacks und Vulnerabilities

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Malware-Arten und Ransomware-Hinweise erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Phishing und Passwortangriffe anhand von Daten unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Injektion, XSS und Pfadtraversierung verhindern.
  * Nach Abschluss dieses Moduls kann der Lernende Fehlkonfigurationen und Lieferkettenrisiken prüfen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Malware und Ransomware: Viren, Würmer, Trojaner, Rootkits, Spyware und Ransomware unterscheiden; Typische Symptome und Schutzmassnahmen benennen | 1,25 |
| 2.2 | Social Engineering: Phishing, Spear Phishing, Whaling, Vishing, Smishing und Pretexting erkennen; Awareness, MFA und Meldewege als Gegenmassnahmen einordnen | 1,25 |
| 2.3 | Password Attacks: Brute Force, Password Spraying, Credential Stuffing und Rainbow Tables unterscheiden; MFA, Lockout, starke Passwörter und Monitoring als Schutz verwenden | 1,25 |
| 2.4 | Web Application Attacks: Injection, XSS, CSRF, SSRF und Directory Traversal grob erklären; Input Validation, WAF und sichere Entwicklung als Mitigationen zuordnen | 1,25 |
| 2.5 | Network Attacks: On-path, DNS Poisoning, ARP Spoofing, DDoS und Rogue DHCP erkennen; Verschlüsselung, Segmentation und Monitoring als Schutzmassnahmen bewerten | 1,25 |
| 2.6 | Cloud und Container Risks: Fehlkonfigurationen, offene Storage Buckets, unsichere APIs und Secrets im Image erkennen; Least Privilege, Scanning und Governance als Kontrollen anwenden | 1,25 |
| 2.7 | Supply Chain Threats: Abhängigkeiten, kompromittierte Updates und Third-Party-Risiken einordnen; SBOM, Code Signing und Vendor Risk Management als Schutz verstehen | 1,25 |
| 2.8 | Threat Troubleshooting: Indikatoren und Symptome einem Angriffstyp zuordnen; Threat, Vulnerability und Mitigation in Szenarien trennen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Malware und Phishing (Einheiten 2.1 und 2.2):** Führe `bash bedrohungen.sh` aus. Lies Schritt 1 und 2. Erkläre, warum hohe Entropie auf Verschlüsselung hinweist, und nenne die Merkmale, nach denen die Phishing-Mail bewertet wird.
2. **Passwort- und Webangriffe (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Beschreibe den Unterschied zwischen Brute Force und Spraying im Protokoll und erkläre, warum die Eingabe mit Parameter keine Zeilen liefert. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Netzwerk und Cloud (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Nenne den Hinweis auf ARP-Spoofing und die drei Befunde im Dockerfile.
4. **Lieferkette und Zuordnung (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Erkläre, was die Prüfsummenprüfung der Bibliothek zeigt, und ordne zwei eigene Indikatoren einem Angriffstyp zu.

#### Kontrollfragen

1. Welche Entropie hat der verschlüsselte Zufall im Beispiel?
2. Warum wird das Konto `anna` im Wörterbuchversuch geknackt?
3. Was verhindert die SQL-Injection im Beispiel?
4. Was meldet die Hashprüfung der Bibliothek nach der Änderung?

### Modul 3: Vulnerability Management und Mitigations

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Assets und Dienste inventarisieren.
  * Nach Abschluss dieses Moduls kann der Lernende Befunde nach Risiko statt nur nach CVSS ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Maßnahmen wählen: patchen, kompensieren, isolieren.
  * Nach Abschluss dieses Moduls kann der Lernende Indikatoren aus Bedrohungsdaten mit eigenen Protokollen abgleichen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Asset und Exposure Management: Assets, Software, Services und Daten als Grundlage für Schwachstellenmanagement erfassen; Exposition nach Internetzugang, Kritikalität und Datenklasse bewerten | 1 |
| 3.2 | Vulnerability Scanning: Credentialed und non-credentialed Scans unterscheiden; False Positives, Scan Windows und sichere Scan-Durchführung beachten | 1 |
| 3.3 | CVSS und Priorisierung: CVSS als technische Schweregradbewertung interpretieren; Priorisierung mit Business Impact, Exploitability und Exposure kombinieren | 1,25 |
| 3.4 | Patch und Remediation: Patchen, Konfigurationsänderung, Isolation und Decommissioning als Maßnahmen vergleichen; Remediation nach Risiko und Betriebsimpact planen | 1 |
| 3.5 | Compensating Controls: Kompensierende Kontrollen für nicht sofort behebbare Risiken einsetzen; Ausnahmen dokumentieren und befristen | 1,25 |
| 3.6 | Secure Coding Basics: SAST, DAST, Code Review und Input Validation einordnen; Secure SDLC und Testing als präventive Maßnahmen verstehen | 1 |
| 3.7 | Threat Intelligence: OSINT, ISACs, kommerzielle Feeds und interne Telemetrie unterscheiden; Indicators of Compromise und TTPs sinnvoll nutzen | 1 |
| 3.8 | Mitigation Troubleshooting: Unklare Findings, fehlende Owner und nicht patchbare Systeme strukturieren; Risikoentscheidung und nächste Maßnahme dokumentieren | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Inventar und Scanarten (Einheiten 3.1 und 3.2):** Führe `bash schwachstellen.sh` aus. Lies Schritt 1 und 2. Beschreibe, was der Scan auf dem Loopback findet, und vergleiche die Befunde mit und ohne Anmeldedaten.
2. **CVSS und Maßnahmen (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Begründe die Reihenfolge der drei Befunde und wähle für jedes System die Maßnahme. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Ausnahmen und Quelltext (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Nenne den Grund für die abgelaufene Ausnahme und die gefundenen Zeilen im Quelltext.
4. **Bedrohungsdaten und Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Erkläre den Treffer im Protokoll und beschreibe das Vorgehen bei einem Befund ohne Verantwortlichen.

#### Kontrollfragen

1. Wie viele Befunde bringt der Scan mit Anmeldedaten im Beispiel?
2. Welcher Befund steht vorn?
3. Was geschieht mit dem Altgerät, das nicht patchbar ist?
4. Was meldet die statische Analyse?

### Modul 4: Security Architecture und Secure Design

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Defense in Depth, Least Privilege und Fail Secure anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende Zonen und Pfade modellieren.
  * Nach Abschluss dieses Moduls kann der Lernende Verantwortungsteilung in der Cloud einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Redundanz in Verfügbarkeit umrechnen.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Secure Architecture Principles: Defense in Depth, Least Privilege und Fail Secure in Designs anwenden; Security by Design statt nachträglicher Reparatur verstehen | 1,25 |
| 4.2 | Network Segmentation: VLANs, Subnets, DMZ und Mikrosegmentierung unterscheiden; Blast Radius durch Zonenmodell reduzieren | 1,25 |
| 4.3 | Cloud Security Architecture: Shared Responsibility, Security Groups, IAM und Logging in Cloud-Umgebungen einordnen; Public, private und hybrid Cloud nach Sicherheitsanforderungen bewerten | 1,25 |
| 4.4 | Virtualization und Containers: Hypervisor-, VM-, Container- und Image-Risiken verstehen; Isolation, Image Scanning und Runtime Controls als Maßnahmen zuordnen | 1,25 |
| 4.5 | Resilience und HA: Redundanz, Load Balancing, Clustering und Geographic Distribution einordnen; Availability als Security-Ziel im Design berücksichtigen | 1,25 |
| 4.6 | Secure Protocols: TLS, SSH, SFTP, IPsec und sichere Managementprotokolle zuordnen; Unsichere Protokolle wie Telnet und FTP vermeiden | 1,25 |
| 4.7 | Embedded, IoT und OT: Spezielle Risiken eingebetteter, IoT- und OT-Systeme erkennen; Segmentierung, Monitoring und Patch-Strategien als Schutz einsetzen | 1,25 |
| 4.8 | Architecture Troubleshooting: Single Points of Failure, offene Pfade und fehlende Logs erkennen; Designentscheidungen nach Risiko, Kosten und Betrieb bewerten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Prinzipien und Segmentierung (Einheiten 4.1 und 4.2):** Führe `bash architektur.sh` aus. Lies Schritt 1 und 2. Nenne den verletzten Grundsatz je Fehler und beschreibe die Wirkung der Regel DMZ nach Intern auf den Blast Radius.
2. **Cloud und Isolation (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Beschreibe die Verantwortung des Kunden je Dienstmodell und den Unterschied zwischen Container und VM. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Resilienz und Protokolle (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Rechne die Ausfallzeit nach und nenne für drei unsichere Protokolle die sichere Alternative.
4. **Eingebettete Systeme und Fehlersuche (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Nenne Gegenmaßnahmen für lange Lebensdauer und die Single-Point-of-Failure-Kandidaten.

#### Kontrollfragen

1. Welche Zonen sind nach dem Ausfall der Regel DMZ nach Intern erreichbar?
2. Wie viele Stunden Ausfall hat eine Instanz mit 99 Prozent im Jahr?
3. Welche Alternative ersetzt Telnet?
4. Welche Komponente bündelt die Abhängigkeiten?

### Modul 5: Network Security und Infrastructure Hardening

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Firewall-Regelwerke lesen und prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Signatur- und Anomalieerkennung unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Zugangsentscheidungen nach Gerätezustand ableiten.
  * Nach Abschluss dieses Moduls kann der Lernende TLS-Verbindungen und Ablehnungen deuten.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Firewalls und ACLs: Stateful, stateless und next-generation Firewalls unterscheiden; Regeln nach Quelle, Ziel, Port, Protokoll und Richtung lesen | 1,25 |
| 5.2 | IDS, IPS und NDR: Intrusion Detection, Prevention und Network Detection Response einordnen; Signatur-, Anomalie- und verhaltensbasierte Erkennung vergleichen | 1,25 |
| 5.3 | VPN und Remote Access: Site-to-Site und Remote-Access-VPN unterscheiden; MFA, Split Tunneling und Endpoint Posture als Sicherheitsaspekte bewerten | 1,25 |
| 5.4 | NAC und 802.1X: Network Access Control für Benutzer- und Gerätezugriff verstehen; RADIUS, Zertifikate und Posture Checks grob einordnen | 1,25 |
| 5.5 | Wireless Security: WPA2/WPA3, Enterprise WLAN und Guest Networks unterscheiden; Rogue APs, Evil Twin und schwache PSKs als Risiken erkennen | 1,25 |
| 5.6 | Secure Network Services: DNS Security, DHCP Snooping, Port Security und sichere Managementzugriffe einordnen; Unsichere Defaults und offene Dienste reduzieren | 1,25 |
| 5.7 | Load Balancer und Proxies: Reverse Proxy, Forward Proxy und Load Balancer sicherheitlich einordnen; TLS Termination, WAF und Content Filtering verstehen | 1,25 |
| 5.8 | Infrastructure Troubleshooting: Blockaden, falsche ACLs, VPN-Fehler und WLAN-Authentifizierung analysieren; Logs, Regelprüfung und Verbindungstests kombinieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Firewall und IDS (Einheiten 5.1 und 5.2):** Führe `bash netzwerk.sh` aus. Lies Schritt 1 und 2. Erkläre die Regeln im Regelwerk, den Rückgabecode der Syntaxprüfung und den Unterschied zwischen Signatur und Anomalie im Protokoll.
2. **VPN, NAC und WLAN (Einheiten 5.3 und 5.4):** Lies Schritt 3 bis 5. Beschreibe den Unterschied zwischen Site-to-Site und Remote Access, die Zugangsentscheidung je Gerät und den Evil-Twin-Hinweis. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **TLS und Proxy (Einheiten 5.5 und 5.6):** Lies Schritt 6 und 7. Nenne Protokollversion und Verschlüsselung der Verbindung und das Ergebnis des TLS-1.3-Versuchs.
4. **Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 8. Erkläre, was „Verbindung abgelehnt“ gegenüber einer Zeitüberschreitung über die Ursache aussagt.

#### Kontrollfragen

1. Was macht `policy drop`?
2. Welche Verbindung erlaubt das Modell von `203.0.113.5` zu Port 22?
3. Was zeigt die gleiche SSID mit unbekannter MAC?
4. Welche Protokollversion verwendet die Verbindung?

### Modul 6: Identity, Access Management und Authentication

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende effektive Rechte aus Gruppen berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Einmalcodes nach RFC 6238 nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende signierte Token auf Signatur und Ablauf prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Konten nach Lebenszyklus und Aktivität prüfen.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | IAM Grundlagen: Identities, Accounts, Groups, Roles und Policies unterscheiden; Least Privilege und Need-to-Know umsetzen | 1 |
| 6.2 | Authentication Factors: Knowledge, Possession, Inherence, Somewhere you are und Something you do einordnen; MFA-Methoden nach Sicherheit und Nutzererfahrung bewerten | 1 |
| 6.3 | SSO und Federation: Single Sign-On, SAML, OAuth und OpenID Connect auf hoher Ebene unterscheiden; Federation für organisationsübergreifende Zugriffe verstehen | 1,25 |
| 6.4 | PAM: Privileged Access Management für Admin-Konten einordnen; JIT/JEA, Session Recording und Credential Vaulting als Kontrollen verstehen | 1 |
| 6.5 | Account Lifecycle: Joiner-Mover-Leaver-Prozesse für Identitäten definieren; Deprovisioning und Rezertifizierung als Sicherheitskontrollen nutzen | 1,25 |
| 6.6 | Access Reviews: Berechtigungsreviews und Attestierungen planen; Orphaned Accounts, Shared Accounts und Privilege Creep erkennen | 1 |
| 6.7 | Directory Services: LDAP, Kerberos und Directory-Strukturen auf Security+-Niveau einordnen; Gruppen und Policies als Zugriffsbasis verstehen | 1 |
| 6.8 | IAM Troubleshooting: AccessDenied, MFA-Probleme, falsche Gruppen und abgelaufene Tokens analysieren; Logs, Policy Evaluation und Accountstatus verwenden | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Rechte und Faktoren (Einheiten 6.1 und 6.2):** Führe `bash identitaet.sh` aus. Lies Schritt 1 und 2. Berechne die effektiven Rechte von `ben` und erkläre, warum der Code im nächsten Zeitfenster anders ist.
2. **Token und PAM (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Beschreibe, wann ein Token gültig ist, und begründe die Ablehnung des Antrags von `ben`. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Lebenszyklus und Review (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Nenne Joiner, Mover und Leaver im Beispiel und die Auffälligkeiten der Kontoliste.
4. **Verzeichnis und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Beschreibe den Ablauf bei Kerberos in drei Schritten und die Prüfreihenfolge bei AccessDenied.

#### Kontrollfragen

1. Welchen Wert liefert der RFC-Testfall?
2. Welche Prüfung scheitert bei falschem Schlüssel?
3. Warum wird der Antrag mit 480 Minuten abgelehnt?
4. Welches Konto ist verwaist?

### Modul 7: Endpoint, Application und Data Security

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Konfigurationen gegen eine Baseline prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Geräterichtlinien auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Geheimnisse im Quelltext finden.
  * Nach Abschluss dieses Moduls kann der Lernende Sicherungen mit Restore-Test absichern.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Endpoint Security: Antivirus, EDR, Host Firewall und Hardening vergleichen; Endpoint Alerts und Quarantäne grundlegend interpretieren | 1 |
| 7.2 | Patch und Configuration Baselines: Sichere Baselines für Clients, Server und mobile Geräte anwenden; Patch-Status und Konfigurationsabweichungen als Risiken erkennen | 1 |
| 7.3 | Mobile und BYOD Security: MDM, MAM, Remote Wipe und Containerization einordnen; BYOD-Risiken durch Policies und technische Controls mindern | 1,25 |
| 7.4 | Application Security: Secure SDLC, Code Review, Secrets Management und API Security einordnen; Sicherheitsanforderungen früh im Entwicklungsprozess berücksichtigen | 1 |
| 7.5 | Data Security: DLP, Data Classification, Tokenization, Masking und Encryption unterscheiden; Schutzmassnahmen nach Datenklasse ableiten | 1,25 |
| 7.6 | Backup und Recovery Controls: Backups, Snapshots, Offline/Immutable Backups und Restore-Tests einordnen; Ransomware-Resilienz durch getrennte Backups verbessern | 1 |
| 7.7 | Email und Web Security: Spam Filter, DMARC/DKIM/SPF, Secure Web Gateway und URL Filtering einordnen; Phishing- und Malware-Schutz im Kommunikationsfluss verstehen | 1 |
| 7.8 | Endpoint/App/Data Troubleshooting: EDR-Findings, DLP-Alerts, App-Fehler und Backup-Probleme eingrenzen; Logs, Baselines und Security-Tools zusammenführen | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Härtung und Baselines (Einheiten 7.1 und 7.2):** Führe `bash endpunkt.sh` aus. Lies Schritt 1 und 2. Nenne die Abweichungen der SSH-Konfiguration und das veraltete Paket.
2. **Mobile Geräte und Geheimnisse (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Beschreibe, warum zwei Geräte nicht konform sind, und nenne die gefundenen Zeilen mit Geheimnissen. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Daten und Sicherung (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Vergleiche Maskierung, Tokenisierung und Verschlüsselung und beschreibe den Restore-Test.
4. **E-Mail-Schutz und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Bewerte SPF und DMARC im Beispiel und erkläre den DLP-Treffer.

#### Kontrollfragen

1. Welche Einstellungen weichen ab?
2. Warum sieht man im verschlüsselten Archiv keinen Klartext?
3. Wie viele Dateien liefert der Restore-Test?
4. Welche DMARC-Richtlinie steht im Beispiel?

### Modul 8: Security Operations und Monitoring

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Logs normalisieren und korrelieren.
  * Nach Abschluss dieses Moduls kann der Lernende Playbooks als Ablauf mit Genehmigung beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Alarme nach Punkten priorisieren.
  * Nach Abschluss dieses Moduls kann der Lernende fehlende Logs und Rauschen erkennen.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Security Monitoring: Logquellen, Telemetrie und zentrale Sichtbarkeit für Security Operations verstehen; System-, Netzwerk-, Cloud-, IAM- und Application Logs einordnen | 1,25 |
| 8.2 | SIEM: Logsammlung, Normalisierung, Korrelation und Alerting in einem SIEM erklären; Use Cases und Regeln nach Risiko und False Positives bewerten | 1,25 |
| 8.3 | SOAR und Playbooks: Security Orchestration, Automation and Response für wiederholbare Ablaufe einordnen; Automatisierte Reaktion mit Genehmigung und Logging absichern | 1,25 |
| 8.4 | Alert Triage: Alerts nach Severity, Asset-Kritikalität, Confidence und Impact priorisieren; False Positives und Duplikate erkennen | 1,25 |
| 8.5 | Threat Hunting Basics: Hypothesenbasierte Suche nach verdächtigem Verhalten verstehen; IOCs, TTPs und Baselines für Hunting nutzen | 1,25 |
| 8.6 | Endpoint und Network Telemetry: EDR, NDR, NetFlow, DNS Logs und Proxy Logs als Quellen einordnen; Kommunikationsmuster und Anomalien erkennen | 1,25 |
| 8.7 | Vulnerability Operations: Scanning, Remediation Tracking und Exceptions operativ steuern; Patch-Status und Risikoentwicklung reporten | 1,25 |
| 8.8 | Operations Troubleshooting: Fehlende Logs, falsch konfigurierte Regeln und Alarmrauschen erkennen; Datenquellen, Zeitstempel und Korrelation prüfen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Logs und Korrelation (Einheiten 8.1 und 8.2):** Führe `bash betrieb.sh` aus. Lies Schritt 1 und 2. Beschreibe die Felder der normalisierten Ereignisse und die Bedingung der Korrelationsregel.
2. **Playbook und Triage (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Nenne die Schritte für den Alarm hoher Schwere und rechne die Punkte nach. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Hunting und Telemetrie (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Beschreibe die Hypothese und das Ergebnis der Suche und was der Mitschnitt zeigt.
4. **Operative Steuerung (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Nenne die Frist bei den Schwachstellen und die Quelle ohne Logs.

#### Kontrollfragen

1. Wann löst die Regel einen Alarm aus?
2. Welcher Alarm steht oben?
3. Wie viele Pakete schneidet der Mitschnitt mit?
4. Welche Quelle liefert keine Logs?

### Modul 9: Incident Response, Forensics und Recovery

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende IR-Phasen und Aufgaben zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Ereignisse und Vorfälle klassifizieren.
  * Nach Abschluss dieses Moduls kann der Lernende Beweise mit Hash und Beweiskette sichern.
  * Nach Abschluss dieses Moduls kann der Lernende Zeitlinien aus mehreren Protokollen bilden.
* **Voraussetzungen:** Modul 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Incident Response Lifecycle: Preparation, Identification, Containment, Eradication, Recovery und Lessons Learned anwenden; IR-Phasen in Szenariofragen korrekt zuordnen | 1,25 |
| 9.2 | Incident Classification: Security Event, Incident, Severity und Impact unterscheiden; Priorisierung nach betroffenen Assets, Daten und Ausbreitung vornehmen | 1,25 |
| 9.3 | Containment: Kurzfristige und langfristige Eindämmung unterscheiden; Host isolieren, Konto sperren, Firewall-Regel setzen oder Token widerrufen einordnen | 1,25 |
| 9.4 | Evidence und Forensics: Chain of Custody, Integrity Preservation und sichere Beweissammlung verstehen; Logs, Images, Screenshots und Zeitlinien dokumentieren | 1,25 |
| 9.5 | Eradication: Root Cause entfernen, Malware beseitigen, Patches einspielen und Credentials rotieren; Persistenzmechanismen und Backdoors beachten | 1,25 |
| 9.6 | Recovery: Systeme kontrolliert wiederherstellen und überwachen; Restore, Validation und verstärktes Monitoring nach Incident nutzen | 1,25 |
| 9.7 | Lessons Learned: Timeline, Impact, Ursache, Maßnahmen und Verbesserungen dokumentieren; Kontrollen, Awareness und Detection nachbessern | 1,25 |
| 9.8 | IR Troubleshooting: Unklare Alerts, fehlende Logs und widersprüchliche Indikatoren bearbeiten; Hypothesen mit mehreren Datenquellen validieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Lebenszyklus und Klassifikation (Einheiten 9.1 und 9.2):** Führe `bash vorfall.sh` aus. Lies Schritt 1 und 2. Ordne die Phasen zu und begründe die Schwere der drei Ereignisse.
2. **Eindämmung und Beweissicherung (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Beschreibe die Wirkung der Rechteänderung und warum der Hash vor dem Kopieren gebildet wird. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Zeitlinie und Beseitigung (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Nenne die Reihenfolge der Ereignisse in der Zeitlinie und erkläre den Zweck der Rotation.
4. **Wiederherstellung und Fehlersuche (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Beschreibe, wie die Wiederherstellung geprüft wird, und bewerte die beiden Hypothesen.

#### Kontrollfragen

1. Welche Schwere hat der Datenabfluss?
2. Was belegt die Gleichheit der Hashwerte?
3. Welcher Eintrag steht in der Zeitlinie an Position 2?
4. Wie wird die Wiederherstellung geprüft?

### Modul 10: Governance, Risk und Compliance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinie, Standard, Verfahren und Leitfaden unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Risiken mit Wahrscheinlichkeit und Auswirkung bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Lieferantenunterlagen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Ausnahmen befristen und kompensieren.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Security Governance: Policies, Standards, Procedures und Guidelines unterscheiden; Governance als Rahmen für kontrollierte Security-Entscheidungen verstehen | 1 |
| 10.2 | Risk Management: Risk Identification, Likelihood, Impact und Risk Register anwenden; Risk Acceptance, Avoidance, Transfer und Mitigation unterscheiden | 1 |
| 10.3 | Compliance und Privacy: Regulatorische Anforderungen und Datenschutzprinzipien auf hoher Ebene einordnen; Data Retention, Data Minimization und Legal Hold verstehen | 1,25 |
| 10.4 | Third-Party Risk: Vendor Assessment, SLA, MOU, NDA und Due Diligence einordnen; Lieferketten- und Outsourcing-Risiken bewerten | 1 |
| 10.5 | Audits und Assessments: Internal/External Audit, Pen Test, Vulnerability Assessment und Compliance Assessment unterscheiden; Findings, Evidence und Remediation Plans dokumentieren | 1,25 |
| 10.6 | Security Awareness: Schulungen, Phishing-Simulationen und Rollenspezifische Awareness planen; Metriken für Awareness-Wirksamkeit bewerten | 1 |
| 10.7 | Policy Exceptions: Ausnahmen dokumentieren, befristen und risikobasiert genehmigen; Kompensierende Kontrollen für Ausnahmen definieren | 1 |
| 10.8 | GRC Troubleshooting: Unklare Owner, fehlende Policies, Audit Findings und offene Risiken priorisieren; Governance-Probleme nachvollziehbar eskalieren | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Governance und Risiko (Einheiten 10.1 und 10.2):** Führe `bash grc.sh` aus. Lies Schritt 1 und 2. Ordne die Dokumentenebenen zu und rechne die Risikowerte nach.
2. **Compliance und Lieferanten (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Nenne die Pflichten je Datenart und die fehlenden Dokumente von Lieferant B. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Audits und Awareness (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Unterscheide Audit, Scan und Penetrationstest und rechne die Quoten nach.
4. **Ausnahmen und Fehlersuche (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Begründe, welche Ausnahme gültig ist, und nenne die Reihenfolge der offenen Punkte.

#### Kontrollfragen

1. Welches Risiko steht oben im Register?
2. Wie hoch ist der jährliche Erwartungswert im Beispiel?
3. Welche Klickrate hat die Buchhaltung?
4. Welche Ausnahme ist abgelaufen?

### Modul 11: BCDR, Security Program und Management Oversight

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Abhängigkeiten in einen Wiederanlauf überführen.
  * Nach Abschluss dieses Moduls kann der Lernende RTO und RPO gegen Sicherung und Restore prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen mit Zielen auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Maßnahmen nach Nutzen und Aufwand ordnen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Business Continuity: Kritische Prozesse, Abhängigkeiten und Ersatzverfahren verstehen; BCP als organisatorischen Rahmen für Ausfälle einordnen | 1 |
| 11.2 | Disaster Recovery: DR-Strategien, Wiederanlauf und technische Wiederherstellung unterscheiden; DR-Tests und Runbooks als Pflichtbestandteile verstehen | 1 |
| 11.3 | RTO und RPO: Recovery Time Objective und Recovery Point Objective erklären; Backup- und Replikationsstrategie aus RTO/RPO ableiten | 1 |
| 11.4 | Resilience Metrics: MTTR, MTTD, MTBF und Verfügbarkeit als Betriebsmetriken einordnen; Metriken für Security- und Betriebsverbesserung nutzen | 1 |
| 11.5 | Security Program Metrics: KPIs/KRIs für Schwachstellen, Incidents, Awareness und Compliance definieren; Management-Reporting auf Risiko und Fortschritt ausrichten | 1 |
| 11.6 | Security Culture: Security Champions, Awareness und klare Meldewege als Kulturfaktoren verstehen; Sicherheitsverhalten als kontinuierlichen Prozess fördern | 1 |
| 11.7 | Program Roadmap: Security-Maßnahmen nach Risiko, Aufwand und Abhängigkeiten priorisieren; Kurz-, mittel- und langfristige Verbesserungen planen | 1 |
| 11.8 | Program Troubleshooting: Metriken ohne Aussagekraft, fehlende Ownership und nicht getestete DR-Pläne erkennen; Security-Programm anhand Evidenz und Risiko verbessern | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Kontinuität und Wiederanlauf (Einheiten 11.1 und 11.2):** Führe `bash programm.sh` aus. Lies Schritt 1 und 2. Nenne die Reihenfolge des Wiederanlaufs und vergleiche die Strategien.
2. **RTO, RPO und Metriken (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Nenne die Lücken bei RPO und RTO und rechne MTTD, MTTR und Verfügbarkeit nach. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Kennzahlen und Kultur (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Bewerte die Kennzahlen gegen die Ziele und die Meldezeiten.
4. **Roadmap und Fehlersuche (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Begründe die Reihenfolge der Maßnahmen und nenne die Schwächen der beiden Beispiele.

#### Kontrollfragen

1. Welche Komponente läuft zuerst an?
2. Wo liegt die RPO-Lücke?
3. Wie hoch ist MTTR im Beispiel?
4. Welche Maßnahme steht oben?

### Modul 12: Security+ Exam Readiness und Abschluss-Lab

* **Priorität:** 3 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Lernstoff den fünf Bereichen zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Ports und Verschlüsselung wiederholen.
  * Nach Abschluss dieses Moduls kann der Lernende ein gemischtes Szenario von Phishing bis Lessons Learned bearbeiten.
  * Nach Abschluss dieses Moduls kann der Lernende Zeit und Lesestrategie planen.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Domain Review: General Security Concepts, Threats/Vulnerabilities/Mitigations, Security Architecture, Security Operations und Program Management wiederholen; Lernlücken nach Domaingewichtung priorisieren | 1 |
| 12.2 | PBQ Strategy: Performance-Based Questions ruhig, strukturiert und mit Zeitbudget bearbeiten; Drag-and-Drop, Loganalyse, Netzwerkdiagramme und Control-Mapping trainieren | 1 |
| 12.3 | Ports, Protokolle und Crypto Review: Wichtige Ports, sichere Protokolle und Kryptografiebegriffe wiederholen; TLS, SSH, SFTP, IPsec, PKI, Hashing und Signaturen sicher zuordnen | 1 |
| 12.4 | Threat und IR Review: Angriffstypen, Indikatoren, Triage und IR-Lifecycle wiederholen; Szenarien nach Attacke, Impact und nächster Maßnahme lösen | 1 |
| 12.5 | GRC und Architecture Review: Risk, Compliance, Policies, Segmentation, Cloud und Resilience wiederholen; Management- und Designfragen mit Best Practices verbinden | 1 |
| 12.6 | Abschluss-Lab: Gemischtes Security-Szenario mit Phishing, SIEM-Alert, Endpoint, Firewall und Incident-Ticket bearbeiten; Evidence, Containment, Recovery und Lessons Learned dokumentieren | 1 |
| 12.7 | Prüfungsstrategie: 90-Minuten-Exam mit PBQs, Markierungen und Zeitpuffer planen; Fragen nach Schlüsselwörtern, Kontrolltyp, Risiko und nächster bester Aktion zerlegen | 1 |
| 12.8 | Career Roadmap: Security+ als Basis für SOC Analyst, Security Administrator und Cybersecurity Specialist einordnen; Nächste Schritte wie CySA+, PenTest+, Cloud Security oder herstellerspezifische Zertifikate ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Domänen und Zeitbudget (Einheiten 12.1 und 12.2):** Führe `bash abschluss.sh` aus. Lies Schritt 1 und 2. Ergänze die Zuordnung der Themen zu den Bereichen um eigene Stichworte und beschreibe die Zeitplanung.
2. **Ports und Kryptografie (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Nenne die unverschlüsselten Dienste der Tabelle und beschreibe den Ablauf Signatur, Prüfung und Verschlüsselung. Optional (nicht ausgeführt): Wiederhole das an einer eigenen VM im Testnetz.
3. **Abschluss-Lab (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Bewerte die Mail und die Anmeldungen und ordne die sechs Schritte der Reaktion den Phasen zu.
4. **Strategie und Karriere (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Beschreibe, wie Schlüsselwörter die Lesart einer Aufgabe verändern, und nenne die drei Berufsrollen.

#### Kontrollfragen

1. Welche Dienste der Tabelle sind unverschlüsselt?
2. Welche Merkmale hat die Betrugs-Mail?
3. Wie viele Fehlversuche gehen dem Erfolg voraus?
4. Welche Prüfung bestätigt das Abbild?
