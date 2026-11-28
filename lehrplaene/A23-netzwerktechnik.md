# Lehrplan: Netzwerktechnik

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse im Umgang mit Windows oder Linux und der Befehlszeile; keine Netzwerkerfahrung nötig |
| **Gesamtumfang** | 12 Module, 116 UE (zu 45 Minuten; 87 Stunden) |
| **Fokus-Technologien** | Netzwerkmodelle und Schichten, Ethernet und Switching, IP-Adressierung und IPv6, Routing, VLANs und Trunks, Netzwerkdienste (DHCP, DNS, NTP, Verzeichnis), WLAN, Netzwerksicherheit, Monitoring und Logging, Hochverfügbarkeit und Qualität, Cloud-, SD-WAN- und Overlay-Netze sowie Dokumentation, Automation und Betrieb |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist herstellerneutral und ersetzt weder die Dokumentation der Gerätehersteller noch ein echtes Netzwerklabor mit Switches, Routern und Funkhardware. **Es lief keine Hardware:** Die Übungsskripte bauen Netze aus Linux-Namensräumen (virtuelle Ethernet-Paare, Bridges, Router) und laufen als root im Container; WLAN, 802.1X, LACP, Cloud-Plattformen, SD-WAN-Controller und Herstellergeräte (Cisco, Juniper, Aruba usw.) sind **nicht** ausgeführt, sondern als Rechnung oder Modell mit erfundenen Zahlen beschrieben. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Netzwerkmodelle und Zielbild | 1 | 8 |
| 2 | Ethernet, Switching und Layer-2-Betrieb | 1 | 10 |
| 3 | IP-Adressierung, Subnetting und IPv6 | 1 | 10 |
| 4 | Routing, Gateways und Pfadsteuerung | 1 | 10 |
| 5 | VLANs, Trunks und Segmentierung | 1 | 10 |
| 6 | Dienste DHCP DNS NTP und Verzeichnisintegration | 1 | 10 |
| 7 | Wireless LAN und Access-Netze | 1 | 9 |
| 8 | Netzwerksicherheit, Firewalling und NAC | 1 | 10 |
| 9 | Monitoring, Logging und Traffic Analysis | 1 | 10 |
| 10 | High Availability, Redundanz und Performance | 1 | 10 |
| 11 | Cloud, SD-WAN und moderne Netzwerkarchitekturen | 2 | 10 |
| 12 | Dokumentation, Automation, Migration und Roadmap | 2 | 9 |
| **Gesamt** | 12 Module | 10 × Priorität 1, 2 × Priorität 2 | **116** |

