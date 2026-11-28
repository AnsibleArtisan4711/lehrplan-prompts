# Lehrplan: Firewall, Netzwerkdesign und DMZ

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Netzwerktechnik (IP-Adressen, Subnetze, TCP/UDP, Routing) und im Umgang mit Linux und der Befehlszeile |
| **Gesamtumfang** | 15 Module, 181,75 UE (zu 45 Minuten; 136,31 Stunden) |
| **Fokus-Technologien** | Firewall-Rollen und Sicherheitsziele, Netzwerkgrundlagen für Firewalling, Regelwerke und Rule Design, DMZ-Konzepte und Perimeterdesign, NAT und Publishing, Zonen, Segmentierung und Zero-Trust-Bezug, VPN und Remote Access, Next-Generation-Funktionen, Services in der DMZ, Cloud- und Container-Modelle, Monitoring und Logging, Hochverfügbarkeit, Change, Compliance und Audit, Praxislabs und Fehlerbilder sowie Automation, Migration, Kosten und Roadmap |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist herstellerneutral und ersetzt weder die Dokumentation eines Firewall-Herstellers noch ein Labor mit echten Geräten. **Es lief keine Hersteller-Firewall:** Die Übungsskripte bauen Zonen, DMZ, NAT, VPN und Hochverfügbarkeit aus Linux-Namensräumen mit nftables, nginx, haproxy, OpenVPN, keepalived und Suricata (als Auswertung von Mitschnitten). Next-Generation-Funktionen im Inline-Betrieb (IPS), IPsec, Zustandsabgleich zwischen Firewalls, Cloud-Plattformen, Kubernetes und Herstellerprodukte (z. B. Palo Alto, Fortinet, Check Point, Cisco, Azure Firewall, AWS) sind **nicht** ausgeführt, sondern als Rechnung oder Modell mit erfundenen Daten beschrieben. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Sicherheitszielbild und Firewall-Rolle | 1 | 14 |
| 2 | Netzwerkgrundlagen für Firewalling | 1 | 17,5 |
| 3 | Regelwerke, Policies und Rule Design | 1 | 17,5 |
| 4 | DMZ-Konzepte und Perimeterdesign | 1 | 8,75 |
| 5 | NAT, Port Forwarding und Publishing | 1 | 12 |
| 6 | Zonen, Segmentierung und Zero-Trust-Bezug | 1 | 8,75 |
| 7 | VPN, Remote Access und Site-to-Site-Kopplung | 1 | 15 |
| 8 | Next-Generation Firewall und Security Services | 1 | 8,75 |
| 9 | Services in der DMZ und Publishing-Patterns | 1 | 8,75 |
| 10 | Cloud, Container und hybride Firewall-Modelle | 2 | 8,75 |
| 11 | Monitoring, Logging und Traffic-Analyse | 1 | 12 |
| 12 | High Availability, Performance und Skalierung | 1 | 13 |
| 13 | Change Management, Compliance und Audit | 1 | 15 |
| 14 | Praxislabs und typische Fehlerbilder | 1 | 8 |
| 15 | Automation, Migration, Kosten und Roadmap | 2 | 14 |
| **Gesamt** | 15 Module | 13 × Priorität 1, 2 × Priorität 2 | **181,75** |