**Priorität 1** (Pflicht) sind die Module 1 bis 10 (97 UE). **Priorität 2** (Vertiefung, kann bei Zeitmangel entfallen) sind die Module 11 und 12 (19 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Netzwerktechnik“ (Kopie; Original unverändert) mit 12 Modulen, 96 Lerneinheiten und 116 UE. Es wurde **keine externe Quelle** (Normen, RFCs, Herstellerdokumentation) gelesen. Aussagen zu Normen und Herstellern sind Fachwissen und **nicht bestätigt**; Werte zu Funk, Preisen und Kosten sind Beispielrechnungen.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitenstunden der Module 2 bis 6 und 8 bis 11 (Excel: zusammen 8,75 h bei 10 UE im Modul) und der Module 7 und 12 (Excel: 8 h bei 9 UE) sind gleichmäßig angehoben, damit die Einheiten die Modulsumme ergeben. Die Einheitentitel sind im Excel allgemein formuliert; die Aufgaben konkretisieren sie.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben; die Übungen sind für ein Linux-System (Ubuntu 24.04) mit root-Rechten gedacht. Ein Netzwerklabor mit echten Geräten wurde **nicht** aufgebaut.

**Skripte:** Alle Übungsskripte laufen unter Linux als root im Sandkasten `/tmp/nt23` (Netzwerk-Namensräume mit Präfix `nt`, Ports über 1024 oder Laborports), starten Hintergrunddienste und räumen am Ende auf.

**Nicht ausgeführt, weil im Container nicht möglich:** 802.1Q-Schnittstellen und VLAN-Filterung der Bridge (VLAN-Rahmen sind von Hand gebaut), Bonding/LACP, WireGuard (Kernel ohne Modul; stattdessen OpenVPN), `tc netem`, IPv6 (nur Rechnung), WLAN-Hardware, RADIUS und 802.1X, Cloud-Konten und SD-WAN-Controller, Windows-Dienste.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Netzwerkmodelle und Zielbild

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende die Schichten des OSI- und des TCP/IP-Modells im Mitschnitt eines HTTP-Aufrufs wiederfinden.
  * Nach Abschluss dieses Moduls kann der Lernende die Kapselung rechnen: Nutzdaten, Segment, Paket, Rahmen.
  * Nach Abschluss dieses Moduls kann der Lernende Client-Server und Peer-to-Peer als Rollen einer Verbindung erklären.
  * Nach Abschluss dieses Moduls kann der Lernende einen Fehler entlang der Schichten von unten nach oben eingrenzen.
* **Voraussetzungen:** Grundkenntnisse in Windows oder Linux.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Netzwerktechnik-Ueberblick: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.2 | OSI-Modell: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.3 | TCP/IP-Modell: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.4 | LAN WAN WLAN Bezug: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.5 | Client Server Peer-to-Peer: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.6 | Netzwerkdienste Ueberblick: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.7 | Einsatzszenarien: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1 |
| 1.8 | Grundlagen-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Ziel und Modelle (Einheiten 1.1 und 1.2):** Führe `bash modelle.sh` aus. Lies Schritt 1 und beschreibe in einem Satz, wofür Netzwerktechnik die Grundlage ist (Dienste, Sicherheit, Betrieb). Ordne die Zeilen des Mitschnitts den Schichten Ethernet, IP, TCP und Anwendung zu und nenne die Merkmale, an denen du jede Schicht erkennst (MAC-Adressen, IP-Adressen, Ports, Flags).
2. **TCP/IP-Modell und Netzarten (Einheiten 1.3 und 1.4):** Lies Schritt 2 und rechne die Kapselung nach (Nutzdaten, TCP 20, IP 20, Ethernet 14 Byte). Erkläre, warum der Mitschnitt für den Ping 50 und nicht 60 Byte zeigt. Nenne zu LAN, WAN und WLAN je ein Merkmal (Reichweite, Betreiber, Medium) und ordne zu, auf welchen Netzarten der Mitschnitt entstanden ist.
3. **Rollen und Dienste (Einheiten 1.5 und 1.6):** Lies Schritt 3 und 4 und erkläre, warum derselbe Rechner zuerst Server und dann Client sein kann. Lies die Ausgabe von `ss -tlnp` und nenne zu den Ports 22, 53, 80, 123 und 443 je den Dienst.
4. **Einsatz und Fehlersuche (Einheiten 1.7 und 1.8):** Nenne zwei Einsatzszenarien (Büro, Rechenzentrum) und je eine Anforderung an das Netz. Lies Schritt 5 mit den drei eingebauten Fehlern und schreibe zu jedem Fehler das Muster Symptom, betroffene Schicht, Behebung auf.

#### Kontrollfragen

1. Woran erkennt man im Mitschnitt die Schichten 2, 3 und 4?
2. Warum zeigt ein Ping mit 8 Byte Nutzdaten 50 Byte Framelänge?
3. Was ist der Unterschied zwischen Client-Server und Peer-to-Peer?
4. Wie grenzt man einen Fehler entlang der Schichten ein?

### Modul 2: Ethernet, Switching und Layer-2-Betrieb

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende das MAC-Lernen einer Bridge (Forwarding-Tabelle) beobachten und erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Weiterleiten, Fluten, Broadcast und Multicast unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende den Aufbau eines Ethernet-Frames aus einem Mitschnitt lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Fehler auf Schicht 2 (MTU, doppelte IP, Schleife) erkennen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Ethernet Grundlagen: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.2 | MAC-Adressen: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.3 | Switching Tabellen: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.4 | Frame Aufbau: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.5 | Broadcast und Multicast: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.6 | Duplex und Speed: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.7 | MTU Grundlagen: Ethernet- und Switching-Grundlagen technisch sicher interpretieren; Frames, MAC-Learning, Broadcast-Domains, Duplex, Speed und MTU für Betrieb und Diagnose nutzen | 1,25 |
| 2.8 | Layer-2-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Ethernet und MAC-Adressen (Einheiten 2.1 und 2.2):** Führe `bash ethernet.sh` aus. Lies Schritt 1 und beschreibe, welche Einträge die Bridge vor und nach dem ersten Verkehr hat und woher sie stammen. Erkläre, was eine MAC-Adresse eindeutig macht und worin sie sich von einer IP-Adresse unterscheidet.
2. **Tabellen und Frame (Einheiten 2.3 und 2.4):** Lies Schritt 2 (Weiterleiten gegen Fluten) und erkläre, warum Frames an einen bekannten Host nur einen Port erreichen. Lies Schritt 3 und benenne die Felder Ziel-MAC, Quell-MAC und Typ im Hexabzug.
3. **Broadcast, Duplex, Speed (Einheiten 2.5 und 2.6):** Lies Schritt 4 (ARP an `ff:ff:ff:ff:ff:ff`) und nenne, wer die Anfrage sieht. Lies Schritt 5 (`ethtool`) und erkläre, warum virtuelle Paare feste Werte melden und was auf echter Hardware die Aushandlung bestimmt.
4. **MTU und Fehlersuche (Einheiten 2.7 und 2.8):** Erkläre am Versuch in Schritt 5, warum große Pakete bei 9000 gegen 1500 Byte verloren gehen und kleine nicht. Lies Schritt 6 und schreibe für doppelte IP-Adresse und Schleife je Symptom, Messung und Gegenmaßnahme auf.

#### Kontrollfragen

1. Woher kennt die Bridge die Zuordnung MAC zu Port?
2. Wann flutet ein Switch einen Frame?
3. Wer sieht eine ARP-Anfrage?
4. Was passiert bei unterschiedlicher MTU auf einem Pfad?
5. Woran erkennt man eine Schleife auf Schicht 2?

### Modul 3: IP-Adressierung, Subnetting und IPv6

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende IPv4-Adressen, CIDR und Masken berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende ein Netz in gleiche Teile und per VLSM nach Bedarf aufteilen.
  * Nach Abschluss dieses Moduls kann der Lernende Default Gateway und seine Fehlerbilder erklären.
  * Nach Abschluss dieses Moduls kann der Lernende IPv6-Adressen und Präfixe lesen und einen IPAM-Plan auf Fehler prüfen.
* **Voraussetzungen:** Modul 1 und 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | IPv4 Adressierung: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.2 | Subnetting CIDR: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.3 | Default Gateway: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.4 | IPv6 Grundlagen: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.5 | IPv6 Prefix Design: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.6 | Private und öffentliche Adressen: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.7 | IPAM Bezug: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,25 |
| 3.8 | Adressierungs-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **IPv4 und CIDR (Einheiten 3.1 und 3.2):** Führe `bash adressierung.sh` aus. Lies Schritt 1 und berechne selbst für `172.16.5.9/27` Netz, Broadcast und Zahl der Hosts. Vergleiche mit der Ausgabe und erkläre die Formel 2^(32−Präfix)−2.
2. **Gateway und Teilnetze (Einheiten 3.3 und 3.4):** Lies Schritt 2 (vier gleiche Teile und VLSM aus `10.23.8.0/24`) und begründe, warum große Bereiche zuerst vergeben werden. Lies Schritt 3 und beschreibe die drei Zustände ohne Gateway, mit falschem Gateway und mit richtigem Gateway.
3. **IPv6 (Einheiten 3.5 und 3.6):** Lies Schritt 5: kürze `2001:0db8:0010:0001:0000:0000:0000:0025` von Hand und vergleiche. Nenne den Unterschied zwischen Link-Local, Unique Local und Dokumentationsadresse. Erkläre, warum IPv6 hier nur gerechnet wurde.
4. **Adressarten, IPAM, Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 4 und ordne die neun Adressen privat, öffentlich oder besonders zu. Lies Schritt 6 (vier Fehler im Adressplan) und beschreibe, wie ein IPAM-Werkzeug solche Fehler früh erkennt.

#### Kontrollfragen

1. Wie viele nutzbare Hosts hat ein /27?
2. Warum vergibt man bei VLSM die großen Bereiche zuerst?
3. Was meldet ein Host ohne Default Gateway beim Ziel in einem fremden Netz?
4. Wie viele /64-Netze enthält ein /48?
5. Welche Fehler findet die Prüfung im IPAM-Plan?

### Modul 4: Routing, Gateways und Pfadsteuerung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende statische Routen, Standardroute und längsten Präfix an echten Routern anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende eine Ersatzroute (Floating Static) und ihre Grenzen erklären.
  * Nach Abschluss dieses Moduls kann der Lernende OSPF und eBGP mit FRRouting aufbauen und die Tabellen lesen.
  * Nach Abschluss dieses Moduls kann der Lernende gleichwertige Wege (ECMP) und die Verteilung nach Flüssen erklären.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Routing Grundlagen: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.2 | Statische Routen: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.3 | Default Routes: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.4 | Inter-VLAN Routing: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,25 |
| 4.5 | OSPF Bezug: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.6 | BGP Bezug: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.7 | Routingtabellen: Routingentscheidungen und Pfadsteuerung nachvollziehen; Statische Routen, Default Routes, Inter-VLAN-Routing, OSPF/BGP-Bezug und Routingtabellen für stabile Netzwerke bewerten | 1,25 |
| 4.8 | Routing-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Routing und statische Routen (Einheiten 4.1 und 4.2):** Führe `bash routing.sh` aus. Lies Schritt 1 und erkläre die vier Läufe (keine Route, nur R1, Hinweg ohne Rückweg, beide Wege). Warum braucht jede Verbindung Routen in beide Richtungen?
2. **Standardroute und Inter-VLAN-Routing (Einheiten 4.3 und 4.4):** Lies Schritt 2 und erkläre, welche Route für `192.168.3.1`, `8.8.8.8` und `192.168.3.200` gilt. Erkläre in Schritt 3, warum eine statische Ersatzroute den Ausfall am anderen Ende nicht erkennt, und nenne drei Gegenmittel (Tracking, BFD, Routingprotokoll).
3. **OSPF und BGP (Einheiten 4.5 und 4.6):** Lies in Schritt 4 die OSPF-Nachbarn (`Full`) und die Routen mit `[110/10]` und `[110/20]`. Erkläre, wie sich das Setzen der Kosten auf 100 auf den Weg auswirkt. Lies in Schritt 5 die BGP-Tabelle und den AS-Pfad und beschreibe, was das Zurückziehen des Netzes bewirkt.
4. **Tabellen und Fehlersuche (Einheiten 4.7 und 4.8):** Lies in Schritt 6 die ECMP-Route und die Verteilung nach Quellport. Schreibe eine Checkliste für „Ping geht nicht über zwei Router“ (Route hin, Route zurück, Weiterleitung, Filter) und wende sie auf Schritt 1 an.

#### Kontrollfragen

1. Warum scheitert der Ping, wenn nur der Hinweg Routen hat?
2. Welche Route gilt, wenn eine /24 und eine /25 passen?
3. Warum erkennt R3 den Ausfall der Verbindung R1–R2 bei Floating Static nicht?
4. Welche Metrik zeigt OSPF für den direkten und den Weg über R2?
5. Was zeigt der AS-Pfad bei BGP?

### Modul 5: VLANs, Trunks und Segmentierung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende VLANs als getrennte Broadcast-Domänen zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende Inter-VLAN-Routing mit Regeln zwischen den VLANs aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende den 802.1Q-Tag (Prio, VLAN-ID, Native VLAN, Q-in-Q) im Mitschnitt lesen.
  * Nach Abschluss dieses Moduls kann der Lernende einen VLAN-Plan automatisch auf Fehler prüfen.
* **Voraussetzungen:** Modul 2, 3 und 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | VLAN Grundlagen: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,25 |
| 5.2 | Access Ports: VLANs und Trunks für Segmentierung und Skalierung einsetzen; Access/Trunk Ports, 802.1Q, Native VLAN, Allowed VLANs und Segmentierungsdesign sicher planen | 1,25 |
| 5.3 | Trunk Ports: VLANs und Trunks für Segmentierung und Skalierung einsetzen; Access/Trunk Ports, 802.1Q, Native VLAN, Allowed VLANs und Segmentierungsdesign sicher planen | 1,25 |
| 5.4 | 802.1Q Tagging: VLANs und Trunks für Segmentierung und Skalierung einsetzen; Access/Trunk Ports, 802.1Q, Native VLAN, Allowed VLANs und Segmentierungsdesign sicher planen | 1,25 |
| 5.5 | Native VLAN Bezug: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,25 |
| 5.6 | Allowed VLANs: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,25 |
| 5.7 | Segmentierungsdesign: VLANs und Trunks für Segmentierung und Skalierung einsetzen; Access/Trunk Ports, 802.1Q, Native VLAN, Allowed VLANs und Segmentierungsdesign sicher planen | 1,25 |
| 5.8 | VLAN-Trunk-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **VLAN und Access-Ports (Einheiten 5.1 und 5.2):** Führe `bash vlan.sh` aus. Lies Schritt 1 und erkläre, warum `hc` die ARP-Anfrage von `ha` nicht sieht. Beschreibe den Aufbau mit einer Bridge je VLAN als Modell eines Switches mit Access-Ports.
2. **Trunk und 802.1Q (Einheiten 5.3 und 5.4):** Lies Schritt 4 (Frame mit Prio 3, VLAN-ID 10) und rechne den TCI-Wert nach (3 << 13 | 10). Erkläre, warum der Container keinen echten Trunk-Port aufbauen kann und was stattdessen gezeigt wird.
3. **Native VLAN und erlaubte VLANs (Einheiten 5.5 und 5.6):** Lies Schritt 5 (äußerer Tag 0x88a8, innerer 0x8100) und erkläre Q-in-Q und das Prinzip des Double-Tagging-Angriffs. Nenne zwei Gegenmaßnahmen (Native VLAN ungenutzt, erlaubte VLANs je Trunk).
4. **Design und Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 2 und 3 (Router, nftables) und beschreibe die Regel „VLAN 20 darf VLAN 10 nur auf 443“. Lies Schritt 6 und ordne die vier Befunde der Plan-Prüfung zu; ergänze eine fünfte Prüfung nach Wahl.

#### Kontrollfragen

1. Wie viele Broadcast-Domänen entstehen mit zwei VLANs?
2. Wodurch kommunizieren zwei VLANs miteinander?
3. Wie groß ist der 802.1Q-Tag, und was enthält er?
4. Wie viele VLAN-IDs sind nutzbar?
5. Welche Fehler findet das Prüfskript?

### Modul 6: Dienste DHCP DNS NTP und Verzeichnisintegration

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den DHCP-Ablauf (Discover, Offer, Request, Ack) mit und ohne Relay beobachten.
  * Nach Abschluss dieses Moduls kann der Lernende DNS-Einträge (A, CNAME, MX, SRV, TXT, PTR) abfragen und deuten.
  * Nach Abschluss dieses Moduls kann der Lernende NTP-Stratum und Zeitquelle erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Abhängigkeiten der Dienste untereinander (DNS, DHCP, NTP, Verzeichnis) benennen.
* **Voraussetzungen:** Modul 3 und 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | DHCP Grundlagen: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.2 | DHCP Relay: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.3 | DNS Grundlagen: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.4 | DNS Security Bezug: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.5 | NTP Grundlagen: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.6 | LDAP AD Bezug: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.7 | Service Abhängigkeiten: Zentrale Netzwerkdienste und ihre Abhängigkeiten betriebssicher einordnen; DHCP, DNS, NTP, LDAP/AD-Bezug und Service-Abhängigkeiten für stabile Basisdienste verwalten | 1,25 |
| 6.8 | Dienste-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **DHCP und Relay (Einheiten 6.1 und 6.2):** Führe `bash dienste.sh` aus. Lies Schritt 1 (ohne Relay) und Schritt 2 (mit Relay) und erkläre, warum der Router Broadcasts nicht weiterleitet und wie das Relay `giaddr` einsetzt. Ordne die DHCP-Typen 1, 2, 3 und 5 zu.
2. **DNS und Sicherheit (Einheiten 6.3 und 6.4):** Lies Schritt 4 und beschreibe zu jeder Abfrage (A, CNAME, MX, SRV, TXT, nicht vorhanden) die Antwort. Erkläre, warum DNS ohne Absicherung (kein DNSSEC, offener Resolver) Angriffsfläche ist (Fachwissen).
3. **NTP und Verzeichnis (Einheiten 6.5 und 6.6):** Lies Schritt 6 und erkläre das Stratum und warum ein Server mit `local stratum 8` nur ins Labor gehört. Lies die SRV-Einträge in Schritt 4 und beschreibe, wie ein Client einen Domänencontroller findet.
4. **Abhängigkeiten und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 3 (Reservierung) und Schritt 7 (DNS gestoppt). Zeichne den Abhängigkeitsgraphen von DHCP, DNS, NTP und Verzeichnis und leite daraus eine Reihenfolge für das Hochfahren ab.

#### Kontrollfragen

1. Warum erhält der Client ohne Relay keine Adresse?
2. Was steht im Feld `giaddr` und wozu dient es?
3. Wie findet ein Client den LDAP-Dienst?
4. Was bedeutet NXDOMAIN?
5. Was fällt aus, wenn der DNS-Server stoppt?

### Modul 7: Wireless LAN und Access-Netze

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Freiraumdämpfung und Link-Budget rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Kanalplanung für 2,4 und 5 GHz erklären.
  * Nach Abschluss dieses Moduls kann der Lernende die Wirkung langsamer Clients auf die Funkzeit rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende WPA2-Schlüsselableitung nachrechnen und Client-Isolation sowie SSID-zu-VLAN-Zuordnung prüfen.
* **Voraussetzungen:** Modul 5 und 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | WLAN Grundlagen: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,12 |
| 7.2 | SSID Design: WLAN-Access-Netze mit SSIDs, Roaming und Security planen; WPA-Enterprise-Bezug, Funkplanung, Guest- und IoT-WLAN für Betrieb und Sicherheit bewerten | 1,13 |
| 7.3 | WPA Enterprise Bezug: WLAN-Access-Netze mit SSIDs, Roaming und Security planen; WPA-Enterprise-Bezug, Funkplanung, Guest- und IoT-WLAN für Betrieb und Sicherheit bewerten | 1,13 |
| 7.4 | Roaming Grundlagen: WLAN-Access-Netze mit SSIDs, Roaming und Security planen; WPA-Enterprise-Bezug, Funkplanung, Guest- und IoT-WLAN für Betrieb und Sicherheit bewerten | 1,12 |
| 7.5 | Funkplanung: WLAN-Access-Netze mit SSIDs, Roaming und Security planen; WPA-Enterprise-Bezug, Funkplanung, Guest- und IoT-WLAN für Betrieb und Sicherheit bewerten | 1,12 |
| 7.6 | Guest WLAN: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,13 |
| 7.7 | IoT WLAN Bezug: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,13 |
| 7.8 | WLAN-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **WLAN und SSID-Design (Einheiten 7.1 und 7.2):** Führe `bash wlan.sh` aus. Lies Schritt 1 und rechne die Dämpfung bei 20 m und 2437 MHz nach (FSPL). Erkläre, warum 5 GHz bei gleicher Entfernung stärker dämpft. Lies Schritt 7 und beschreibe die zwei Befunde im SSID-Plan.
2. **Sicherheit und Roaming (Einheiten 7.3 und 7.4):** Lies Schritt 5 und erkläre, warum der Schlüssel aus Passwort und SSID abgeleitet und nie übertragen wird (PBKDF2, 4096 Runden). Nenne den Unterschied zwischen WPA2-Personal und -Enterprise (Fachwissen).
3. **Funkplanung und Gäste (Einheiten 7.5 und 7.6):** Lies Schritt 2 und 3 und beurteile, ab welchem Abstand das Beispiel-Link-Budget schwach wird. Nenne die überlappungsfreien Kanäle bei 2,4 GHz. Lies Schritt 6 und erkläre die Client-Isolation für das Gast-WLAN.
4. **IoT und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 4 (Airtime) und leite zwei Maßnahmen ab, mit denen ein langsamer Client die Zelle weniger bremst. Schreibe zu „WLAN langsam“ eine Checkliste (Signal, Kanal, Störer, Roaming, Auslastung).

#### Kontrollfragen

1. Wie viel Dämpfung kostet jede Verdopplung der Entfernung?
2. Welche Kanäle überlappen bei 2,4 GHz nicht?
3. Warum bremst ein Client mit 6 Mbit/s die ganze Zelle?
4. Was beweist der Testvektor in Schritt 5?
5. Was bewirkt die Client-Isolation?

### Modul 8: Netzwerksicherheit, Firewalling und NAC

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Zonenmodell mit Standardverbot und Zählern aufbauen und mit einer Prüfmatrix testen.
  * Nach Abschluss dieses Moduls kann der Lernende eine zu breite Freigabe automatisch erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende offene Dienste gegen eine Soll-Liste prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende einen VPN-Tunnel mit Zertifikaten aufbauen und den verschlüsselten Verkehr im Mitschnitt zeigen.
* **Voraussetzungen:** Modul 4, 5 und 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Firewall Grundlagen: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.2 | ACLs: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.3 | NAC 802.1X Bezug: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.4 | Least Privilege: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.5 | DMZ Design: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.6 | Zero Trust Bezug: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.7 | VPN Grundlagen: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 8.8 | Security-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Firewall und ACLs (Einheiten 8.1 und 8.2):** Führe `bash sicherheit.sh` aus. Lies Schritt 1 und beschreibe die Regelreihenfolge (Freigaben, Standardverbot, `ct state`). Lies Schritt 2 (Prüfmatrix) und erkläre, welche Verbindungen erwartet erlaubt und welche gesperrt sind.
2. **802.1X und geringste Rechte (Einheiten 8.3 und 8.4):** Lies Schritt 6 (Modell des Ablaufs) und beschreibe die Rollen Supplicant, Authenticator und Server. Lies Schritt 7 und erkläre das Prinzip der geringsten Rechte an den beiden Freigaben ohne Verkehr.
3. **DMZ und Zero Trust (Einheiten 8.5 und 8.6):** Lies Schritt 3 (zu breite Freigabe) und erkläre, wie die Matrix den Fehler anzeigt. Nenne zwei Merkmale einer DMZ-Anordnung und eines Zero-Trust-Ansatzes (Fachwissen).
4. **VPN und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 5 (OpenVPN) und erkläre, warum der Mitschnitt auf der Unterlage kein ICMP zeigt. Lies Schritt 4 und beschreibe, was `ports_pruefen.py` für Port 22 meldet und wie du die Ursache findest.

#### Kontrollfragen

1. Wie wird die Antwort einer erlaubten Verbindung durchgelassen?
2. Was meldet die Prüfmatrix bei einer zu breiten Freigabe?
3. Welche Verbindung darf von der DMZ nach innen gehen?
4. Warum zeigt der Mitschnitt auf der Unterlage kein ICMP?
5. Was geschieht mit einem Zertifikat einer fremden CA?

### Modul 9: Monitoring, Logging und Traffic Analysis

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Gerät per SNMP abfragen und aus Zählern eine Rate berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Syslog-Meldungen sammeln und nach Schweregrad filtern.
  * Nach Abschluss dieses Moduls kann der Lernende Verbindungen mit conntrack und Zählern sichtbar machen und einen Mitschnitt auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Schwellwerte, Alarmierung und Flapping sinnvoll auslegen.
* **Voraussetzungen:** Modul 6 und 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | SNMP Monitoring: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.2 | Syslog: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.3 | NetFlow IPFIX Bezug: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.4 | Wireshark tcpdump Bezug: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.5 | Traffic Analysis: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.6 | KPIs und SLIs: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.7 | Alerting: Netzwerkmonitoring und Traffic-Analyse operationalisieren; SNMP, Syslog, NetFlow/IPFIX, Wireshark/tcpdump, KPIs und Alerting für Diagnose und Betrieb nutzen | 1,25 |
| 9.8 | Monitoring-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **SNMP und Syslog (Einheiten 9.1 und 9.2):** Führe `bash monitoring.sh` aus. Lies Schritt 1 und erkläre, warum die falsche Community keine Antwort liefert und was SNMP v3 besser macht. Lies Schritt 3 und nenne die Schweregrade 0 bis 7.
2. **Flows und Mitschnitte (Einheiten 9.3 und 9.4):** Lies Schritt 4 (conntrack und Zähler `ct state new`) und erkläre, was ein Fluss ist. Lies Schritt 5 (tshark-Hierarchie und SYN-Pakete) und beschreibe, was die Statistik über den Verkehr aussagt (NetFlow/IPFIX sind nicht ausgeführt).
3. **Traffic-Analyse und KPIs (Einheiten 9.5 und 9.6):** Lies Schritt 2 und rechne aus zwei Zählerständen eine Rate (Differenz, Zeit, Bit/s). Erkläre den 32-Bit-Überlauf der Zähler und die Alternative `ifHCInOctets`.
4. **Alarmierung und Fehlersuche (Einheiten 9.7 und 9.8):** Lies Schritt 6 und erkläre, warum ein Alarm erst bei drei aufeinanderfolgenden Überschreitungen sinnvoll ist. Lies Schritt 7 (Flapping) und beschreibe, wie du Meldungen bündelst.

#### Kontrollfragen

1. Wie unterscheiden sich SNMP v2c und v3 bei der Sicherheit?
2. Welche Meldungen landen in `kritisch.log`?
3. Wie viele neue Verbindungen zählt die Regel `ct state new` für drei Aufrufe?
4. Wie berechnet man die Auslastung aus SNMP-Zählern?
5. Ab wann gilt eine Schnittstelle als flatternd (Beispielregel)?

### Modul 10: High Availability, Redundanz und Performance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Spanning Tree an einem Dreieck beobachten (Wurzel, gesperrter Port, Umschaltzeit).
  * Nach Abschluss dieses Moduls kann der Lernende VRRP mit keepalived und den Ausfall eines Routers testen.
  * Nach Abschluss dieses Moduls kann der Lernende Bandbreitenbegrenzung mit tc tbf messen.
  * Nach Abschluss dieses Moduls kann der Lernende Verfügbarkeit in Reihe und parallel rechnen und LACP als Modell erklären.
* **Voraussetzungen:** Modul 2, 4 und 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Redundanzdesign: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.2 | STP RSTP MST Bezug: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.3 | LACP Bezug: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.4 | HA Konzepte: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.5 | QoS Grundlagen: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.6 | Kapazitätsplanung: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.7 | Failover Tests: Redundanz und Performance-Designs belastbar planen; STP/RSTP/MST, LACP, HA, QoS, Kapazitätsplanung und Failover-Tests für resiliente Netzwerke nutzen | 1,25 |
| 10.8 | HA-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Redundanz und STP (Einheiten 10.1 und 10.2):** Führe `bash verfuegbarkeit.sh` aus. Lies Schritt 1 und nenne die Wurzelbrücke und den gesperrten Port. Lies Schritt 3 und erkläre, warum eine Schleife ohne STP Broadcast-Stürme auslöst.
2. **LACP und HA-Konzepte (Einheiten 10.3 und 10.4):** Lies Schritt 6 (Hash-Modell) und erkläre, warum ein einzelner Fluss nie mehr als eine Leitung nutzt. Lies Schritt 4 (VRRP) und beschreibe die Rollen Master und Backup und die virtuelle Adresse.
3. **QoS und Kapazität (Einheiten 10.5 und 10.6):** Lies Schritt 5 und erkläre, was tbf tut und wie man die Wirkung misst. Nenne einen Unterschied zwischen Begrenzen (Shaping) und Priorisieren (Fachwissen).
4. **Failover-Tests und Fehlersuche (Einheiten 10.7 und 10.8):** Lies Schritt 2 und Schritt 4 (Ausfall) und leite aus den verlorenen Paketen eine Umschaltzeit ab. Rechne in Schritt 7 die Verfügbarkeit zweier Geräte in Reihe und parallel nach und erkläre die Annahme der Unabhängigkeit.

#### Kontrollfragen

1. Welche Brücke wird zur STP-Wurzel, und wie viele Ports sind im Dreieck gesperrt?
2. Wovon hängt die Umschaltzeit des klassischen STP ab?
3. Warum bleibt die virtuelle Adresse bei VRRP erreichbar?
4. Was misst der tbf-Test?
5. Wie hoch ist die Verfügbarkeit zweier paralleler Geräte mit je 99,9 %?

### Modul 11: Cloud, SD-WAN und moderne Netzwerkarchitekturen

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein VXLAN-Overlay über ein geroutetes Underlay aufbauen und die Kapselung im Mitschnitt zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende den Kapselungsaufschlag und seine Folge für die MTU rechnen und messen.
  * Nach Abschluss dieses Moduls kann der Lernende ein NAT-Gateway mit Portfreigabe (DNAT) nachbauen.
  * Nach Abschluss dieses Moduls kann der Lernende Routentabelle, Sicherheitsregeln, SD-WAN-Pfadwahl und Kosten als Modell rechnen.
* **Voraussetzungen:** Modul 4, 8 und 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Cloud Networking Grundlagen: Moderne Netzwerkarchitekturen in Cloud- und Hybridumgebungen einordnen; Cloud Networking, SD-WAN, SASE, Direct Connectivity, Kubernetes Networking und Hybrid Connectivity praxisnah bewerten | 1,25 |
| 11.2 | AWS Azure Bezug: Moderne Netzwerkarchitekturen in Cloud- und Hybridumgebungen einordnen; Cloud Networking, SD-WAN, SASE, Direct Connectivity, Kubernetes Networking und Hybrid Connectivity praxisnah bewerten | 1,25 |
| 11.3 | VPN und Direct Connectivity: Netzwerksicherheit mit kontrollierten Zugriffspfaden gestalten; Firewalls, ACLs, NAC/802.1X, DMZ, VPN und Zero-Trust-Bezug für Schutz und Segmentierung einsetzen | 1,25 |
| 11.4 | SD-WAN Bezug: Grundbegriffe und Architekturprinzipien der Netzwerktechnik fachlich einordnen; OSI-/TCP-IP-Modell, LAN/WAN/WLAN und typische Betriebsrollen für IT-Systemtechnik verstehen | 1,25 |
| 11.5 | SASE Bezug: Moderne Netzwerkarchitekturen in Cloud- und Hybridumgebungen einordnen; Cloud Networking, SD-WAN, SASE, Direct Connectivity, Kubernetes Networking und Hybrid Connectivity praxisnah bewerten | 1,25 |
| 11.6 | Hybrid Connectivity: Moderne Netzwerkarchitekturen in Cloud- und Hybridumgebungen einordnen; Cloud Networking, SD-WAN, SASE, Direct Connectivity, Kubernetes Networking und Hybrid Connectivity praxisnah bewerten | 1,25 |
| 11.7 | Kubernetes Networking Bezug: Moderne Netzwerkarchitekturen in Cloud- und Hybridumgebungen einordnen; Cloud Networking, SD-WAN, SASE, Direct Connectivity, Kubernetes Networking und Hybrid Connectivity praxisnah bewerten | 1,25 |
| 11.8 | Cloud-Netzwerk-Troubleshooting: Fehlerbilder anhand Layer-Modell, Adressierung, Routing, DNS, Logs, Counter, Flows und Paketmitschnitten systematisch eingrenzen; Runbook-Schritte für Netzwerkteam, Security, Betrieb, Cloud-Team und Applikationsverantwortliche ableiten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Cloud-Netze und Cloud-Anbieter (Einheiten 11.1 und 11.2):** Führe `bash cloud.sh` aus. Lies Schritt 4 (Modell eines virtuellen Netzes) und beschreibe Routentabelle und Sicherheitsregeln mit eigenen Worten. Erkläre, was „längster Präfix“ und „implizit verweigert“ dort bedeuten (die Regeln sind erfunden, nicht von einem Anbieter).
2. **VPN und Anbindung (Einheiten 11.3 und 11.4):** Lies Schritt 3 und beschreibe, was Masquerade und DNAT leisten. Erkläre, wie sich die Anbindung eines privaten Subnetzes ohne NAT von der mit NAT unterscheidet.
3. **SD-WAN, SASE und Hybrid (Einheiten 11.5 und 11.6):** Lies Schritt 5 und erkläre die Pfadwahl nach Messwerten für „Sprache“ und „Datensicherung“. Prüfe in Schritt 4 den Befund zu überlappenden Adressräumen und nenne die Folge für eine Hybrid-Anbindung.
4. **Container-Netze und Fehlersuche (Einheiten 11.7 und 11.8):** Lies Schritt 1 und 2 (VXLAN, MTU). Erkläre, warum der Ping mit 1472 Byte scheitert, und nenne drei Gegenmaßnahmen (Fachwissen). Lies Schritt 6 und nenne den größten Kostentreiber der Beispielrechnung.

#### Kontrollfragen

1. Wie viel Aufschlag erzeugt VXLAN über IPv4?
2. Was sieht der Router zwischen den Standorten im Overlay?
3. Welche Adresse sieht der Server hinter dem NAT-Gateway?
4. Wozu dient DNAT im Beispiel?
5. Wie verhält sich ein Peering bei überlappenden Netzen?

### Modul 12: Dokumentation, Automation, Migration und Roadmap

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Netzinventar als Datei führen und automatisch prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende aus dem Inventar Dokumentation und Konfiguration erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende Ansible auf Idempotenz und Abweichungen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Änderung mit Sicherung, Prüfung und Rückfall durchführen und Maßnahmen priorisieren.
* **Voraussetzungen:** Modul 3, 6 und 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Netzwerkdokumentation: Technischen Zweck und praktische Anwendung erklären; Praxisnahe Umsetzung und typische Risiken bewerten | 1,12 |
| 12.2 | IPAM und CMDB: IP-Adressierung und Subnetting strukturiert planen; IPv4, IPv6, Prefixe, Gateways, private/öffentliche Adressen und IPAM für nachvollziehbaren Betrieb nutzen | 1,13 |
| 12.3 | Ansible Automation: Netzwerke dokumentiert, automatisiert und governancefähig betreiben; IPAM/CMDB, Ansible, Change Management, SOPs, Migration, Kosten und Roadmap für nachhaltigen Betrieb definieren | 1,13 |
| 12.4 | Change Management: Netzwerke dokumentiert, automatisiert und governancefähig betreiben; IPAM/CMDB, Ansible, Change Management, SOPs, Migration, Kosten und Roadmap für nachhaltigen Betrieb definieren | 1,12 |
| 12.5 | Standard Operating Procedures: Technischen Zweck und praktische Anwendung erklären; Praxisnahe Umsetzung und typische Risiken bewerten | 1,12 |
| 12.6 | Migrationsplanung: Netzwerke dokumentiert, automatisiert und governancefähig betreiben; IPAM/CMDB, Ansible, Change Management, SOPs, Migration, Kosten und Roadmap für nachhaltigen Betrieb definieren | 1,13 |
| 12.7 | Kostenmodell: Netzwerke dokumentiert, automatisiert und governancefähig betreiben; IPAM/CMDB, Ansible, Change Management, SOPs, Migration, Kosten und Roadmap für nachhaltigen Betrieb definieren | 1,13 |
| 12.8 | 30-60-90-Tage-Roadmap: Netzwerke dokumentiert, automatisiert und governancefähig betreiben; IPAM/CMDB, Ansible, Change Management, SOPs, Migration, Kosten und Roadmap für nachhaltigen Betrieb definieren | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Dokumentation und IPAM/CMDB (Einheiten 12.1 und 12.2):** Führe `bash dokumentation.sh` aus. Lies Schritt 1 und 2 und beschreibe, was die Prüfung im fehlerhaften Inventar findet. Erkläre, warum ein einziges Inventar besser ist als mehrere Tabellen.
2. **Ansible und Änderungsmanagement (Einheiten 12.3 und 12.4):** Lies Schritt 3 und vergleiche die Zusammenfassungen des ersten und des zweiten Laufs (`changed=2` gegen `changed=0`). Erkläre Idempotenz und die Aussage von `--check --diff`.
3. **Betriebsanleitung und Migration (Einheiten 12.5 und 12.6):** Lies Schritt 4 und beschreibe die vier Schritte Sicherung, Änderung, Prüfung, Rückfall. Schreibe eine Betriebsanleitung (SOP) für einen Änderungsablauf mit Ansprechpartner, Zeitfenster und Prüfkriterium.
4. **Kosten und Roadmap (Einheiten 12.7 und 12.8):** Lies Schritt 6 (Migrationsrechnung) und Schritt 5 (Priorisierung) und beschreibe die Annahmen. Entwirf eine 30-60-90-Tage-Roadmap mit je zwei Zielen und einem Prüfkriterium.

#### Kontrollfragen

1. Welche Fehler findet die Inventarprüfung?
2. Was bedeutet `changed=0` im zweiten Ansible-Lauf?
3. Was zeigt `--check --diff` nach einer Handänderung?
4. Wie läuft ein kontrollierter Änderungsablauf?
5. Was entscheidet die Rangfolge der Maßnahmen im Beispiel?