**Priorität 1** (Pflicht) sind die Module 1 bis 9 und 11 bis 14 (zusammen 159 UE). **Priorität 2** (Vertiefung, kann bei Zeitmangel entfallen) sind die Module 10 und 15 (22,75 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Firewall, Netzwerkdesign & DMZ“ (Kopie; Original unverändert) mit 15 Modulen, 181,75 UE. Es wurde **keine externe Quelle** (Normen, RFCs, Herstellerdokumentation, Prüfungsunterlagen) gelesen. Aussagen zu Normen, Herstellern und Cloud-Diensten sind Fachwissen und **nicht bestätigt**; Preise, Kosten und Bewertungen sind erfundene Beispielwerte.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen (die Summe 181,75 UE enthält Viertel-Einheiten, z. B. 8,75 UE). Die Einheitentitel sind im Excel allgemein formuliert; die Aufgaben konkretisieren sie.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben; die Übungen sind für ein Linux-System (Ubuntu 24.04) mit root-Rechten gedacht. Ein Labor mit Hersteller-Firewalls wurde **nicht** aufgebaut.

**Skripte:** Alle Übungsskripte laufen unter Linux als root im Sandkasten `/tmp/fw22` (Netzwerk-Namensräume mit Präfix `fw`, Laborports), starten Hintergrunddienste und räumen am Ende auf.

**Nicht ausgeführt, weil im Container nicht möglich oder nicht installiert:** Inline-IPS über `nfqueue` (Kernelmodul fehlt), IPsec/IKE (strongSwan nicht installiert), Zustandsabgleich zwischen Firewalls (`conntrackd` nicht installiert), WireGuard (Kernel), Cloud-Konten, Kubernetes, Terraform, NetFlow/IPFIX-Export, ein SIEM, Windows- und Herstellerprodukte.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Sicherheitszielbild und Firewall-Rolle

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 14 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den Unterschied zwischen zustandslosem und zustandsorientiertem Filtern an einem ACK-Scan zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende ein Standardverbot aufbauen und Drop gegen Reject unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Defense in Depth mit einer zweiten Ebene am Host nachweisen.
  * Nach Abschluss dieses Moduls kann der Lernende Verkehr nach Nord-Süd und Ost-West einordnen und ein Schutzbedarfsranking rechnen.
* **Voraussetzungen:** Grundkenntnisse in TCP/IP und Linux.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Firewall-Ueberblick: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.2 | Security-Ziele: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.3 | Perimeter und interne Firewalls: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.4 | Stateful vs Stateless: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.5 | Default Deny Prinzip: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.6 | Defense in Depth: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.7 | Einsatzszenarien: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 1.8 | Grundlagen-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1 |
| 1.9 | Netzwerkdesign-Firewall-DMZ-Ueberblick: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 1.10 | Security by Design: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 1.11 | Zonenmodell Grundlagen: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 1.12 | North South und East West Traffic: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 1.13 | Business Anforderungen: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 1.14 | Risiko und Schutzbedarf: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Rolle und Ziele (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Lies Schritt 1 und beschreibe, was ein Router ohne Regeln für den Schutz leistet (nichts). Nenne drei Sicherheitsziele (Vertraulichkeit, Integrität, Verfügbarkeit) und je ein Beispiel, wie eine Firewall dazu beiträgt oder nicht.
2. **Perimeter und Zustand (Einheiten 1.3 und 1.4):** Lies Schritt 2 und 3 und erkläre, warum der ACK-Scan mit Quellport 80 bei der zustandslosen Regel als „unfiltered“ und bei der zustandsorientierten als „filtered“ erscheint. Nenne einen Unterschied zwischen einer Perimeter-Firewall und einer internen Firewall (Fachwissen).
3. **Standardverbot und Tiefenverteidigung (Einheiten 1.5 und 1.6):** Lies Schritt 4 und 5. Erkläre, was `policy drop` bewirkt, und beschreibe, warum die Host-Firewall in Schritt 5 den SSH-Zugriff von außen abfängt, obwohl die Zonenfirewall alles durchlässt.
4. **Einsatz und Fehlersuche (Einheiten 1.7 und 1.8):** Lies Schritt 4 (Drop gegen Reject) und beschreibe, woran man an einem Verbindungsversuch erkennt, ob ein Port zu ist oder gefiltert wird. Nenne zwei Einsatzszenarien (Rechenzentrum, Büronetz) und je eine Anforderung an die Firewall.
5. **Netzdesign und Security by Design (Einheiten 1.9 und 1.10):** Beschreibe in vier Sätzen den Entwurf der Laborzonen (innen, DMZ, außen an einer Firewall) und nenne drei Merkmale von „Security by Design“ (Standardverbot, kleinste Rechte, Trennung), die du in Schritt 1 bis 5 wiederfindest.
6. **Zonen und Verkehrsrichtungen (Einheiten 1.11 und 1.12):** Lies Schritt 6 und ordne die vier Beispielflüsse Nord-Süd oder Ost-West zu. Erkläre, warum die Zuordnung „innen nach DMZ“ eine Festlegung des Entwurfs ist.
7. **Anforderungen und Risiko (Einheiten 1.13 und 1.14):** Lies Schritt 7 und erkläre die Rechnung Risiko = Schaden mal Wahrscheinlichkeit. Formuliere zwei Geschäftsanforderungen (z. B. „Webshop 24/7 erreichbar“) und leite je eine Firewall-Anforderung ab.

#### Kontrollfragen

1. Warum erscheint der ACK-Scan bei der zustandslosen Regel als unfiltered?
2. Was ändert sich beim zustandsorientierten Filtern?
3. Was unterscheidet Drop und Reject für den Client?
4. Warum reicht eine einzelne Firewall-Ebene nicht?

### Modul 2: Netzwerkgrundlagen für Firewalling

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 17,5 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende TCP-Handshake, UDP-Zustand und ICMP-Meldungen im Mitschnitt und in der Zustandstabelle erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Zonen mit Subnetzen planen und Überschneidungen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende eine fehlende Rückroute am Mitschnitt belegen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Prüfkette Route, Ping, Port zur Fehlersuche anwenden.
* **Voraussetzungen:** Modul 1; Subnetzrechnung (CIDR).

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | TCP UDP ICMP: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1,25 |
| 2.2 | IP-Adressierung und Subnetze: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1,25 |
| 2.3 | Ports und Services: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 2.4 | Routing Grundlagen: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 2.5 | NAT Grundlagen: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 2.6 | VLANs und Zonen: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 2.7 | OSI-Modell Bezug: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 2.8 | Netzwerk-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |
| 2.9 | Segmentierung Grundlagen: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1,25 |
| 2.10 | VLAN und Subnetz Bezug: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1,25 |
| 2.11 | Security Zones: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 2.12 | Trust Levels: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 2.13 | User Server Management Guest IoT Zones: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 2.14 | Microsegmentation Bezug: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 2.15 | Routing zwischen Zonen: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 2.16 | Segmentierungs-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Protokolle und Adressierung (Einheiten 2.1 und 2.2):** Führe `bash netzgrundlagen.sh` aus. Lies Schritt 1 und benenne die Flags S, S., ., P., F. im Mitschnitt. Lies Schritt 4 und rechne nach, warum 10.22.30.40 nicht zu 10.22.30.0/27 gehört.
2. **Ports und Routing (Einheiten 2.3 und 2.4):** Lies Schritt 5 und erkläre den Unterschied zwischen 10.22.2.10:80 und 0.0.0.0:80 für eine Firewall-Regel. Lies Schritt 6 und beschreibe, was ein Router für den Rückweg wissen muss.
3. **NAT und Zonen (Einheiten 2.5 und 2.6):** Lies in Schritt 2 den Zustandseintrag für UDP und erkläre, wie eine Firewall bei UDP eine Antwort erkennt (Hinweis: Modul 5 behandelt NAT genauer). Nenne zwei Gründe, getrennte Subnetze je Zone zu verwenden.
4. **OSI-Bezug und Fehlersuche (Einheiten 2.7 und 2.8):** Ordne die Schritte 1 bis 3 den Schichten 2 bis 4 zu. Führe `bash pruefkette.sh fwc 10.22.2.10 80` (aus Schritt 7) gedanklich für die Fälle „Ping geht, Port nicht“ und „Ping geht nicht“ durch und nenne je die wahrscheinliche Ursache.
5. **Segmentierung und Subnetze (Einheiten 2.9 und 2.10):** Lies Schritt 4 und plane für eine Zone „Drucker“ mit 25 Geräten ein passendes Subnetz (kleinstes passendes). Begründe die Wahl.
6. **Sicherheitszonen und Vertrauensstufen (Einheiten 2.11 und 2.12):** Ordne die Zonen User, Server, DMZ, Management, Gast, IoT nach Vertrauen (hoch bis niedrig) und begründe die Reihenfolge.
7. **Zonenarten und Mikrosegmentierung (Einheiten 2.13 und 2.14):** Beschreibe, wie sich die Zonen User, Server, Management, Gast und IoT in der Planung unterscheiden, und erkläre, warum Mikrosegmentierung feiner als Subnetze trennt (Modul 6 zeigt es).
8. **Routing zwischen Zonen und Fehlersuche (Einheiten 2.15 und 2.16):** Lies Schritt 3 (ICMP, Path-MTU) und erkläre, warum das Verwerfen aller ICMP-Meldungen große Übertragungen hängen lässt. Lies Schritt 6 und beschreibe, wie du eine fehlende Rückroute am Mitschnitt erkennst.

#### Kontrollfragen

1. Wie sieht der Drei-Wege-Handshake im Mitschnitt aus?
2. Wie erkennt die Firewall die Antwort auf eine UDP-Anfrage?
3. Warum kann das Verwerfen von ICMP große Übertragungen blockieren?
4. Woran erkennt man eine fehlende Rückroute?

### Modul 3: Regelwerke, Policies und Rule Design

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 17,5 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Regelwerk mit Objektgruppen (Mengen) und sprechenden Namen aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende eine verdeckte Regel an Reihenfolge und Zähler erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende ein Regelwerk als Datei automatisch auf Namen, Any und Verdeckung prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende mit `nft trace` die greifende Regel finden.
* **Voraussetzungen:** Modul 1 und 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Rulebase Aufbau: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1,25 |
| 3.2 | Allow und Deny Regeln: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1,25 |
| 3.3 | Source Destination Service: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1 |
| 3.4 | Rule Ordering: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1 |
| 3.5 | Any-Regeln vermeiden: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1 |
| 3.6 | Objektgruppen: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1 |
| 3.7 | Policy Naming Standards: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1 |
| 3.8 | Rulebase-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |
| 3.9 | Firewall Rolle: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1,25 |
| 3.10 | Packet Filtering: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1,25 |
| 3.11 | Stateful Firewalling: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 3.12 | NGFW Bezug: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 3.13 | Regelreihenfolge: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 3.14 | Default Deny Prinzip: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 3.15 | Least Privilege Regeln: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 3.16 | Firewall-Policy-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Aufbau und Aktionen (Einheiten 3.1 und 3.2):** Führe `bash regelwerke.sh` aus. Lies Schritt 1 und beschreibe den Aufbau einer Regel (Quelle, Ziel, Dienst, Aktion) und die Reihenfolge der Regeln R000 bis R999.
2. **Quelle, Ziel, Dienst und Reihenfolge (Einheiten 3.3 und 3.4):** Lies Schritt 2 und erkläre, warum R020 keine Treffer hat. Schreibe die Regeln in der richtigen Reihenfolge auf.
3. **Any-Regeln und Objektgruppen (Einheiten 3.5 und 3.6):** Lies Schritt 3 und nenne die Befunde zu R040. Erkläre, warum Mengen (Sets) wie `net_user` Fehler gegenüber Einzelregeln vermeiden.
4. **Benennung und Fehlersuche (Einheiten 3.7 und 3.8):** Formuliere ein Namensschema für Regeln (z. B. R010 quelle-zu-ziel-dienst) und wende es auf drei Regeln an. Lies Schritt 5 und beschreibe, wie `nft trace` die greifende Regel zeigt.
5. **Firewall-Rolle und Paketfilter (Einheiten 3.9 und 3.10):** Lies Schritt 6 (Tabelle) und beschreibe, was ein Paketfilter von einer zustandsorientierten Firewall unterscheidet (Modul 1, Schritt 2 und 3).
6. **Zustand und NGFW (Einheiten 3.11 und 3.12):** Beschreibe, welche zusätzlichen Informationen eine NGFW für eine Regel nutzt (Modul 8). Nenne zwei Beispiele, in denen eine reine Port-Regel nicht reicht.
7. **Standardverbot und Reihenfolge (Einheiten 3.13 und 3.14):** Erkläre an Schritt 1 und 2, warum `counter drop` am Ende steht, und ordne die Regeln R000, R001, R010, R020, R999 nach dem Prinzip „spezifisch vor allgemein“.
8. **Least Privilege und Policy-Troubleshooting (Einheiten 3.15 und 3.16):** Lies Schritt 4 (Zähler) und nenne zwei Regeln ohne Treffer. Beschreibe in drei Schritten, wie du eine Regel mit 0 Treffern sicher entfernst.

#### Kontrollfragen

1. Wozu dienen Objektgruppen (Sets)?
2. Warum hat R020 in Schritt 2 keine Treffer?
3. Welche Befunde meldet die Prüfung für R040 und R050?
4. Wie findest du die greifende Regel?
5. Was zeigen Zähler bei der Regelbereinigung?

### Modul 4: DMZ-Konzepte und Perimeterdesign

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8,75 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende eine Single-Firewall-DMZ mit drei Schenkeln aufbauen und die Zugriffsmatrix prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende zeigen, dass ein übernommener DMZ-Server das interne Netz nicht erreicht.
  * Nach Abschluss dieses Moduls kann der Lernende eine Dual-Firewall-DMZ aufbauen und mit der Single-Variante vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende einen Reverse Proxy, ein Mail-Gateway und einen Jump Host als DMZ-Dienste einordnen.
* **Voraussetzungen:** Modul 1 bis 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | DMZ Grundlagen: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1,25 |
| 4.2 | Single Firewall DMZ: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1,25 |
| 4.3 | Dual Firewall DMZ: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 4.4 | Reverse Proxy Bezug: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 4.5 | Web Server in DMZ: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 4.6 | Mail Gateway DMZ: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 4.7 | Jump Host Bastion Bezug: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 4.8 | DMZ-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **DMZ-Grundlagen und Single-Firewall-DMZ (Einheiten 4.1 und 4.2):** Führe `bash dmz.sh` aus. Lies Schritt 1 und beschreibe die drei Schenkel (innen, DMZ, außen) und die Zugriffsmatrix. Nenne drei Dienste, die in eine DMZ gehören, und einen, der nicht hineingehört.
2. **Dual-Firewall-DMZ und Reverse Proxy (Einheiten 4.3 und 4.4):** Lies Schritt 3 und vergleiche Single- und Dual-Firewall-DMZ (Kosten, Schutz, Aufwand). Lies Schritt 4 und erkläre, welche Adresse der Client sieht und welche das Backend im Zugriffsprotokoll.
3. **Webserver und Mail-Gateway (Einheiten 4.5 und 4.6):** Lies Schritt 2 (übernommener DMZ-Server) und erkläre, warum der Zähler `dmz nach innen` steigt, aber nichts durchkommt. Lies Schritt 5 und beschreibe, warum der Relay-Versuch an eine fremde Domäne abgewiesen wird.
4. **Jump Host und Fehlersuche (Einheiten 4.7 und 4.8):** Lies Schritt 6 und beschreibe, wie der Zugang nur über den Sprungrechner erzwungen wird. Lies Schritt 7 und nenne die Reihenfolge, in der du Zähler zur Fehlersuche liest.

#### Kontrollfragen

1. Warum liegt der Webserver in einer DMZ und nicht im internen Netz?
2. Was bringt die zweite Firewall bei der Dual-Variante?
3. Welchen Vorteil hat ein Reverse Proxy?
4. Warum nimmt das Mail-Gateway nur Post für die eigene Domäne an?
5. Wozu ein Jump Host?

### Modul 5: NAT, Port Forwarding und Publishing

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 12 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Source NAT (Masquerade), PAT und Destination NAT mit Zuordnung in conntrack nachweisen.
  * Nach Abschluss dieses Moduls kann der Lernende 1-zu-1-NAT und Hairpin NAT einrichten und die Wirkung prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende asymmetrisches Routing am hängenden Verbindungsaufbau erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Routen und Standardroute im Sicherheitsdesign bewerten.
* **Voraussetzungen:** Modul 1 bis 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Source NAT: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1,25 |
| 5.2 | Destination NAT: Firewall-Regeln nach Least Privilege und klarer Struktur entwerfen; Rule Ordering, Objektgruppen, Naming und Vermeidung von Any-Regeln für auditierbaren Betrieb nutzen | 1,25 |
| 5.3 | PAT und Masquerading: NAT-Varianten und Portweiterleitungen fachlich unterscheiden; Service-Publishing, PAT, DNAT/SNAT und Sonderfälle wie Hairpin NAT sicher bewerten | 1 |
| 5.4 | Port Forwarding: NAT-Varianten und Portweiterleitungen fachlich unterscheiden; Service-Publishing, PAT, DNAT/SNAT und Sonderfälle wie Hairpin NAT sicher bewerten | 1 |
| 5.5 | 1 zu 1 NAT: NAT-Varianten und Portweiterleitungen fachlich unterscheiden; Service-Publishing, PAT, DNAT/SNAT und Sonderfälle wie Hairpin NAT sicher bewerten | 1 |
| 5.6 | Hairpin NAT Bezug: NAT-Varianten und Portweiterleitungen fachlich unterscheiden; Service-Publishing, PAT, DNAT/SNAT und Sonderfälle wie Hairpin NAT sicher bewerten | 1 |
| 5.7 | Publishing von Services: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 5.8 | NAT-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |
| 5.9 | Routing im Sicherheitsdesign: Routing- und NAT-Designs für kontrollierte Zugriffspfade planen; Source/Destination NAT, Port Forwarding, Hairpin NAT, asymmetrisches Routing und statische/default Routen für Fehlerfreiheit bewerten | 1,25 |
| 5.10 | Asymmetrisches Routing: Routing- und NAT-Designs für kontrollierte Zugriffspfade planen; Source/Destination NAT, Port Forwarding, Hairpin NAT, asymmetrisches Routing und statische/default Routen für Fehlerfreiheit bewerten | 1 |
| 5.11 | Default Routes und Static Routes: Routing- und NAT-Designs für kontrollierte Zugriffspfade planen; Source/Destination NAT, Port Forwarding, Hairpin NAT, asymmetrisches Routing und statische/default Routen für Fehlerfreiheit bewerten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Source NAT (Einheiten 5.1 und 5.2):** Führe `bash nat.sh` aus. Lies Schritt 1 und 2 und erkläre, warum die Antwort ohne NAT nicht zurückkommt und welche Adresse der Server nach dem Masquerade sieht.
2. **Destination NAT und PAT (Einheiten 5.3 und 5.4):** Lies Schritt 3 und beschreibe, wie die Quellports mehrere Clients unterscheiden. Lies Schritt 4 und erkläre, warum DNAT allein nicht reicht, sondern eine Filterregel nötig ist.
3. **Port Forwarding und 1-zu-1-NAT (Einheiten 5.5 und 5.6):** Beschreibe den Unterschied zwischen Port Forwarding (Schritt 4) und 1-zu-1-NAT (Schritt 5). Erkläre, warum die Regel für das SNAT vor dem Masquerade stehen muss.
4. **Hairpin und Publishing (Einheiten 5.7 und 5.8):** Lies Schritt 6 und beschreibe, wann ein Client im selben Netz wie der Server die öffentliche Adresse nicht erreicht und was die Abhilfe ist. Welche Adresse sieht der Server dann?
5. **Routing und Asymmetrie (Einheiten 5.9 und 5.10):** Lies Schritt 7 und beschreibe, woran man asymmetrisches Routing im Verbindungszustand erkennt (SYN_SENT) und wie die symmetrische Route das Problem löst. Lies Schritt 8 und nenne zwei Risiken einer Standardroute zum falschen Ziel.
6. **NAT-Fehlersuche (Einheiten 5.10 und 5.11):** Fasse die Fehlersuche in einer Prüfliste zusammen: Zuordnung in conntrack, Filterregel, Rückweg, Adresse im Protokoll des Servers.

#### Kontrollfragen

1. Warum kommt die Antwort ohne NAT nicht zurück?
2. Wie unterscheidet PAT mehrere Clients?
3. Wozu braucht DNAT eine Filterregel?
4. Wann ist Hairpin NAT nötig?
5. Woran erkennt man asymmetrisches Routing?

### Modul 6: Zonen, Segmentierung und Zero-Trust-Bezug

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8,75 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Zonenmodell als Matrix schreiben und daraus Firewall-Regeln erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende eine zu breite Regel mit der Prüfung finden.
  * Nach Abschluss dieses Moduls kann der Lernende Ost-West-Verkehr innerhalb einer Zone mit einem Bridge-Filter begrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Zero-Trust-Entscheidung als Modell nachvollziehen und Adressen gegen Zonen prüfen.
* **Voraussetzungen:** Modul 1 bis 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Zonenkonzepte: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1,25 |
| 6.2 | DMZ Design: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1,25 |
| 6.3 | Interne Segmentierung: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1 |
| 6.4 | Mikrosegmentierung Bezug: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1 |
| 6.5 | East-West Traffic: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1 |
| 6.6 | Zero Trust Bezug: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1 |
| 6.7 | Jump Hosts und Bastionen: Zonenmodelle und Segmentierung für reduzierte Angriffsflächen planen; DMZ, East-West-Kontrollen, Zero-Trust-Bezug und administrative Sprungpunkte praxisnah einordnen | 1 |
| 6.8 | Segmentierungs-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Zonenkonzepte und DMZ-Design (Einheiten 6.1 und 6.2):** Führe `bash zonen.sh` aus. Lies Schritt 1 (Matrix) und erkläre, warum die Matrix die Vorgabe und nicht die Konfiguration ist. Beschreibe die Rolle der DMZ in dieser Matrix.
2. **Segmentierung und Mikrosegmentierung (Einheiten 6.3 und 6.4):** Lies Schritt 2 und 3: Wie erzeugt `erzeuge.py` die Regeln und wie meldet `pruefen.sh` die zu breite Regel? Lies Schritt 5 und beschreibe, was Mikrosegmentierung gegenüber Subnetzen leistet.
3. **Ost-West-Verkehr und Zero Trust (Einheiten 6.5 und 6.6):** Lies Schritt 4 und erkläre, warum zwei Clients im selben Netz sich ohne Filter sehen. Lies Schritt 6 und nenne drei Merkmale, die ein Zero-Trust-Modell zusätzlich zur Zone prüft.
4. **Jump Hosts und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 7 und beschreibe, wie du eine falsch verdrahtete Zone an Adresse und Zone erkennst. Ordne den Jump Host in die Matrix ein.

#### Kontrollfragen

1. Was ist der Vorteil einer Matrix als Quelle?
2. Was meldet die Prüfung bei der zu breiten Regel?
3. Warum helfen Subnetze allein nicht gegen Ost-West-Verkehr?
4. Was unterscheidet Zero Trust von Zonenvertrauen?

### Modul 7: VPN, Remote Access und Site-to-Site-Kopplung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 15 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende eine eigene Zertifizierungsstelle und Zertifikate für Server und Clients erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende Remote-Access-VPN mit Split Tunnel und Full Tunnel aufbauen und die Routen vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Standortkopplung (Site-to-Site) mit `iroute` aufbauen und Filterregeln auf dem Tunnel setzen.
  * Nach Abschluss dieses Moduls kann der Lernende MFA (TOTP) und IPsec/IKE als Modell nachvollziehen und einen VPN-Fehler am Protokoll finden.
* **Voraussetzungen:** Modul 1 bis 6; Grundlagen Zertifikate (CA, Server, Client).

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | IPsec Grundlagen: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1,25 |
| 7.2 | SSL VPN Bezug: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1,25 |
| 7.3 | Remote Access VPN: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1 |
| 7.4 | Site-to-Site VPN: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1 |
| 7.5 | IKE und Phase Konzepte: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1 |
| 7.6 | Split Tunnel vs Full Tunnel: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1 |
| 7.7 | VPN MFA Bezug: VPN-Arten und Kopplungsszenarien fachlich sicher unterscheiden; Remote Access, Site-to-Site, Tunnelkonzepte und MFA-Anforderungen betriebssicher planen | 1 |
| 7.8 | VPN-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |
| 7.9 | Admin Zugriffsmodell: Sichere Remote- und Administrationszugriffe entwerfen; Remote-Access-/Site-to-Site-VPN, Admin-Pfade, Jump Server, Management-Netze, MFA und Zero-Trust-Bezug für sicheren Betrieb nutzen | 1 |
| 7.10 | Jump Server Konzept: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 7.11 | Management Netzwerk: Sichere Remote- und Administrationszugriffe entwerfen; Remote-Access-/Site-to-Site-VPN, Admin-Pfade, Jump Server, Management-Netze, MFA und Zero-Trust-Bezug für sicheren Betrieb nutzen | 1 |
| 7.12 | MFA Bezug: Sichere Remote- und Administrationszugriffe entwerfen; Remote-Access-/Site-to-Site-VPN, Admin-Pfade, Jump Server, Management-Netze, MFA und Zero-Trust-Bezug für sicheren Betrieb nutzen | 1 |
| 7.13 | Zero Trust Bezug: Segmentierung mit VLANs, Subnetzen und Sicherheitszonen strukturiert planen; Trust Levels, Benutzer-, Server-, Management-, Guest- und IoT-Zonen sowie Routing zwischen Zonen sicher bewerten | 1 |
| 7.14 | Remote-Access-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **IPsec-Grundlagen und SSL-VPN (Einheiten 7.1 und 7.2):** Führe `bash vpn.sh` aus. Lies Schritt 1 (Zertifikate) und Schritt 7 (IPsec/IKE als Modell). Nenne zwei Unterschiede zwischen IPsec und einem SSL-VPN wie OpenVPN (Fachwissen).
2. **Remote Access und Site-to-Site (Einheiten 7.3 und 7.4):** Lies Schritt 2 und beschreibe, welche Route der Client erhält. Lies Schritt 4 und erkläre die Aufgabe von `iroute` und `push route` in der Standortkopplung.
3. **IKE-Phasen und Tunnelarten (Einheiten 7.5 und 7.6):** Lies Schritt 7 (Vorschlagsabgleich) und erkläre, warum beide Seiten einen gemeinsamen Vorschlag brauchen. Lies Schritt 3 und vergleiche Split und Full Tunnel.
4. **VPN-MFA und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 6 (TOTP-Testwert 94287082 aus RFC 6238) und beschreibe, was MFA zusätzlich zum Zertifikat bringt. Lies Schritt 8 und nenne die Fehlermeldung, wenn UDP 1194 gesperrt ist.
5. **Admin-Zugriff und Jump Server (Einheiten 7.9 und 7.10):** Beschreibe ein Zugriffsmodell für Administratoren: Wege, Zonen, Jump Server (Modul 4, Schritt 6) und Protokollierung.
6. **Management-Netz und MFA (Einheiten 7.11 und 7.12):** Erkläre, warum das Management-Netz eigene Zone und eigene Regeln braucht, und beschreibe, an welcher Stelle MFA zu verlangen ist.
7. **Zero Trust und Fehlersuche im Zugriff (Einheiten 7.13 und 7.14):** Ordne Remote Access in ein Zero-Trust-Modell ein (Modul 6, Schritt 6) und lege eine Prüfreihenfolge fest: Zertifikat, Port, Route, Filter.

#### Kontrollfragen

1. Wozu dient `push route` und wozu `iroute`?
2. Was ändert sich beim Full Tunnel?
3. Was sieht ein Mitschnitt außerhalb des Tunnels?
4. Wozu das Einmalpasswort?
5. Wie erkennt man einen gesperrten VPN-Port?

### Modul 8: Next-Generation Firewall und Security Services

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8,75 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Anwendungen am Inhalt und nicht an der Portnummer erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Meldungen von Regeln lesen und Fehlalarme anpassen.
  * Nach Abschluss dieses Moduls kann der Lernende IPS als Modell (Aktion drop) und Hash-Listen als Schadsoftware-Schutz nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende TLS-Inspektion und User-ID als Modelle einordnen.
* **Voraussetzungen:** Modul 1 bis 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | NGFW Grundlagen: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1,25 |
| 8.2 | Application Control: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1,25 |
| 8.3 | IDS und IPS: Netzwerkgrundlagen für Firewall-Regeln sicher anwenden; Protokolle, Ports, Subnetze, Routing, NAT und Zonen für Fehlersuche und Planung verstehen | 1 |
| 8.4 | URL Filtering: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1 |
| 8.5 | Malware Protection: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1 |
| 8.6 | TLS Inspection Bezug: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1 |
| 8.7 | User-ID Bezug: Next-Generation-Firewall-Funktionen und deren Betriebsnutzen bewerten; App Control, IDS/IPS, URL Filtering, TLS Inspection und User-Bezug kontrolliert einsetzen | 1 |
| 8.8 | NGFW-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **NGFW-Grundlagen und Application Control (Einheiten 8.1 und 8.2):** Führe `bash ngfw.sh` aus. Lies Schritt 1 und 2 und erkläre, wie Suricata SSH auf Port 2222 erkennt, obwohl der Port nicht der Standardport ist.
2. **IDS, IPS und URL-Filter (Einheiten 8.3 und 8.4):** Lies Schritt 3 (sechs Regeln) und 4 (IPS als Modell). Erkläre den Unterschied zwischen Alarm (IDS) und Verwerfen (IPS) und warum IPS im Datenweg liegen muss.
3. **Malware-Schutz und TLS-Inspektion (Einheiten 8.5 und 8.6):** Lies Schritt 5 und beschreibe, warum eine Hash-Liste nur bekannte Dateien findet. Lies Schritt 6 und erkläre, warum der Client ohne die eigene CA einen Fehler meldet (curl 60) und mit ihr nicht.
4. **User-ID und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 7 und beschreibe, wie Adressen Benutzern zugeordnet werden. Lies Schritt 8 und beschreibe, wie du einen Fehlalarm erkennst und eine Regel einschränkst.

#### Kontrollfragen

1. Wie erkennt eine NGFW eine Anwendung?
2. Was ist der Unterschied zwischen IDS und IPS?
3. Warum findet eine Hash-Liste neue Schadsoftware nicht?
4. Wozu braucht TLS-Inspektion eine eigene CA?
5. Wie geht man mit Fehlalarmen um?

### Modul 9: Services in der DMZ und Publishing-Patterns

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8,75 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Web- und API-Dienste hinter einem Reverse Proxy mit TLS veröffentlichen.
  * Nach Abschluss dieses Moduls kann der Lernende Authentifizierung und Rate Limit am Proxy prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Split DNS mit zwei Sichten betreiben.
  * Nach Abschluss dieses Moduls kann der Lernende einfache Musterfilter, Lastverteilung mit Gesundheitsprüfung und Fehlerbilder 502 und 504 unterscheiden.
* **Voraussetzungen:** Modul 4 und 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Web Publishing: Dienste in der DMZ sicher veröffentlichen und Backend-Zugriffe kontrollieren; Web-/API-Publishing, DNS, Mail Relay, Reverse Proxy, WAF, Load Balancer und Backend-Pfade für produktive Services bewerten | 1,25 |
| 9.2 | API Publishing: Dienste in der DMZ sicher veröffentlichen und Backend-Zugriffe kontrollieren; Web-/API-Publishing, DNS, Mail Relay, Reverse Proxy, WAF, Load Balancer und Backend-Pfade für produktive Services bewerten | 1,25 |
| 9.3 | DNS in DMZ Bezug: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 9.4 | Mail Relay: Dienste in der DMZ sicher veröffentlichen und Backend-Zugriffe kontrollieren; Web-/API-Publishing, DNS, Mail Relay, Reverse Proxy, WAF, Load Balancer und Backend-Pfade für produktive Services bewerten | 1 |
| 9.5 | Reverse Proxy und WAF: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 9.6 | Load Balancer Bezug: Dienste in der DMZ sicher veröffentlichen und Backend-Zugriffe kontrollieren; Web-/API-Publishing, DNS, Mail Relay, Reverse Proxy, WAF, Load Balancer und Backend-Pfade für produktive Services bewerten | 1 |
| 9.7 | Backend Zugriffspfade: Dienste in der DMZ sicher veröffentlichen und Backend-Zugriffe kontrollieren; Web-/API-Publishing, DNS, Mail Relay, Reverse Proxy, WAF, Load Balancer und Backend-Pfade für produktive Services bewerten | 1 |
| 9.8 | Publishing-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Web und API Publishing (Einheiten 9.1 und 9.2):** Führe `bash publishing.sh` aus. Lies Schritt 1 und beschreibe, welche Aufgaben nginx übernimmt (TLS, Weitergabe). Lies Schritt 2 und nenne die Statuscodes für fehlendes Token (401) und zu viele Anfragen (429).
2. **DNS und Mail-Bezug (Einheiten 9.3 und 9.4):** Lies Schritt 3 und beschreibe, was Split DNS löst (Hairpin aus Modul 5 vermeiden). Erkläre, warum ein Mail-Relay in der DMZ nur die eigenen Domänen annimmt (Modul 4, Schritt 5).
3. **WAF-Idee und Lastverteilung (Einheiten 9.5 und 9.6):** Lies Schritt 4 und erkläre, warum ein Musterfilter einen Pfad mit `../` blockiert, aber keine vollständige WAF ist. Lies Schritt 5 und beschreibe die Wirkung der Gesundheitsprüfung.
4. **Zugriffspfade und Fehlersuche (Einheiten 9.7 und 9.8):** Lies Schritt 6 (Matrix 5 von 5 Pfaden) und Schritt 7. Erkläre, woran man 502 und 504 unterscheidet und wo du jeweils suchst.

#### Kontrollfragen

1. Wofür steht 401 und wofür 429?
2. Was bringt Split DNS?
3. Warum ersetzt ein Musterfilter keine WAF?
4. Was macht die Gesundheitsprüfung beim Load Balancer?
5. 502 oder 504?

### Modul 10: Cloud, Container und hybride Firewall-Modelle

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8,75 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Security Groups als Regelwerk je Instanz verstehen und aus einer Beschreibung erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende offenen Ausgang als Risiko erkennen und einschränken.
  * Nach Abschluss dieses Moduls kann der Lernende eine Netzwerkrichtlinie nach Kubernetes-Vorbild mit Labels als Modell prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Hybridanbindungen auf überlappende Adressräume prüfen und eine Prüfreihenfolge für Cloud-Fehlersuche anwenden.
* **Voraussetzungen:** Modul 1 bis 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Cloud Security Groups: Firewall- und Netzwerkpolicy-Konzepte in Cloud- und Containerumgebungen anwenden; Security Groups, Kubernetes Network Policies und hybride Konnektivität praxisnah bewerten | 1,25 |
| 10.2 | Azure Firewall Bezug: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1,25 |
| 10.3 | AWS Security Groups Bezug: Firewall- und Netzwerkpolicy-Konzepte in Cloud- und Containerumgebungen anwenden; Security Groups, Kubernetes Network Policies und hybride Konnektivität praxisnah bewerten | 1 |
| 10.4 | Network Security Policies: Firewall- und Netzwerkpolicy-Konzepte in Cloud- und Containerumgebungen anwenden; Security Groups, Kubernetes Network Policies und hybride Konnektivität praxisnah bewerten | 1 |
| 10.5 | Kubernetes Network Policies: Firewall- und Netzwerkpolicy-Konzepte in Cloud- und Containerumgebungen anwenden; Security Groups, Kubernetes Network Policies und hybride Konnektivität praxisnah bewerten | 1 |
| 10.6 | Container Firewalls: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 10.7 | Hybrid Connectivity: Firewall- und Netzwerkpolicy-Konzepte in Cloud- und Containerumgebungen anwenden; Security Groups, Kubernetes Network Policies und hybride Konnektivität praxisnah bewerten | 1 |
| 10.8 | Cloud-Firewall-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Security Groups und Azure Firewall (Einheiten 10.1 und 10.2):** Führe `bash cloud.sh` aus. Lies Schritt 1 und beschreibe, warum eine Security Group „zustandsorientiert“ ist (Antworten automatisch erlaubt). Lies Schritt 5 (Produktvergleich) und nenne einen Unterschied zwischen Netzwerksicherheitsgruppe und zentraler Cloud-Firewall (Fachwissen).
2. **AWS Security Groups und Netzwerkrichtlinien (Einheiten 10.3 und 10.4):** Lies Schritt 1 (Matrix 6 von 6) und erkläre, warum es in Security Groups keine Verbotsregeln gibt. Vergleiche mit der Netzwerkrichtlinie aus Schritt 4.
3. **Kubernetes und Container-Firewalls (Einheiten 10.5 und 10.6):** Lies Schritt 4 und beschreibe, wie Pods über Labels statt Adressen ausgewählt werden und warum das bei kurzlebigen Containern nötig ist.
4. **Hybrid und Fehlersuche (Einheiten 10.7 und 10.8):** Lies Schritt 2 und 3 (Ausgang offen, dann eingeschränkt), Schritt 6 (Überlappung der Adressräume) und Schritt 7 (Prüfreihenfolge). Beschreibe, warum überlappende Netze eine Kopplung verhindern.

#### Kontrollfragen

1. Warum antworten Security Groups automatisch?
2. Welches Risiko hat ein offener Ausgang?
3. Wie wählt eine Kubernetes-Netzwerkrichtlinie Ziele?
4. Was verhindert eine Hybridkopplung?
5. In welcher Reihenfolge prüft man Cloud-Verbindungen?

### Modul 11: Monitoring, Logging und Traffic-Analyse

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 12 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende verworfene Pakete protokollieren und zu einer Tabelle auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Traffic-Log aus conntrack mit Zählern lesen und eine Sitzungstabelle auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Threat-Log mit Suricata erzeugen und Mitschnitte gezielt filtern.
  * Nach Abschluss dieses Moduls kann der Lernende Aufbewahrung rechnen, einen Portscan korrelieren und eine Alarmregel mit Schwelle bauen.
* **Voraussetzungen:** Modul 1 bis 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Firewall Logging: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 11.2 | Traffic Logs: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.3 | Threat Logs: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.4 | Session Tabellen: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.5 | Packet Capture: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.6 | Log Retention: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.7 | SIEM Integration: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 11.8 | Logging-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1 |
| 11.9 | Threat Logs Bezug: Security Operations für Firewall und DMZ operationalisieren; Firewall-/Traffic-/Threat-Logs, Syslog, SIEM, NetFlow/IPFIX, Dashboards und Alerting-Regeln für Betrieb und Incident Response nutzen | 1 |
| 11.10 | NetFlow IPFIX Bezug: Security Operations für Firewall und DMZ operationalisieren; Firewall-/Traffic-/Threat-Logs, Syslog, SIEM, NetFlow/IPFIX, Dashboards und Alerting-Regeln für Betrieb und Incident Response nutzen | 1 |
| 11.11 | Monitoring Dashboards: Security Operations für Firewall und DMZ operationalisieren; Firewall-/Traffic-/Threat-Logs, Syslog, SIEM, NetFlow/IPFIX, Dashboards und Alerting-Regeln für Betrieb und Incident Response nutzen | 1 |
| 11.12 | Alerting Regeln: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Firewall- und Traffic-Logging (Einheiten 11.1 und 11.2):** Führe `bash logging.sh` aus. Lies Schritt 1 und beschreibe die Tabelle der verworfenen Pakete (11 SYN). Lies Schritt 2 und erkläre die Zähler (Pakete, Bytes) im Traffic-Log.
2. **Threat Logs und Sitzungstabellen (Einheiten 11.3 und 11.4):** Lies Schritt 3 und nenne, welche Felder ein Threat-Log-Eintrag enthält. Lies Schritt 4 und beschreibe die Zustände der Sitzungstabelle.
3. **Packet Capture und Aufbewahrung (Einheiten 11.5 und 11.6):** Lies Schritt 5 und erkläre, warum Filter beim Aufnehmen die Datei klein halten. Rechne Schritt 6 mit deinen eigenen Zahlen nach (Ereignisse pro Sekunde, Byte je Ereignis, Tage).
4. **SIEM und Fehlersuche (Einheiten 11.7 und 11.8):** Lies Schritt 7 (30 Ziele, ALARM) und beschreibe, wie die Korrelation einen Portscan erkennt. Lies Schritt 10 und nenne die Prüfreihenfolge, wenn nichts im Protokoll erscheint.
5. **Threat Logs Bezug und Flussdaten (Einheiten 11.9 und 11.10):** Lies Schritt 8 (Flusstabelle als Modell, Top-Talker) und erkläre den Unterschied zwischen Flussdaten und Mitschnitt. NetFlow/IPFIX selbst wurde nicht ausgeführt.
6. **Dashboards und Alarmregeln (Einheiten 11.11 und 11.12):** Lies Schritt 9 und beschreibe, wie eine Alarmregel Schwelle, Zeitfenster und Entprellen kombiniert. Nenne zwei Kennzahlen für ein Dashboard.

#### Kontrollfragen

1. Wozu protokolliert man verworfene Pakete?
2. Was zeigen die Zähler im Traffic-Log?
3. Wie erkennt die Korrelation einen Portscan?
4. Warum gibt es eine Entprellung bei Alarmen?
5. Was prüft man, wenn nichts im Protokoll steht?

### Modul 12: High Availability, Performance und Skalierung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 13 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Active/Passive-Paar mit virtuellen Adressen und Synchronisationsgruppe aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende den Ausfall im laufenden Betrieb messen und den Verlust des Verbindungszustands zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende Split Brain und asymmetrische Pfade bei Active/Active erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Sitzungsgrenzen, Kapazität und Zugangsausfall (Dual Homing) rechnen und testen.
* **Voraussetzungen:** Modul 1 bis 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | HA Konzepte: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1,25 |
| 12.2 | Active Passive: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1,25 |
| 12.3 | Active Active Bezug: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1 |
| 12.4 | State Synchronization: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1 |
| 12.5 | Failover Tests: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1 |
| 12.6 | Throughput und Sessions: Firewall-Logs, Sessions und Traffic-Flüsse kontinuierlich analysieren; Packet Captures, Log Retention und SIEM-Anbindung für Security und Betrieb einsetzen | 1 |
| 12.7 | Sizing und Capacity Planning: Firewall-Hochverfügbarkeit und Skalierung betriebssicher planen; State Synchronization, Failover-Tests, Throughput und Session-Kapazität belastbar bewerten | 1 |
| 12.8 | HA-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1,25 |
| 12.9 | Firewall HA Cluster: Firewall- und DMZ-Designs hochverfügbar und skalierbar auslegen; HA-Cluster, Active/Passive, Active/Active-Bezug, State Synchronisation, redundante Internetanbindung, Dual Homing und Load Balancing planen | 1,25 |
| 12.10 | Redundante Internetanbindung: Firewall- und DMZ-Designs hochverfügbar und skalierbar auslegen; HA-Cluster, Active/Passive, Active/Active-Bezug, State Synchronisation, redundante Internetanbindung, Dual Homing und Load Balancing planen | 1 |
| 12.11 | Dual Homing: Firewall- und DMZ-Designs hochverfügbar und skalierbar auslegen; HA-Cluster, Active/Passive, Active/Active-Bezug, State Synchronisation, redundante Internetanbindung, Dual Homing und Load Balancing planen | 1 |
| 12.12 | Load Balancing: Firewall- und DMZ-Designs hochverfügbar und skalierbar auslegen; HA-Cluster, Active/Passive, Active/Active-Bezug, State Synchronisation, redundante Internetanbindung, Dual Homing und Load Balancing planen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **HA-Konzepte und Active/Passive (Einheiten 12.1 und 12.2):** Führe `bash ha.sh` aus (das Skript dauert einige Minuten). Lies Schritt 1 und erkläre, warum LAN- und SRV-Adresse in einer Synchronisationsgruppe gemeinsam wechseln müssen.
2. **Active/Active und State-Synchronisation (Einheiten 12.3 und 12.4):** Lies Schritt 5 (asymmetrische Pfade, ein Teil der neuen Verbindungen scheitert) und Schritt 3 (strenge Prüfung ohne Abgleich). Erkläre, welche Rolle der Zustandsabgleich spielt. `conntrackd` war nicht installiert und wurde nicht ausgeführt.
3. **Failover-Tests und Durchsatz (Einheiten 12.5 und 12.6):** Lies Schritt 2 (größte Lücke zwischen zwei Werten) und Schritt 6 (Durchsatz mit wenigen und mit vielen Regeln). Die Zahlen sind eine Messung im Container und kein Maßstab für echte Geräte.
4. **Sizing und HA-Fehlersuche (Einheiten 12.7 und 12.8):** Rechne Schritt 8 mit anderen Zahlen nach (Nutzer, Sitzungen je Nutzer, Reserve). Lies Schritt 7 und beschreibe, warum eine Sitzungsgrenze die Tabelle schützt. Nenne in Schritt 10 vier Prüfpunkte für die HA-Fehlersuche.
5. **Firewall-HA-Cluster und redundante Internetanbindung (Einheiten 12.9 und 12.10):** Lies Schritt 4 (Split Brain) und beschreibe drei Gegenmittel. Lies Schritt 9 und beschreibe, warum die Metrik der Routen die Reihenfolge der Zugänge bestimmt und was die Route nicht erkennt (Störung hinter dem Nachbarn).
6. **Dual Homing und Lastverteilung (Einheiten 12.11 und 12.12):** Erkläre, was bei zwei Internetzugängen mit NAT zu beachten ist (die Quelladresse muss zum Zugang passen) und beschreibe, wie Lastverteilung über beide Zugänge die Pfade asymmetrisch machen kann.

#### Kontrollfragen

1. Wozu dient die Synchronisationsgruppe?
2. Warum reißt eine Verbindung bei strenger Prüfung ohne Abgleich ab?
3. Was ist Split Brain?
4. Was begrenzt `ct count`?
5. Was erkennt die Zugangsumschaltung per Route nicht?

### Modul 13: Change Management, Compliance und Audit

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 15 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende einen Änderungsantrag als Datei formal prüfen (Pflichtfelder, Vier-Augen-Prinzip, Befristung).
  * Nach Abschluss dieses Moduls kann der Lernende ein Regelwerk mit Beschreibung, Zähler und Ablaufdatum reviewen und eine Rezertifizierungsliste erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Bereinigung mit Gegenprobe durchführen.
  * Nach Abschluss dieses Moduls kann der Lernende Anforderungen Nachweisen zuordnen, Nachweise mit Prüfsummen sichern und eine Härtungs-Baseline prüfen.
* **Voraussetzungen:** Modul 3 und 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 13.1 | Change Prozess: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.2 | Rule Review: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.3 | Rezertifizierung: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.4 | Compliance Anforderungen: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.5 | Audit Evidence: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.6 | Shadowed Rules: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.7 | Policy Cleanup: Firewall-Aenderungen kontrolliert und nachvollziehbar steuern; Rule Reviews, Rezertifizierung, Shadowed Rules und Policy Cleanup für Compliance nutzen | 1 |
| 13.8 | Compliance-Troubleshooting: Fehlerbilder anhand Regelwerk, Logs, Sessions, Routing, NAT, DNS, Zertifikaten und Packet Captures eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb und Applikationsverantwortliche ableiten | 1 |
| 13.9 | Firewall Hardening: Firewall- und DMZ-Governance nachhaltig etablieren; Hardening, Rule Reviews, Rezertifizierung, Change Management, Compliance, Security Baselines und Audit-Nachweise für sicheren Betrieb definieren | 1 |
| 13.10 | Rule Review Prozess: Firewall- und DMZ-Governance nachhaltig etablieren; Hardening, Rule Reviews, Rezertifizierung, Change Management, Compliance, Security Baselines und Audit-Nachweise für sicheren Betrieb definieren | 1 |
| 13.11 | Change Management: Sichere Remote- und Administrationszugriffe entwerfen; Remote-Access-/Site-to-Site-VPN, Admin-Pfade, Jump Server, Management-Netze, MFA und Zero-Trust-Bezug für sicheren Betrieb nutzen | 1 |
| 13.12 | Compliance Bezug: Firewall- und DMZ-Governance nachhaltig etablieren; Hardening, Rule Reviews, Rezertifizierung, Change Management, Compliance, Security Baselines und Audit-Nachweise für sicheren Betrieb definieren | 1 |
| 13.13 | Security Baselines: Firewall- und DMZ-Governance nachhaltig etablieren; Hardening, Rule Reviews, Rezertifizierung, Change Management, Compliance, Security Baselines und Audit-Nachweise für sicheren Betrieb definieren | 1 |
| 13.14 | Audit Nachweise: Firewall- und DMZ-Governance nachhaltig etablieren; Hardening, Rule Reviews, Rezertifizierung, Change Management, Compliance, Security Baselines und Audit-Nachweise für sicheren Betrieb definieren | 1 |
| 13.15 | Governance-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Change-Prozess und Rule Review (Einheiten 13.1 und 13.2):** Führe `bash audit.sh` aus. Lies Schritt 1 und nenne die drei Ablehnungsgründe im fehlerhaften Antrag. Lies Schritt 2 und erkläre, welche Daten das Review nutzt (Beschreibung, Zähler, Ablaufdatum).
2. **Rezertifizierung und Compliance-Anforderungen (Einheiten 13.3 und 13.4):** Lies Schritt 3 und beschreibe, wer die Spalten „Entscheidung“, „Datum“ und „Unterschrift“ füllt. Lies Schritt 5 und nenne die zwei Lücken im Beispielkatalog.
3. **Audit Evidence und Shadowed Rules (Einheiten 13.5 und 13.6):** Lies Schritt 6 und erkläre, warum die Prüfsummenliste getrennt aufbewahrt werden muss. Wiederhole die Regelprüfung aus Modul 3 (Shadowed Rules) für das Regelwerk aus Schritt 2.
4. **Policy Cleanup und Fehlersuche (Einheiten 13.7 und 13.8):** Lies Schritt 4 und erkläre, warum vor und nach der Bereinigung derselbe Test läuft (4 von 4 wie erwartet). Lies Schritt 8 und beschreibe, wie ein Vergleich zweier Stände eine Änderung ohne Antrag findet.
5. **Firewall-Härtung und Review-Prozess (Einheiten 13.9 und 13.10):** Lies Schritt 7 (zwei Abweichungen von der Baseline) und nenne, welche Werte du ändern würdest. Beschreibe einen Review-Prozess mit Takt, Beteiligten und Ergebnis (Rezertifizierung).
6. **Change-Management und Compliance-Bezug (Einheiten 13.11 und 13.12):** Beschreibe, wie ein Notfall-Change vom Normalfall abweicht (nachträglicher Antrag, zeitnahes Review). Ordne die vier Anforderungen aus Schritt 5 den Nachweisen zu.
7. **Security Baselines und Audit-Nachweise (Einheiten 13.13 und 13.14):** Erweitere die Baseline aus Schritt 7 um zwei eigene Werte und beschreibe, wie du Nachweise (Konfiguration, Protokolle, Genehmigungen) für einen Prüfer sammelst.
8. **Governance und Fehlersuche (Einheiten 13.14 und 13.15):** Lies Schritt 8 und formuliere eine Prüfreihenfolge: Stand sichern, vergleichen, Antrag zuordnen, Abweichung melden.

#### Kontrollfragen

1. Was prüft die formale Antragsprüfung?
2. Woran erkennt das Review eine problematische Regel?
3. Wozu die Gegenprobe bei der Bereinigung?
4. Was belegt eine Prüfsummenliste?
5. Wie findet man Änderungen ohne Antrag?

### Modul 14: Praxislabs und typische Fehlerbilder

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende mit einem Runbook (Route, Ping, Port) die Schicht eines Fehlers eingrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende sieben typische Fehlerbilder erkennen und beheben: Regelreihenfolge, DNAT ohne Filter, localhost-Bindung, fehlende Rückroute, Log-Regel hinter Drop, falsche CA, verschiedene VRRP-Kennungen.
  * Nach Abschluss dieses Moduls kann der Lernende zwischen Fehlern in Firewall, Dienst, Routing und Vertrauen unterscheiden.
* **Voraussetzungen:** Modul 1 bis 12.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 14.1 | Lab Zonenmodell: Netzwerkdesign, Firewall und DMZ als gemeinsame Sicherheitsarchitektur fachlich einordnen; Security by Design, Defense in Depth, Zonenmodelle, Datenflüsse, Schutzbedarf und Business-Anforderungen für belastbare Designs bewerten | 1 |
| 14.2 | Lab Firewall Regeltest: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 14.3 | Lab DMZ Webserver: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 14.4 | Lab NAT Port Forwarding: Routing- und NAT-Designs für kontrollierte Zugriffspfade planen; Source/Destination NAT, Port Forwarding, Hairpin NAT, asymmetrisches Routing und statische/default Routen für Fehlerfreiheit bewerten | 1 |
| 14.5 | Lab VPN Zugriff: Praxisnahe Firewall- und DMZ-Szenarien aufbauen und testen; Zonenmodell-, Regeltest-, DMZ-Webserver-, NAT-, VPN-, Logging- und Failover-Labs für prüfungsnahe Praxis trainieren | 1 |
| 14.6 | Lab Logging Analyse: Security Operations für Firewall und DMZ operationalisieren; Firewall-/Traffic-/Threat-Logs, Syslog, SIEM, NetFlow/IPFIX, Dashboards und Alerting-Regeln für Betrieb und Incident Response nutzen | 1 |
| 14.7 | Lab Failover Test: Praxisnahe Firewall- und DMZ-Szenarien aufbauen und testen; Zonenmodell-, Regeltest-, DMZ-Webserver-, NAT-, VPN-, Logging- und Failover-Labs für prüfungsnahe Praxis trainieren | 1 |
| 14.8 | Praxis-Troubleshooting: Fehlerbilder anhand Zonenmodell, Routing, NAT, Firewall-Regeln, Objektgruppen, Logs, Session-Tabellen, DNS, TLS, VPN-Status und Packet Captures systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Firewall-Betrieb, Serverteam, Helpdesk und IT-Systemtechnik-Praxis ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Zonenmodell und Regeltest (Einheiten 14.1 und 14.2):** Führe `bash praxislabs.sh` aus. Lies Schritt 1 (Sperrregel R005 steht über der Freigabe R010) und beschreibe, woran du das an den Zählern erkennst.
2. **DMZ-Webserver und NAT (Einheiten 14.3 und 14.4):** Lies Schritt 3 (Dienst nur an 127.0.0.1 gebunden, RST) und Schritt 2 (DNAT ohne Filterregel). Beschreibe, warum die Behebung im ersten Fall im Dienst und im zweiten in der Firewall liegt.
3. **VPN-Zugriff und Logging-Analyse (Einheiten 14.5 und 14.6):** Lies Schritt 6 (Zertifikat einer fremden CA) und Schritt 5 (Log-Regel muss vor dem Drop stehen). Erkläre an beiden, woran man den Fehlerort erkennt.
4. **Failover-Test und Runbook (Einheiten 14.7 und 14.8):** Lies Schritt 7 (verschiedene VRRP-Kennungen: beide halten die Adresse) und Schritt 4 (fehlende Rückroute, im Mitschnitt nur das SYN). Wende das Runbook in Schritt 8 auf drei weitere Fälle an.

#### Kontrollfragen

1. Woran erkennt man eine falsch geordnete Regel?
2. Was bedeutet RST statt Zeitüberschreitung?
3. Woran erkennt man eine fehlende Rückroute?
4. Warum bleibt das Protokoll leer, wenn die Log-Regel nach dem Drop steht?
5. Wann liegt ein VPN-Fehler nicht an der Firewall?

### Modul 15: Automation, Migration, Kosten und Roadmap

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 14 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende eine Firewall-Richtlinie als YAML-Datei pflegen und daraus Regeln, Tests und Dokumentation erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende Regeln idempotent über das JSON-Format von nftables und mit Ansible einspielen.
  * Nach Abschluss dieses Moduls kann der Lernende eine alte Regelliste in die neue Richtlinie überführen und Auffälligkeiten melden.
  * Nach Abschluss dieses Moduls kann der Lernende Kosten, Sicherung, Wiederanlauf, Roadmap, Adressverwaltung und Betriebsstandards als Rechnung oder Prüfung durchführen.
* **Voraussetzungen:** Modul 3, 12 und 13; Grundlagen YAML.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 15.1 | Firewall as Code: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 15.2 | API Automation: Firewall-Konfigurationen automatisiert, versioniert und migrationsfähig betreiben; Kosten, Konfigurationsbackup, Restore, BCDR und Roadmap für nachhaltigen Betrieb definieren | 1 |
| 15.3 | Ansible und Terraform Bezug: Firewall-Konfigurationen automatisiert, versioniert und migrationsfähig betreiben; Kosten, Konfigurationsbackup, Restore, BCDR und Roadmap für nachhaltigen Betrieb definieren | 1 |
| 15.4 | Regelwerksmigration: Technischen Zweck und praktische Anwendung erklären; Praxisnahe Umsetzung und typische Risiken bewerten | 1 |
| 15.5 | Kostenmodell: Firewall-Konfigurationen automatisiert, versioniert und migrationsfähig betreiben; Kosten, Konfigurationsbackup, Restore, BCDR und Roadmap für nachhaltigen Betrieb definieren | 1 |
| 15.6 | Backup und Restore der Konfiguration: Firewall-Konfigurationen automatisiert, versioniert und migrationsfähig betreiben; Kosten, Konfigurationsbackup, Restore, BCDR und Roadmap für nachhaltigen Betrieb definieren | 1 |
| 15.7 | BCDR für Firewalls: Firewall-Rollen und Sicherheitsziele im Gesamtbetrieb fachlich einordnen; Default Deny, Defense in Depth und interne/perimeterbasierte Kontrollen praxisnah bewerten | 1 |
| 15.8 | 30-60-90-Tage-Roadmap: Firewall-Konfigurationen automatisiert, versioniert und migrationsfähig betreiben; Kosten, Konfigurationsbackup, Restore, BCDR und Roadmap für nachhaltigen Betrieb definieren | 1 |
| 15.9 | Netzwerkdesign Dokumentation: Netzwerkdesign, Firewall und DMZ dokumentiert und wirtschaftlich betreiben; Regelmatrix, DMZ-Service-Matrix, Datenflussdiagramme, IPAM/CMDB, Kostenmodell, Betriebsstandards und Roadmap definieren | 1 |
| 15.10 | Firewall Regelmatrix: Firewall-Policy-Design fachlich sicher aufbauen; Packet Filtering, Stateful Firewalling, NGFW-Bezug, Regelreihenfolge, Default Deny und Least Privilege für sichere Regelwerke anwenden | 1 |
| 15.11 | DMZ Service Matrix: DMZ-Konzepte für öffentliche und halbvertrauenswürdige Dienste entwerfen; Single-/Dual-Firewall-DMZ, Reverse Proxy, Webserver, Mail-Gateway, Jump Host und Bastion-Konzepte für Perimeterdesign bewerten | 1 |
| 15.12 | Datenflussdiagramme: Netzwerkdesign, Firewall und DMZ dokumentiert und wirtschaftlich betreiben; Regelmatrix, DMZ-Service-Matrix, Datenflussdiagramme, IPAM/CMDB, Kostenmodell, Betriebsstandards und Roadmap definieren | 1 |
| 15.13 | IPAM und CMDB Bezug: Netzwerkdesign, Firewall und DMZ dokumentiert und wirtschaftlich betreiben; Regelmatrix, DMZ-Service-Matrix, Datenflussdiagramme, IPAM/CMDB, Kostenmodell, Betriebsstandards und Roadmap definieren | 1 |
| 15.14 | Betriebsstandards: Technischen Zweck und praktische Anwendung erklären; Praxisnahe Umsetzung und typische Risiken bewerten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Firewall as Code und API-Automation (Einheiten 15.1 und 15.2):** Führe `bash automation.sh` aus. Lies Schritt 1 und 2 und beschreibe, warum die Syntaxprüfung `nft -c` vor dem Einspielen steht. Lies Schritt 3 und erkläre, warum der zweite Aufruf nichts ändert (idempotent).
2. **Ansible und Regelwerksmigration (Einheiten 15.3 und 15.4):** Lies Schritt 4 (changed=2, dann 0, dann 2) und Schritt 5. Nenne die drei Auffälligkeiten der Migration (alles erlaubt, überflüssig, Portbereich). Terraform war nicht installiert und wurde nicht ausgeführt.
3. **Kostenmodell und Sicherung (Einheiten 15.5 und 15.6):** Rechne Schritt 6 mit eigenen Zahlen nach (Fünf-Jahres-Kosten, Amortisation). Lies Schritt 7 und erkläre, warum erst die geübte Wiederherstellung eine Sicherung ist.
4. **BCDR und Roadmap (Einheiten 15.7 und 15.8):** Lies Schritt 8 (RPO und RTO) und Schritt 9 (30-60-90-Tage-Plan). Begründe, warum eine Maßnahme wegen der Kapazität nicht eingeplant wird.
5. **Dokumentation und Regelmatrix (Einheiten 15.9 und 15.10):** Lies Schritt 10 und beschreibe, warum Dokumentation aus der Quelle nicht veraltet. Nenne den Inhalt von Regelmatrix, Servicematrix und Datenflussdiagramm.
6. **DMZ-Servicematrix und Datenflussdiagramme (Einheiten 15.11 und 15.12):** Erweitere in Gedanken die Richtlinie um einen Dienst und beschreibe, welche der drei Dokumente sich ändern.
7. **IPAM, CMDB und Betriebsstandards (Einheiten 15.13 und 15.14):** Lies Schritt 11 (Überschneidung dmz und test) und Schritt 12 (Linter: 1 von 3 mit Befund). Formuliere zwei Betriebsstandards für Regeln.

#### Kontrollfragen

1. Warum gehört die Richtlinie in die Versionsverwaltung?
2. Was bedeutet idempotent?
3. Was meldet die Migration bei „permit ip any any“?
4. Was drücken RPO und RTO aus?
5. Warum prüft ein Linter vor dem Einspielen?
