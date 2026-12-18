# Änderungen

## 2026-12-18 (N41 gepusht)

- N41 steht auf `gepusht`: Die Übungsreihe liegt in `it-betrieb-uebungen/confluence`, das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt (245 Kurse).
- Am selben Tag wurden neun weitere Kurse nachgerüstet (Schritt für Schritt je Modul): A22 `firewall-netzwerkdesign-und-dmz`, P64 `penetrationstest-grundlagen`, P33 `nas-san-iscsi-und-raid`, P23 `cloud-init-und-vm-vorlagen`, P19 `zentrales-logging-mit-graylog-und-elastic-stack`, P36 `notfallplanung-und-dr`, P60 `failover-clustering-und-hochverfuegbarkeit`, P32 `sql-server-administration`, P66 `windows-ereignisweiterleitung-und-ereignisprotokolle`. Keine Änderung an deren Status.

## 2026-12-18 (N41 Confluence ausgearbeitet)

- Neu: Lehrplan `lehrplaene/N41-confluence.md` (12 Module, 105 UE zu 45 Minuten) und die Übungsreihe `it-betrieb-uebungen/confluence`. Es gibt für N41 keinen Excel-Lehrplan; Module, Prioritäten (5 × 1, 6 × 2, 1 × 3) und UE sind ein Vorschlag der Ausarbeitung nach dem Prompt, die Einheiten entsprechen den acht Schritten der Skripte.
- `daten/kurse.json`: unverändert; N41 wird nach dem Push auf `gepusht` gesetzt (Feld `ordner`: `confluence`).
- Prüfstand ehrlich: Python- und SQLite-Modell mit einem erfundenen Wiki (6 Spaces, 21 Seiten) und einem lokalen Mock-Server; es lief kein Confluence und kein Jira; CQL steht nur als Text. Für Teil B wurden drei Atlassian-Seiten als Suchauszug gelesen (Space anlegen, Seitenbeschränkungen, Labels), nicht ausgeführt.

## 2026-12-14 (Schritt-für-Schritt-Anleitungen nachgerüstet)

- Die Übungsreihen von 18 bereits veröffentlichten Kursen haben jetzt je Modul eine eigene Übung mit Schritt-für-Schritt-Anleitung. Erste Lieferung: P44, E03, P45, P54, P02, K01, K04, K09, K14. Zweite Lieferung: A01 (`betriebssysteme`), P28 (`comptia-tech-itf`), A08 (`conditional-access`), P29 (`intune`), A11 (`microsoft-defender`), P37 (`exchange`), N34 (`servicenow`), `git-versionskontrolle` und `python-automatisierung`.
- Keine Änderung an `daten/kurse.json`: Alle Statuswerte stimmen weiter mit dem Stand auf GitHub überein (245 Kurse: 153 offen, 92 gepusht); die README-Tabellen blieben unverändert.
- Der Prüfstand steht je Kurs in `befehle-nicht-bestaetigt.md`: Skripte der Python- und CompTIA-Kurse liefen im Container, Tenants (Entra, Intune, Defender, Exchange) und ServiceNow nicht. Keine fachliche Prüfung durch AnsibleArtisan4711.

## 2026-12-04 (P76 gepusht)

- P76 steht auf `gepusht`: Die Übungsreihe liegt in `cloud-identitaet-uebungen/microsoft-365-admin-center`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Modul 09, Aufgabe 3: Hinweis ergänzt, das Testteam bei Bedarf zuerst anzulegen.
- Der Prüfstand ist unverändert (siehe Eintrag „ausgearbeitet“): nichts in einem Tenant ausgeführt, keine fachliche Prüfung durch AnsibleArtisan4711.

## 2026-12-04 (P76 ausgearbeitet)

- Neu: Lehrplan `P76-microsoft-365-admin-center.md` (9 Module, 40 UE zu 45 Minuten) und Eintrag P76 in `daten/kurse.json`, Status `Lehrplan erstellt`. Die Übungsreihe liegt lokal in `cloud-identitaet-uebungen/microsoft-365-admin-center` und ist noch nicht gepusht.
- Priorität und Themengebiet sind ein Vorschlag.
- Prüfstand ehrlich: Nichts wurde in einem Tenant ausgeführt. Ein Teil der Angaben ist gegen Auszüge aus Microsoft Learn abgeglichen, der Rest ist Fachwissen und Entwurf (siehe `befehle-nicht-bestaetigt.md` des Kurses).
- Der Lehrplan wurde von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-12-03 (P74, P75, A10 und F49 gepusht)

- P74, P75, A10 und F49 stehen auf `gepusht`: Die Übungsreihen liegen in P74 in `cloud-identitaet-uebungen/sharepoint-online-administration-und-support`; P75 in `cloud-identitaet-uebungen/microsoft-365-anwendersupport`; A10 in `cloud-identitaet-uebungen/mfa-und-passwordless`; F49 in `it-betrieb-uebungen/kundenorientierung`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Der Prüfstand ist unverändert (siehe Eintrag „ausgearbeitet“): nichts in einem Tenant oder an Geräten ausgeführt, keine fachliche Prüfung durch AnsibleArtisan4711.

## 2026-12-03 (P74, P75, A10 und F49 ausgearbeitet)

- Neu: Lehrpläne `P74-sharepoint-online-administration-und-support.md` (8 Module, 48 UE), `P75-microsoft-365-anwendersupport.md` (8 Module, 45 UE), `A10-mfa-und-passwordless.md` (8 Module, 33 UE) und `F49-kundenorientierung.md` (8 Module, 32 UE), jeweils zu 45 Minuten je UE. P74 und P75 sind neu in `daten/kurse.json`; alle vier stehen auf `Lehrplan erstellt`. Die Übungsreihen liegen lokal in `cloud-identitaet-uebungen` (P74, P75, A10) und `it-betrieb-uebungen` (F49) und sind noch nicht gepusht.
- F49: Feld `repo` von `wirtschaft-und-steuer-uebungen` auf `it-betrieb-uebungen` geändert.
- A10 und F49 sind bewusst kompakter als der Themenumfang in `daten/kurse.json` (dort je 12 Themen); die Abweichungen stehen in `lehrplan-korrekturen.md` der Kurse. Priorität und Themengebiet von P74 und P75 sind ein Vorschlag.
- Neuer Standard für Übungen: je Modul Hintergrund und ausführliche Schritt-für-Schritt-Anleitung (Oberfläche und, wo vorhanden, Kommandozeile).
- Prüfstand ehrlich: Nichts wurde in einem Tenant oder an Geräten ausgeführt. Ein Teil der Angaben ist gegen Microsoft Learn abgeglichen, der Rest ist Fachwissen und Entwurf; F49 wurde ohne gelesene Quelle erstellt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-29 (A26, A11, N33 und N34 gepusht)

- A26, A11, N33 und N34 stehen auf `gepusht`: Die Übungsreihen liegen in A26 in `it-sicherheit-uebungen/comptia-security-plus`; A11 in `cloud-identitaet-uebungen/microsoft-defender`; N33 in `it-betrieb-uebungen/jira-service-management`; N34 in `it-betrieb-uebungen/servicenow`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. A11, N33 und N34 sind Python-Modelle und nicht auf Microsoft Defender, Jira Service Management oder ServiceNow ausgeführt; A26 lief im Cloud-Container mit echten Werkzeugen auf dem Loopback, ohne SIEM und ohne EDR.

## 2026-11-29 (A26, A11, N33 und N34 ausgearbeitet)

- Neu: Lehrpläne `A26-comptia-security-plus.md` (12 Module, 110 UE); `A11-microsoft-defender.md` (12 Module, 110 UE); `N33-jira-service-management.md` (12 Module, 87 UE); `N34-servicenow.md` (12 Module, 92 UE), jeweils zu 45 Minuten je UE, aus den Excel-Lehrplänen. Die Kurse stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen in den Repositories `it-sicherheit-uebungen`, `cloud-identitaet-uebungen` und `it-betrieb-uebungen` liegen.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten, die Zahl der Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft (A26 359, A11 359, N33 363, N34 363 Prüfungen bestanden).
- Rahmen unverändert aus dem Excel: Module, Reihenfolge, Prioritäten und UE-Summen je Modul. Bei N33 (87 UE gegen 108 Stunden im Detailblatt) und N34 (92 UE gegen 108 Stunden) weichen die Blätter des Excels voneinander ab; der Lehrplan folgt den Modulsummen, das Excel ist unverändert (siehe `lehrplan-korrekturen.md` der Kurse).
- Prüfstand ehrlich: A26 im Cloud-Container (Ubuntu 24.04.5, root) mit echten Werkzeugen auf dem Loopback (openssl, gpg, nmap, tcpdump, nft -c als Syntaxprüfung, sqlite3) und Python-Modellen ausgeführt; es wurde kein fremdes System gescannt, kein SIEM, EDR oder Windows verwendet; die aktuelle Prüfungsbeschreibung wurde nicht geprüft. A11 Python-Modelle mit erfundenen Daten; es lief kein Microsoft Defender, kein Microsoft 365, kein Entra ID, kein Sentinel und kein PowerShell; KQL steht nur als Text und wurde nicht ausgeführt (gleichwertige Auswertung mit pandas). N33 Python- und SQLite-Modelle mit 60 erfundenen Tickets und einem lokalen HTTP-Testserver; es lief kein Jira, kein Jira Service Management und kein Confluence; JQL steht nur als Text. N34 Python- und SQLite-Modelle mit 60 erfundenen Incidents und einem lokalen HTTP-Testserver; es lief keine ServiceNow-Instanz; Glide-Skripte, Flow Designer, IntegrationHub und MID Server wurden nicht ausgeführt. Aussagen zu Herstellerprodukten sind Fachwissen und nicht bestätigt.
- Quellen: Es wurde keine externe Quelle gelesen, nur die Excel-Lehrpläne; Prüfungsfragen werden nicht wiedergegeben. Ob die Security+-Prüfung in der verwendeten Version aktuell ist und welche Themen sie hat, wurde nicht geprüft.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-28 (A04, A08, A12, A22 und A23 gepusht)

- A04, A08, A12, A22 und A23 stehen auf `gepusht`: Die Übungsreihen liegen in A23 in `netzwerk-und-firewall-uebungen/netzwerktechnik`; A22 in `netzwerk-und-firewall-uebungen/firewall-netzwerkdesign-und-dmz`; A04 in `windows-server-uebungen/windows-server-hybrid-administrator`; A08 in `cloud-identitaet-uebungen/conditional-access`; A12 in `cloud-identitaet-uebungen/microsoft-ms-102`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. A04, A08 und A12 sind Python-Modelle und nicht auf Windows, Entra ID oder Microsoft 365 ausgeführt; A22 und A23 liefen im Cloud-Container, nicht auf Netzwerk- oder Firewall-Hardware; Nichtausführbares ist im Kurs unter `befehle-nicht-bestaetigt.md` und `lehrplan-korrekturen.md` gekennzeichnet.

## 2026-11-28 (A04, A08, A12, A22 und A23 ausgearbeitet)

- Neu: Lehrpläne `A23-netzwerktechnik.md` (12 Module, 116 UE); `A22-firewall-netzwerkdesign-und-dmz.md` (15 Module, 181,75 UE); `A04-microsoft-windows-server-hybrid-administrator.md` (12 Module, 115 UE); `A08-conditional-access.md` (12 Module, 105 UE); `A12-microsoft-ms-102.md` (12 Module, 114 UE), jeweils zu 45 Minuten je UE, aus den Excel-Lehrplänen. Die Kurse stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen in den Repositories `netzwerk-und-firewall-uebungen`, `windows-server-uebungen` und `cloud-identitaet-uebungen` liegen.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten, die Zahl der Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft (A23 370, A22 479, A04 359, A08 363, A12 363 Prüfungen bestanden).
- Rahmen unverändert aus dem Excel: Module, Reihenfolge, Prioritäten und UE-Summen je Modul. Die Einheitentitel im Excel sind schematisch („Name: Beschreibung“); die Aufgaben konkretisieren sie. Einheitenstunden mit mehr als zwei Nachkommastellen (A22) sind auf zwei Stellen verteilt, die Modulsummen sind unverändert (siehe `lehrplan-korrekturen.md` im Kurs).
- Prüfstand ehrlich: A23 im Cloud-Container (Ubuntu 24.04.5, root) mit Linux-Namensräumen ausgeführt, nicht auf Netzwerkhardware; Funk, 802.1X, LACP, Cloud und SD-WAN sind Rechnung oder Modell. A22 im Cloud-Container (Ubuntu 24.04.5, root) mit Linux-Werkzeugen für Zonen, DMZ, NAT, VPN und Hochverfügbarkeit ausgeführt, nicht auf Firewall-Hardware; Inline-IPS, IPsec, Zustandsabgleich, Cloud, Kubernetes, SIEM und Herstellerprodukte sind Rechnung oder Modell. A04 Python-Modelle mit erfundenen Daten; es lief kein Windows, kein Active Directory, kein Azure und kein PowerShell. A08 Python-Modelle mit einem vereinfachten Lernmodell der Richtlinienauswertung und erfundenen Daten; es lief kein Entra ID, kein Microsoft 365, kein Intune und kein PowerShell. A12 Python-Modelle mit erfundenen Daten (einzelne echte Auswertungen von Textdateien); es lief kein Microsoft 365, kein Entra ID, kein Exchange Online, kein Intune und kein PowerShell; ob MS-102 aktuell ist, wurde nicht geprüft. Aussagen zu Microsoft-Diensten sind Fachwissen und nicht bestätigt.
- Quellen: Es wurde keine externe Quelle gelesen, nur die Excel-Lehrpläne; Prüfungsfragen werden nicht wiedergegeben. Ob die Prüfung MS-102 aktuell ist und welche Themen sie hat, wurde nicht geprüft.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-28 (A01 gepusht)

- A01 steht auf `gepusht`: Die Übungsreihe liegt in `client-hardware-uebungen/betriebssysteme`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Der Lehrplan wurde von AnsibleArtisan4711 noch nicht fachlich geprüft. Ausgeführt wurde nur im Cloud-Container, nicht unter Windows; Nichtausführbares ist im Kurs unter `befehle-nicht-bestaetigt.md` und `lehrplan-korrekturen.md` gekennzeichnet.

## 2026-11-28 (A01 ausgearbeitet)

- Neu: `lehrplaene/A01-betriebssysteme.md` (12 Module, 106 UE zu 45 Minuten) aus dem Excel-Lehrplan „Betriebssysteme“. A01 steht auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) wird er gesetzt, wenn die Übungsreihe in `client-hardware-uebungen` liegt.
- Der Lehrplan wurde zusammen mit der Übungsreihe aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten, die Zahl der Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft (365 Prüfungen bestanden).
- Rahmen unverändert aus dem Excel: 12 Module, 96 Lerneinheiten, Prioritäten (1: Module 1 bis 6, 9, 10 und 12 mit 80 UE; 2: Module 7, 8 und 11 mit 26 UE; keine Priorität 3). Nur die Einheitenstunden der Module 3, 9, 10, 11 und 12 sind von 1,2 auf 1,25 UE angehoben, damit sie die Modulsumme von 10 UE ergeben (Excel summiert 9,6).
- Quellen: Es wurde keine externe Quelle gelesen, nur der Excel-Lehrplan. Herstellerfristen (Support-Enden) und Normenstände werden bewusst nicht genannt; Modul 12 zeigt die Methode, sie mit Abrufdatum einzutragen.
- Prüfstand ehrlich: Die Skripte liefen in einem Cloud-Container (Ubuntu 24.04.5, root) mit QEMU/OVMF/GRUB (Mini-System), Dateisystemen, cgroups, Namensräumen, apt-Archiv, rsyslog, AIDE, cryptsetup (nur Header) und Ansible lokal. Es lief kein Windows und kein PowerShell; LVM, mdadm, IPv6 und `tc netem` fehlen im Container. Nichtausführbares ist im Kurs als „nicht ausgeführt“ gekennzeichnet.
- Der Lehrplan wurde von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-27 (A19 gepusht)

- A19 steht auf `gepusht`: Die Übungsreihe liegt in `netzwerk-und-firewall-uebungen/cisco-ccna`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Der Lehrplan wurde von AnsibleArtisan4711 noch nicht fachlich geprüft. Ausgeführt wurde nur im Cloud-Container, nicht auf Cisco-Geräten und nicht im Packet Tracer; Nichtausführbares ist im Kurs gekennzeichnet.

## 2026-11-27 (A19 ausgearbeitet)

- Neu: `lehrplaene/A19-cisco-ccna.md` (12 Module, 106 UE zu 45 Minuten) nach der Grundanweisung. A19 steht auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) wird er gesetzt, wenn die Übungsreihe im Repository `netzwerk-und-firewall-uebungen` liegt.
- Der Lehrplan wurde zusammen mit der Übungsreihe aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten, die Zahl der Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfungsstand mit Datum: Das Dokument „200-301 CCNA v2.0 Exam Topics“ (cisco.com) wurde am 27.11.2026 gelesen. Es nennt kein Gültigkeitsdatum; gelesen wurden nur die Themen und ihre Gewichtung, nicht das Prüfungsformat. Prüfungsfragen werden nicht wiedergegeben.
- Abweichung vom Excel-Lehrplan auf Vorgabe: Die Lerneinheiten folgen den Prüfungsthemen Version 2.0 statt dem Excel-Blatt. Modulrahmen, Titel, UE und Prioritäten blieben aus dem Excel. Offen: Das Blatt „Lehrplan in Modulen“ summiert sich auf 106 UE, das Blatt „Lehrplan in Details“ listet 96 Einheiten; die Differenz von 10 wurde nicht aufgelöst. QoS und NetFlow gehören nicht zu Version 2.0 und werden nicht behandelt. Die Zuordnung der Themen zu den Modulen ist eigene Annahme. Der Befund steht in `lehrplan-korrekturen.md` im Kursordner.
- Prüfstand ehrlich: Die Skripte liefen in einem Cloud-Container (Ubuntu 24.04.5, root) mit Linux-Namensräumen, FRR, nftables, Net-SNMP, rsyslog und Ansible, nicht auf Cisco-Geräten und nicht im Packet Tracer. Alle IOS-Befehle sind Fachwissen und nicht ausgeführt; Rapid PVST+, EtherChannel (LACP), HSRP, IPsec, GRE, WLAN-Hardware, Cloud, Controller und generative KI sind nicht ausgeführt, die KI-Teile sind Spielzeugmodelle.
- Priorität 2 (Vertiefung): Module 4, 7, 8 und 11. Priorität 3 (nur bei Zeit): Modul 12.
- Der Lehrplan wurde von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-25 (A15 bis A17 gepusht)

- A15, A16 und A17 stehen auf `gepusht`: Die Übungsreihen liegen in `linux-uebungen/lpic-1`, `linux-uebungen/lpic-2` und `linux-uebungen/lpic-3`. Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Ausgeführt wurde nur im Cloud-Container, nicht in Hyper-V-VMs; Nichtausführbares ist in den Kursen gekennzeichnet.

## 2026-11-25 (A15 bis A17 ausgearbeitet)

- Neu: `lehrplaene/A15-lpic-1.md` (12 Module, 112 UE), `lehrplaene/A16-lpic-2.md` (12 Module, 110 UE) und `lehrplaene/A17-lpic-3.md` (12 Module, 114 UE) nach der Grundanweisung. Alle drei stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen im Repository `linux-uebungen` liegen.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten, die Zahl der Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfungsstand mit Datum: lpi.org am 25.11.2026 gelesen. LPIC-1: Prüfungen 101-500 und 102-500, Version 5.0 der Prüfungsziele. LPIC-2: 201-450 und 202-450, Version 4.5. LPIC-3: Version 3.0 mit den Spezialisierungen 300, 303, 305 und 306. Von den Einzelzielen wurde nur die Gliederung von 300-300 gelesen; Gewichtungen und das Prüfungsformat nicht. Prüfungsfragen werden nicht wiedergegeben.
- Abweichung vom Excel-Lehrplan auf Vorgabe: A17 Modul 2 und 3 folgen 300-300 Version 3.0 statt dem Excel-Blatt. Der Excel-Lehrplan nennt OpenLDAP, 300-300 enthält kein OpenLDAP (Samba, Active Directory, FreeIPA, NFS). Die Titel der beiden Module und das Feld `themen` von A17 wurden angepasst, die UE blieben gleich (je 10). Die Einteilung der Lerneinheiten ist eigene Zuordnung. Der Befund steht in `lehrplan-korrekturen.md` im Kursordner.
- Prüfstand ehrlich: Die Skripte aller drei Reihen liefen in einem Cloud-Container (Ubuntu 24.04.5, root, ohne systemd als init, ohne Kernelmodule), nicht in Hyper-V-VMs; das Labor wurde nicht aufgebaut. Nicht ausführbare Teile sind gekennzeichnet, bei A17 u. a. FreeIPA, Kerberos-Tickets, Windows-Clients, LUKS-Öffnen, ACME, WireGuard-Tunnel, Xen, KVM-VMs, Docker-Dienst und der Betrieb von Pacemaker, DRBD und iSCSI.
- Priorität 2 (Vertiefung): A15 Modul 8. Priorität 3 (nur bei Zeit): Modul 12 von A16 und A17.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-20 (P27 bis P29 gepusht)

- P27, P28 und P29 stehen auf `gepusht`: `cloud-identitaet-uebungen/azure-administration`, `cloud-identitaet-uebungen/entra-id-und-hybrid-identitaet` und `cloud-identitaet-uebungen/intune-und-autopilot` (Commit 81bbfec).
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. In keinem der drei Kurse wurde etwas in Azure, Entra ID oder Intune ausgeführt; echt sind nur die Befehlsprüfung gegen die Azure CLI 2.93.0 (Hilfetexte), TOTP nach RFC 6238, RS256-Token, die Prüfung der Autopilot-CSV und SHA-256, alles Übrige sind Python-Modelle. Lizenz- und Regelaussagen beruhen nur auf Suchauszügen von Microsoft Learn (20.11.2026).

## 2026-11-20 (P27 bis P29 ausgearbeitet)

- Neu: `lehrplaene/P27-azure-administration.md`, `lehrplaene/P28-entra-id-und-hybrid-identitaet.md` und `lehrplaene/P29-intune-und-autopilot.md` (je 8 Module, 100 UE) nach der Grundanweisung. Alle drei stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: In keinem der drei Kurse wurde etwas in Azure, Entra ID oder Intune ausgeführt (kein Mandant, kein Gerät, kein `az login`). P27 und P28: Azure CLI 2.93.0 nur für die Prüfung von Befehlen und Parametern gegen die Hilfetexte; P28 zusätzlich TOTP nach RFC 6238 (gegen die sechs Testwerte geprüft) und RS256-Token (PyJWT 2.15.0, cryptography 50.0.1). P29: Prüfung der Autopilot-CSV nach den Regeln aus einem Suchauszug von Microsoft Learn, SHA-256 und JSON. Alles Übrige sind Python-Modelle (`azsim.py`, `entrasim.py`, `intunesim.py`). Bicep, Windows, Hyper-V, PowerShell, Entra Connect und `Get-WindowsAutopilotInfo` wurden nicht ausgeführt.
- Lizenz- und Regelaussagen (Entra P1/P2, Autopilot, Compliance-Aktionen, Zuweisungsfilter) stützen sich nur auf Suchauszüge von Microsoft Learn vom 20.11.2026, nicht auf ganze Seiten. Der Auszug zum AZ-104-Studienleitfaden nennt den Stand 26.10.2023; ein neuerer wurde nicht geprüft. Portalmenüs sind nicht bestätigt und werden nicht beschrieben.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.
- Alle drei Reihen liegen im bestehenden Repository `cloud-identitaet-uebungen`.

## 2026-11-20 (P25 und P26 gepusht)

- P25 und P26 stehen auf `gepusht`: `container-uebungen/docker-und-docker-compose` und `container-uebungen/kubernetes-grundlagen` (Commit 7ae3c37).
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Docker lief echt (Docker Engine 29.9.2, Compose 5.7.0, Registry, Podman) mit einem Basis-Image aus `busybox-static`; Docker Desktop, Rootless-Docker und Image-Scanner nicht. Kubernetes wurde nicht ausgeführt (Python-Modell, Manifeste mit `kubernetes-validate` geprüft); Hyper-V nicht.

## 2026-11-20 (P25 und P26 ausgearbeitet)

- Neu: `lehrplaene/P25-docker-und-docker-compose.md` (8 Module, 100 UE) und `lehrplaene/P26-kubernetes-grundlagen.md` (8 Module, 100 UE) nach der Grundanweisung. Beide stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P25 wurde mit Docker Engine 29.9.2, Compose 5.7.0, einer lokalen Registry 2.8.2 und Podman 4.9.3 echt ausgeführt; Docker Hub war nicht erreichbar, daher ein selbst gebautes Basis-Image aus `busybox-static`; Docker Desktop, Rootless-Docker, Image-Scanner und Hyper-V nicht. Der Lizenzstand von Docker Desktop (20.11.2026) beruht nur auf der Zusammenfassung einer Seite von docs.docker.com (dort Aktualisierung 28.09.2026), der Wortlaut wurde nicht gelesen. P26: Kubernetes wurde nicht ausgeführt; die Manifeste wurden mit `kubernetes-validate` 1.37.0 gegen das Schema 1.31 echt geprüft, der Cluster ist ein Python-Modell (`k8ssim.py`); Modul 1 stellt einen Pod mit Docker nach. kubectl, kubeadm, k3s, kind, minikube, ein Ingress-Controller und Hyper-V wurden nicht ausgeführt; die Kubernetes-Dokumentation wurde nicht gelesen.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.
- Beide Reihen liegen im bestehenden Repository `container-uebungen`.
- Priorität 2 (Vertiefung): P25 Modul 7 (Docker Desktop, Lizenz und Alternativen; 92 UE ohne; der Lizenzstand aus Schritt 5 ist laut Lehrplanhinweis aber Pflicht), P26 Modul 7 (lokale Umgebung; 92 UE ohne).

## 2026-11-20 (P21 bis P24 gepusht)

- P21 bis P24 stehen auf `gepusht`: `automatisierung-uebungen/konfigurationsmanagement-mit-ansible`, `.../infrastructure-as-code-mit-terraform`, `.../cloud-init-und-vm-vorlagen` und `.../powershell-desired-state-configuration-dsc` (Commit fae17b5). Lehrpläne mit Commit 4e65bd8. README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Terraform, OpenTofu, PowerShell und DSC wurden nicht ausgeführt (Python-Modelle); Ansible lief nur mit der Verbindungsart `local`; SSH zu anderen Hosts, WinRM, VM-Start, Hyper-V, Proxmox, Sysprep und Packer nicht; Lizenzen, Versionen und Menünamen sind nicht geprüft.

## 2026-11-20 (P21 bis P24 ausgearbeitet)

- Neu: `lehrplaene/P21-konfigurationsmanagement-mit-ansible.md` (8 Module, 100 UE), `lehrplaene/P22-infrastructure-as-code-mit-terraform.md` (8 Module, 100 UE), `lehrplaene/P23-cloud-init-und-vm-vorlagen.md` (8 Module, 100 UE) und `lehrplaene/P24-powershell-desired-state-configuration-dsc.md` (8 Module, 100 UE) nach der Grundanweisung. Alle vier stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P21 wurde mit `ansible-core` 2.22.0 (Paket `ansible` 15.0.0) und der Verbindungsart `local` ausgeführt; SSH zu anderen Hosts, Windows/WinRM, `ansible-lint` und Hyper-V nicht. P22 ist ein Python-Modell (`tfsim.py`); Terraform und OpenTofu wurden nicht ausgeführt, HCL wurde mit `python-hcl2` 8.2.0 echt eingelesen, `cloud-init schema` und `ansible-inventory` liefen in Modul 7 echt; zum Lizenz- und Forkstand (Terraform unter BUSL, OpenTofu unter MPL 2.0 bei der Linux Foundation, OpenTofu 1.12.3 vom 18.06.2026) wurde nur die Übersichtsseite von Wikipedia vom 20.11.2026 gelesen, Lizenztexte und Dokumentation nicht. P23 wurde mit `cloud-init` 26.2 (`schema`, `devel`), `cloud-localds`, `isoinfo`, `qemu-img`, `xmllint` und `python-hcl2` ausgeführt; Start einer VM, Hyper-V, Proxmox, Sysprep und Packer nicht. P24 ist ein Python-Modell (`dscsim.py`); PowerShell und DSC wurden nicht ausgeführt; der Versionsstand (vier DSC-Versionen, DSC 3.0 ohne Local Configuration Manager, 3.3.0-rc.2 auf der Installationsseite) beruht nur auf Suchauszügen von Microsoft Learn vom 20.11.2026, Zukunft und Supportende von DSC wurden nicht bestätigt. Die Dokumentation der übrigen Produkte wurde nicht gelesen; Menünamen sind nicht geprüft.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.
- Alle vier Reihen liegen im bestehenden Repository `automatisierung-uebungen`.
- Priorität 2 (Vertiefung): P21 Modul 7 (Windows/WinRM; 88 UE ohne), P22 Modul 7 (Import und Zusammenspiel; 90 UE ohne), P23 Modul 7 (Sysprep und Packer; 88 UE ohne), P24 Modul 7 (Einordnung; 90 UE ohne).

## 2026-11-20 (P17 bis P20 gepusht)

- P17 bis P20 stehen auf `gepusht`: `monitoring-logging-uebungen/monitoring-mit-zabbix`, `.../monitoring-mit-prometheus-und-grafana`, `.../zentrales-logging-mit-graylog-und-elastic-stack` und `.../monitoring-mit-prtg` (Commit d2f2bc7). Lehrpläne mit Commit 32bad64. README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Grafana, `windows_exporter`, Graylog, Elasticsearch, Logstash, Beats und PRTG wurden nicht ausgeführt (Python-Modelle bzw. Text); Zabbix wurde aus dem Quelltext gebaut, nicht aus Paketen; Lizenzen, Versionen und Menünamen sind nicht geprüft.

## 2026-11-20 (P17 bis P20 ausgearbeitet)

- Neu: `lehrplaene/P17-monitoring-mit-zabbix.md` (8 Module, 100 UE), `lehrplaene/P18-monitoring-mit-prometheus-und-grafana.md` (8 Module, 100 UE), `lehrplaene/P19-zentrales-logging-mit-graylog-und-elastic-stack.md` (8 Module, 100 UE) und `lehrplaene/P20-monitoring-mit-prtg.md` (8 Module, 96 UE) nach der Grundanweisung. Alle vier stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P17 wurde mit Zabbix 7.0.32 ausgeführt, das **aus dem Quellcode gebaut** wurde (Ubuntu hat keine Zabbix-Pakete), dazu PostgreSQL 16 und `snmpd`; Pakete von zabbix.com, Windows-Agent, Proxy, Browser-Frontend, SNMPv3, Traps und E-Mail nicht. P18 wurde mit Prometheus 2.45.3, Alertmanager 0.26.0 und `node_exporter` 1.7.0 ausgeführt (Messreihen erfunden); Grafana und `windows_exporter` nicht. P19 wurde mit `rsyslog` 8.2312, `logrotate` und `jq` ausgeführt; Graylog, Elasticsearch/OpenSearch, Logstash und Beats nicht (Modelle in Python, Lizenzmodelle und Versionsstände nicht geprüft). P20 wurde mit `snmpd`, Skripten und Auswertungen ausgeführt; PRTG selbst nicht (Modell in Python); Lizenz-, Ablage- und Formatangaben nach den Herstellerseiten vom 20.11.2026 (nur teilweise gelesen), Menünamen nicht bestätigt. Die Dokumentation der übrigen Produkte wurde nicht gelesen.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.
- Alle vier Reihen liegen im Repository `monitoring-logging-uebungen`.
- Priorität 2 (Vertiefung): P17 Modul 6, P18 Modul 7, P19 Modul 7, P20 Modul 5.

## 2026-11-20 (P62 bis P68 gepusht)

- P62 bis P68 stehen auf `gepusht`: `it-sicherheit-uebungen/ids-und-ips-mit-suricata`, `.../passwort-und-secrets-verwaltung` und `.../penetrationstest-grundlagen` (Commit 2fc429f), `automatisierung-uebungen/cicd-mit-gitlab-und-jenkins` (fe0a4b8), `monitoring-logging-uebungen/windows-ereignisweiterleitung-und-ereignisprotokolle` (401d388, neues Repository) sowie `datenbanken-uebungen/nosql-datenbanken-und-redis` und `.../datenbank-backup-und-wiederherstellung` (aeb4493). README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Suricata im IPS-Betrieb, OpenBao und Vault, GitLab, Jenkins, Windows Event Forwarding, MongoDB, Sentinel, Cluster, Offsite-Speicher und `cron` wurden nicht ausgeführt.

## 2026-11-20 (P62 bis P68 ausgearbeitet)

- Neu: `lehrplaene/P62-ids-und-ips-mit-suricata.md` (8 Module, 100 UE), `lehrplaene/P63-passwort-und-secrets-verwaltung.md` (8 Module, 90 UE), `lehrplaene/P64-penetrationstest-grundlagen.md` (8 Module, 100 UE), `lehrplaene/P65-ci-cd-mit-gitlab-und-jenkins.md` (8 Module, 100 UE), `lehrplaene/P66-windows-event-forwarding-und-ereignisprotokolle.md` (8 Module, 45 UE), `lehrplaene/P67-nosql-datenbanken-und-redis.md` (8 Module, 45 UE) und `lehrplaene/P68-datenbank-backup-und-wiederherstellung.md` (8 Module, 45 UE) nach der Grundanweisung. Alle sieben stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P62 wurde mit Suricata 7.0.3 im Offline-Modus auf Mitschnitten von der Loopback-Schnittstelle ausgeführt; Inline-Betrieb (IPS) und `suricata-update` nicht. P63 wurde mit `git`, `gpg` und `age` 1.1.1 ausgeführt; OpenBao und HashiCorp Vault nicht (Modul 8 ist ein Python-Modell). P64 wurde mit nmap 7.94SVN, curl und Python 3 nur gegen `127.0.0.1` ausgeführt (eigene absichtlich unsichere Beispielanwendung); Netzscans, Metasploit, Burp Suite und Schwachstellenscanner nicht. P65 wurde mit Bash, Git und einem Python-Läufer als Modell ausgeführt; GitLab, GitLab Runner und Jenkins nicht. P66 ist ein Python-Modell mit erfundenen Ereignissen; Windows, Hyper-V, `wecutil` und `wevtutil` wurden nicht ausgeführt, die Microsoft-Dokumentation nur teilweise gelesen. P67 wurde mit Redis 7.0.15 ausgeführt; MongoDB, Sentinel, Cluster und TLS nicht, die Lizenz der getesteten Version wurde nicht geprüft. P68 wurde mit PostgreSQL 16, MariaDB 10.11, SQLite, `gzip` und `age` ausgeführt; Offsite-Speicher, Objektsperre und `cron` nicht. Die Dokumentation der beteiligten Produkte wurde (außer den genannten Seiten von Microsoft Learn) nicht gelesen.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.
- Neues Repository `monitoring-logging-uebungen` (P66); P62 bis P64, P65 und P67 bis P68 liegen in den bestehenden Repositories `it-sicherheit-uebungen`, `automatisierung-uebungen` und `datenbanken-uebungen`.
- Priorität 2 (Vertiefung): P62 Modul 6, P63 Modul 8, P64 Modul 7, P65 Modul 5, P66 Modul 7, P67 Modul 7, P68 Modul 7.

## 2026-11-20 (P53 bis P58 und P60 gepusht)

- P53 bis P58 und P60 stehen auf `gepusht`: `container-uebungen/podman-und-container-sicherheit` (Commit c75d063, neues Repository), `storage-backup-uebungen/lvm-und-dateisysteme-unter-linux` (83adc49) und `.../dateidienste-unter-linux-mit-samba-und-nfs` (319da3b), `cloud-identitaet-uebungen/aws-administration-sysops` (bd9a790), `.../azure-netzwerk-und-azure-sicherheit` (25d87b7), `.../google-cloud-grundlagen` (1fe3bd7) und `virtualisierung-uebungen/failover-clustering-und-hochverfuegbarkeit` (2990c9e). README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. AWS, Azure, Google Cloud, Windows-Failover-Cluster, LV-Snapshots, `mdadm`, Quotas, NFS, Registries, systemd und Compose wurden nicht ausgeführt.

## 2026-11-20 (P53 bis P58 und P60 ausgearbeitet)

- Neu: `lehrplaene/P53-podman-und-container-sicherheit.md` (8 Module, 100 UE), `lehrplaene/P54-lvm-und-dateisysteme-unter-linux.md` (8 Module, 104 UE), `lehrplaene/P55-dateidienste-unter-linux-mit-samba-und-nfs.md` (8 Module, 98 UE), `lehrplaene/P56-aws-administration-sysops.md` (8 Module, 100 UE), `lehrplaene/P57-azure-netzwerk-und-azure-sicherheit.md` (8 Module, 100 UE), `lehrplaene/P58-google-cloud-grundlagen.md` (8 Module, 45 UE) und `lehrplaene/P60-failover-clustering-und-hochverfuegbarkeit.md` (8 Module, 100 UE) nach der Grundanweisung. Alle sieben stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P53 wurde mit Podman 4.9.3, Buildah und Skopeo in einem Cloud-Container ausgeführt (auch Rootless, dort ohne Netzwerk); Registries, Signaturen, SELinux/AppArmor, systemd und Compose nicht. P54 wurde mit Loop-Geräten, Partitionen, Physical Volumes und Volume Groups, ext4 und XFS ausgeführt; Logical Volumes, Snapshots, `mdadm` und Quotas waren im Container nicht möglich. P55 wurde mit Samba 4.19.5 über Loopback ausgeführt; NFS, Windows-Clients und der Domänenbeitritt nicht. P56, P57, P58 und P60 sind Python-Modelle mit erfundenen Werten; weder AWS noch Azure noch Google Cloud noch Windows Server (Failover-Cluster, Hyper-V) wurden verwendet. Die Dokumentation aller beteiligten Produkte wurde nicht gelesen; Preise und Kontingente der Cloud-Anbieter wurden nicht recherchiert.
- Neues Repository `container-uebungen` (P53); P56, P57 und P58 liegen im bestehenden Repository `cloud-identitaet-uebungen`.
- Priorität 2 (Vertiefung): P53 Modul 6, P54 Modul 6, P55 Modul 5, P56 Modul 5, P57 Modul 5, P58 Modul 6, P60 Modul 6.

## 2026-11-20 (P31 und P34 gepusht)

- P31 steht auf `gepusht`: Die Übungsreihe liegt in `datenbanken-uebungen/mariadb-und-postgresql-administration` (Commit 5ca89eb). P34 liegt in `storage-backup-uebungen/btrfs-zfs-und-snapshots` (Commit 305bc8f). README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. ZFS, Hyper-V, die Replikation zwischen zwei VMs und ein Versionssprung bei MariaDB und PostgreSQL wurden nicht ausgeführt.

## 2026-11-20 (P31 und P34 ausgearbeitet)

- Neu: `lehrplaene/P31-mariadb-und-postgresql-administration.md` (10 Module, 108 UE) und `lehrplaene/P34-btrfs-zfs-und-snapshots.md` (10 Module, 108 UE) nach der Grundanweisung. Beide stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P31 wurde mit MariaDB 10.11.14 und PostgreSQL 16.15 in einem Cloud-Container (Ubuntu 24.04, ohne systemd) ausgeführt; ein Versionssprung und die Replikation zwischen zwei VMs wurden nicht getestet. P34 wurde mit Btrfs (`btrfs-progs` v6.6.3) auf Loop-Geräten ausgeführt; **ZFS wurde nicht ausgeführt** (nur Modelle und Texte aus Fachwissen). Hyper-V wurde in keinem Fall ausgeführt, die Dokumentation von MariaDB, PostgreSQL, Btrfs und OpenZFS wurde nicht gelesen.
- Priorität 2 (Vertiefung): P31 Modul 8, P34 Modul 7.

## 2026-11-20 (P32, P33, P37, P38 und P39 gepusht)

- P32 steht auf `gepusht`: Die Übungsreihe liegt in `datenbanken-uebungen/sql-server-administration` (Commit 7e76814). P33 liegt in `storage-backup-uebungen/nas-san-iscsi-und-raid` (Commit 5468948). P37, P38 und P39 liegen im neuen Repository `e-mail-uebungen` in `exchange-online-administration`, `e-mail-authentifizierung-spf-dkim-und-dmarc` und `mailserver-mit-postfix-und-dovecot` (Commit 775f7f2). README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. SQL Server, Exchange Online, PowerShell und Hyper-V wurden nicht ausgeführt.

## 2026-11-20 (P32, P33, P37, P38 und P39 ausgearbeitet)

- Neu: `lehrplaene/P32-sql-server-administration.md` (10 Module, 108 UE), `lehrplaene/P33-nas-san-iscsi-und-raid.md` (11 Module, 120 UE), `lehrplaene/P37-exchange-online-administration.md` (10 Module, 110 UE), `lehrplaene/P38-e-mail-authentifizierung-spf-dkim-und-dmarc.md` (11 Module, 110 UE) und `lehrplaene/P39-mailserver-mit-postfix-und-dovecot.md` (10 Module, 110 UE) nach der Grundanweisung. Alle fünf stehen auf `Lehrplan erstellt`.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; Summen der Unterrichtseinheiten, Kontrollfragen und die wortgleichen Aufgabentexte wurden per Skript geprüft.
- Prüfstand ehrlich: P38 und P39 wurden mit Postfix, Dovecot, dnsmasq und Python-Bibliotheken in einem Cloud-Container ausgeführt; P33 mit Loop-Geräten, ext4, XFS, tgt und libiscsi (ein echtes md-RAID war nicht möglich). P32 und P37 sind Python-Modelle mit erfundenen Daten; weder SQL Server noch Exchange Online noch PowerShell wurden verwendet. Hyper-V wurde in keinem Fall ausgeführt.
- Neues Repository `e-mail-uebungen` (P37, P38, P39).
- Priorität 2 (Vertiefung): P32 Modul 9, P33 Modul 8, P37 Modul 8, P38 Modul 10, P39 Modul 9.

## 2026-11-20 (P06, P07, P13, P14 und P15 gepusht)

- P06 und P07 stehen auf `gepusht`: Die Übungsreihen liegen in `virtualisierung-uebungen/proxmox-ve` und `virtualisierung-uebungen/vmware-vsphere-esxi` (Commit 4393edc). P13, P14 und P15 stehen auf `gepusht`: Sie liegen in `it-sicherheit-uebungen/windows-server-haertung`, `it-sicherheit-uebungen/linux-server-haertung` und `it-sicherheit-uebungen/schwachstellenmanagement` (Commit cdd7514). Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. Proxmox VE, ESXi, Windows, Greenbone und Nessus wurden nicht ausgeführt.

## 2026-11-20 (P06, P07, P13, P14 und P15 ausgearbeitet)

- Neu: `lehrplaene/P06-proxmox-ve.md` (14 Module, 115 UE), `lehrplaene/P07-vmware-vsphere-und-esxi.md` (13 Module, 106 UE), `lehrplaene/P13-windows-server-haertung.md` (13 Module, 111 UE), `lehrplaene/P14-linux-server-haertung.md` (13 Module, 112 UE) und `lehrplaene/P15-schwachstellenmanagement.md` (13 Module, 113 UE) nach der Grundanweisung. Alle fünf stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen in `virtualisierung-uebungen` (P06, P07) und `it-sicherheit-uebungen` (P13 bis P15) liegen.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten wurden per Skript geprüft, die Aufgabentexte und Kontrollfragen stehen in Lehrplan und Übung wortgleich.
- Prüfstand ehrlich: P14 und P15 wurden in einem Cloud-Container ausgeführt (Ubuntu 24.04; P15 mit Nmap 7.94SVN in Netzwerk-Namespaces), nicht unter Hyper-V; Greenbone und Nessus (P15 Modul 6) wurden **nicht** ausgeführt. **P13 (Windows) wurde nicht auf Windows ausgeführt**: die Skripte sind Python-Auswertungen mit erfundenen Daten. **P06 und P07 wurden nicht auf Proxmox VE bzw. ESXi ausgeführt**: die Skripte bilden Konzepte mit `qemu-img`, Bridges, Namespaces und Python-Modellen nach; Befehle von Proxmox und PowerCLI sowie die meisten Herstellerangaben sind „nicht bestätigt“.
- Quellen (Abruf 20.11.2026): P06 Proxmox-VE-9.2-Ankündigung und Handbuchseiten (Storage, Netzwerk, Cluster), Proxmox-Backup-Server-Dokumentation, Microsoft-Dokumentation zu Nested-Virtualisierung; P07 Broadcom-KB 399823 (kostenloser ESXi; Seite ohne Datum, Angaben können sich ändern) und ein Techzine-Bericht; P13 Microsoft-Learn-Seiten zu Windows LAPS, Credential Guard, Security Compliance Toolkit, Administrationsmodell und Auditierung; P15 Greenbone-Community-Containers- und Nessus-Dokumentation. Alles Weitere ist Fachwissen und gekennzeichnet.
- Priorität 2 (Vertiefung): P06 Modul 14; P07 Modul 12; P13 Modul 12; P14 und P15 siehe jeweiliger Lehrplan.

## 2026-11-19 (P08, P09 und P11 gepusht, Gruppe Netzwerk und Firewall komplett)

- P08, P09 und P11 stehen auf `gepusht`: Die Übungsreihen liegen in `netzwerk-und-firewall-uebungen/firewall-mit-opnsense`, `netzwerk-und-firewall-uebungen/linux-firewall-mit-nftables-und-iptables` und `netzwerk-und-firewall-uebungen/reverse-proxy-lastverteilung-und-tls` (Commit 4b2b70b). Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Damit ist die Gruppe „Netzwerkdienste und Firewall“ (P08, P09, P10, P11, P71) komplett. Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft. OPNsense wurde für P08 nicht ausgeführt.

## 2026-11-19 (P08, P09 und P11 ausgearbeitet)

- Neu: `lehrplaene/P08-firewall-mit-opnsense.md` (13 Module, 108 UE), `lehrplaene/P09-linux-firewall-mit-nftables-und-iptables.md` (13 Module, 106 UE) und `lehrplaene/P11-reverse-proxy-lastverteilung-und-tls.md` (13 Module, 110 UE) nach der Grundanweisung. Alle drei stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen im Repository `netzwerk-und-firewall-uebungen` liegen. Mit ihnen ist die Gruppe „Netzwerkdienste und Firewall“ (zusammen mit P10 und P71) vollständig.
- Die Lehrpläne wurden zusammen mit den Übungsreihen aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten wurden per Skript geprüft, die Aufgabentexte und Kontrollfragen stehen in Lehrplan und Übung wortgleich.
- Prüfstand ehrlich: Die Skripte von P09 und P11 wurden in einem Cloud-Container in Netzwerk-Namespaces ausgeführt (Ubuntu 24.04; nftables 1.0.9, iptables 1.8.10, nginx 1.24.0, HAProxy 2.8.30, Pebble 2.6.0, certbot 5.10.0), nicht unter Hyper-V und nicht auf Debian 12. **OPNsense (P08) wurde nicht ausgeführt:** die Skripte bilden das Verhalten mit Linux (nftables, dnsmasq, Suricata, keepalived) nach; Menüs, Regelverarbeitung (pf), CARP und Dateiformate von OPNsense sind „nicht bestätigt“. Es wurden keine Quellen und Handbücher gelesen.
- Priorität 2 (Vertiefung): P08 Modul 8 und 10; P09 Modul 5 und 12; P11 Modul 11 und 12.

## 2026-11-19 (P35 und P36 gepusht, Gruppe Backup und Notfall komplett)

- P35 und P36 stehen auf `gepusht`: Die Übungsreihen liegen in `storage-backup-uebungen/backup-konzept` und `storage-backup-uebungen/notfallplanung-und-dr` (Commit ddd8fb7). Das Feld `ordner` ist gesetzt, die README-Tabellen wurden mit `python tools/build_prompts.py` neu erzeugt.
- Damit ist die Gruppe „Backup und Notfall“ komplett. Die Lehrpläne wurden von AnsibleArtisan4711 noch nicht fachlich geprüft.

## 2026-11-19 (P35 und P36 ausgearbeitet)

- Neu: `lehrplaene/P35-backup-konzept-3-2-1-rpo-und-rto.md` (13 Module, 116 UE) und `lehrplaene/P36-notfallplanung-und-disaster-recovery.md` (13 Module, 111 UE) nach der Grundanweisung. Beide stehen auf `Lehrplan erstellt`; auf `gepusht` (mit `ordner`) werden sie gesetzt, wenn die Übungsreihen im Repository `storage-backup-uebungen` liegen.
- Die Lehrpläne wurden zusammen mit der Übungsreihe aus denselben Daten erzeugt; die Summen der Unterrichtseinheiten wurden per Skript geprüft, die Aufgabentexte und Kontrollfragen stehen in Lehrplan und Übung wortgleich.
- Prüfstand ehrlich: Die Linux-Skripte beider Reihen wurden in einem Cloud-Container ausgeführt, das Windows-Skript (P35 Modul 6) nur auf Syntaxfehler geprüft, Windows und Active Directory (P36 Modul 8) nicht ausgeführt, kein Hyper-V-Labor. Normen (ISO 22301, BSI-Standard 200-4) und die Regel 3-2-1 haben keine geprüfte Quelle.
- Priorität 2 (Vertiefung): P35 Modul 12; P36 Modul 11 und 12.

## 2026-11-13 (P73 gepusht)

- P73 steht auf `gepusht`: Die Übungsreihe liegt in `it-betrieb-uebungen/bewerbungstraining-fuer-it-berufe` (Commit 38d9c12). README-Tabellen mit `python tools/build_prompts.py` neu erzeugt.

## 2026-11-13 (P73 Bewerbungstraining für IT-Berufe)

- Neu: **P73** in der Gruppe „Zusatz“ (Repository `it-betrieb-uebungen`, ohne Labor): `lehrplaene/P73-bewerbungstraining-fuer-it-berufe.md` mit 8 Modulen und 48 UE, Eintrag in `daten/kurse.json`, Prompt und README-Tabellen mit `python tools/build_prompts.py` erzeugt (242 Kurse).
- Der Lehrplan beruht auf dem Excel-Lehrplan und dem LaTeX-Skript, ist aber IT-nah neu gefasst (Entscheidung von AnsibleArtisan4711) und **fachlich nicht geprüft**; die rechtlichen Aussagen stammen aus dem Rohmaterial und sind nicht neu belegt.
- Status: `Lehrplan erstellt`. Auf `gepusht` (mit `ordner`) wird er erst gesetzt, wenn die Übungsreihe im Repository liegt.

## 2026-11-13 (Klarname durch Pseudonym ersetzt)

- In neun Dateien (`CHANGELOG.md` und die Lehrpläne P47 bis P52, P69 und P70) stand ein Vorname im Prüfvermerk („von … noch nicht geprüft“). Er wurde durch das Pseudonym `AnsibleArtisan4711` ersetzt. Sonst wurde nichts geändert.
- **Die Git-Historie ist davon nicht betroffen:** Frühere Commits enthalten den Namen weiterhin. Wer ihn auch dort entfernen will, muss die Historie umschreiben (nur mit Absprache, weil sich alle Commit-Nummern ändern).

## 2026-11-13 (GitHub-Topics per Skript)

- Neu: `tools/topics_setzen.py` und `daten/topics.json`. Das Skript setzt GitHub-Topics bei Repositories, die noch keine haben. Vorhandene Topics bleiben unverändert, Repositories ohne Vorgabe werden nur gemeldet. Ohne `--anwenden` ändert es nichts.
- Die Topics in `daten/topics.json` sind ein Vorschlag von mir und noch nicht bestätigt. Das Skript wurde mit einer Attrappe der GitHub-CLI getestet, nicht gegen GitHub selbst.

## 2026-11-13 (169 neue Kurse A, N, F aus den Excel-Lehrplänen)

- 169 neue Einträge in `daten/kurse.json` mit eigenen Kennungen nach dem Berufsbild Systemtechnik: **A01–A54** (Admin-Kern), **N01–N54** (Admin-nah), **F01–F61** (profilfern). Die Buchstaben sind eine Annahme und lassen sich durch Umbenennen der IDs und erneutes Erzeugen ändern.
- Quelle: die Excel-Lehrpläne im Ordner „Für Tauglich Befunden“ (169 Dateien). `gruppe` = eine von 17 Kategorien, `prio` = C (noch nicht priorisiert), `status` = offen.
- `themen` stammen aus den Modulnamen der Excel-Dateien (Umlaute wiederhergestellt). `fokus`, `vorkenntnisse`, `labor` und `repo` habe ich je Kategorie abgeleitet und teils einzeln angepasst. **Bitte prüfen.** Nicht in den Excel-Dateien belegte Technologien wurden entfernt.
- Etwa 62 Kurse überschneiden sich mit vorhandenen P-Kursen oder Übungsreihen; der Verweis steht in `abgrenzung`.
- Mehrere Themen-Repositories (`programmierung-uebungen`, `ki-und-daten-uebungen`, `wirtschaft-und-steuer-uebungen`) sind noch nicht angelegt.
- `tools/build_prompts.py`: Verwaiste Prompts werden mit `*.md` erkannt; die README erklärt die Kennungen P, A, N, F.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt (241 Kurse).

## 2026-11-13 (Status von P71 nachgetragen)

- `status` von P71 (DHCP-Grundlagen und -Betrieb) auf „gepusht“ gesetzt. Die Übungsreihe liegt seit 2026-11-12 in `netzwerkdienste-uebungen/dhcp-grundlagen-und-betrieb` (Commit bc423fc, 12 Module); der Status war beim Eintrag der Ordner am 2026-11-12 auf „Lehrplan erstellt“ geblieben und nicht nachgezogen worden. Damit haben alle 28 Lehrpläne in `lehrplaene/` den Status „gepusht“.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Übungsreihe P30: SQL-Grundlagen)

- `status` von P30 auf „gepusht“, Feld `ordner` ergänzt (Repository `datenbanken-uebungen`: `sql-grundlagen`, neues Repository).
- Die Übungsreihe (12 Module, 120 UE, 90 Stunden, davon 2 Module mit Priorität 2) ist ein Entwurf. **Nicht unter Hyper-V, nicht auf Debian 12 mit PostgreSQL 15 und nicht mit DBeaver erprobt.** Die SQL-Skripte und psql-Befehle wurden in einem Cloud-Container (Ubuntu 24.04.5, PostgreSQL 16.15, Cluster `main` mit `de_AT.UTF-8`, zwei Netzwerk-Namespaces für `db-server` 192.168.100.10 und `db-client` 192.168.100.20) ausgeführt; `psql` ersetzt DBeaver, `pg_ctlcluster` ersetzt `systemctl`. Nicht ausgeführt: `apt install`, `systemctl`, `/etc/network/interfaces`, Windows und DBeaver (siehe `befehle-nicht-bestaetigt.md`).
- Der Lehrplan P30 wurde nicht verändert; Befunde stehen in `lehrplan-korrekturen.md` der Übungsreihe (u. a. verbrauchen fehlgeschlagene `INSERT`-Befehle Identity-Werte; `UNIQUE` erlaubt mehrere `NULL`; `NOT IN` mit `NULL` liefert 0 Zeilen; Restore in die bestehende Datenbank `firma` ergibt 17 statt 18 Fehler; Logdatei heißt unter PostgreSQL 16 `postgresql-16-main.log`).
- Lerneinheiten ohne Praxisaufgabe im Lehrplan (1.1, 5.1, 9.1, 10.1, 11.1) wurden durch gekennzeichnete „Ergänzungen der Ausarbeitung“ abgedeckt. Material, das im Rohmaterial fehlte (Rechnung, Flat-File), ist erfunden und als solches gekennzeichnet.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Übungsreihe P16: Kryptografie, Zertifikate und TLS)

- `status` von P16 auf „gepusht“, Feld `ordner` ergänzt (Repository `it-sicherheit-uebungen`: `kryptografie-zertifikate-und-tls`).
- Die Übungsreihe (12 Module, 110 UE, 82,5 Stunden) ist ein Entwurf. **Nicht unter Hyper-V und nicht auf Windows erprobt.** Die OpenSSL-Befehle der Module 2 bis 7, 9 und 12, die TLS-Mitschnitte mit `tshark` (Modul 8) und die LUKS-Verwaltungsbefehle (Modul 10, an einem Loop-Gerät) wurden in einem Cloud-Container (Ubuntu 24.04.5, OpenSSL 3.0.13, curl 8.5.0, TShark 4.2.2, cryptsetup 2.7.0, zwei Netzwerk-Namespaces) ausgeführt; Windows 11 wurde durch einen Linux-Namespace mit `curl` ersetzt. Nicht ausgeführt: alle Windows-Teile (`certlm.msc`, `certutil`, `Import-Certificate`, Browser, `curl.exe`), BitLocker (Modul 11, Befehlssyntax von `manage-bde -lock`, `-unlock` und `-protectors` auf Microsoft Learn gelesen), `scp` zwischen den VMs und `luksOpen`/`mount` (kein Device-Mapper im Container). Die BSI TR-02102-1 wurde nicht inhaltlich gelesen.
- Der Lehrplan P16 wurde nicht verändert; Befunde stehen in `lehrplan-korrekturen.md` der Übungsreihe (u. a. zeigt das Server Hello bei TLS 1.3 `TLS 1.2` als `Version`, die echte Version steht in `supported_versions`; `openssl ciphers -v` akzeptiert TLS-1.3-Suitenamen nur über `-ciphersuites`; `openssl verify` meldet für ein Zertifikat ohne SAN `OK`; unter Ubuntu 24.04 entsteht für neue Konten `$y$` statt `$6$`). Die Ausgaben des Lehrplans zu den Modulen 2 bis 7, 9 und 12 ließen sich bestätigen.
- Lerneinheiten ohne Praxisaufgabe im Lehrplan (1.2, 1.3, 2.1, 2.2, 3.2, 3.3, 4.2, 6.3, 6.4, 10.1, 10.2, 11.1, 12.1) wurden durch gekennzeichnete „Ergänzungen der Ausarbeitung“ an vorhandenen Aufgaben abgedeckt.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Übungsreihe P12: IT-Sicherheitsgrundlagen)

- `status` von P12 auf „gepusht“, Feld `ordner` ergänzt (Repository `it-sicherheit-uebungen`, neu angelegt: `it-sicherheitsgrundlagen`).
- Die Übungsreihe (12 Module, 116 UE, 87 Stunden) ist ein Entwurf. **Nicht unter Hyper-V und nicht auf Windows erprobt.** Die Linux-Befehle der Module 3, 4, 5, 7, 10 und 12 und die Python-Hilfsskripte (Phishing-Prüfung, CVSS-3.1-Rechner mit Selbsttest, ALE-Rechner, Logzähler) wurden in Netzwerk-Namespaces eines Cloud-Containers (Ubuntu 24.04.5) ausgeführt; der Windows-Server in Modul 12 wurde mit nftables nachgebildet. Windows-Befehle wurden nicht ausgeführt; Parameter von `Get-FileHash`, `New-NetFirewallRule`, `icacls` und die Ereignis-IDs 4624/4625 wurden auf Microsoft Learn gelesen (13.11.2026). Die Formeln im CVSS-Rechner stammen aus dem Gedächtnis des Verfassers, nicht aus der Spezifikation.
- Material, das im Lehrplan fehlte (drei E-Mails, zehn Szenarien, Schwachstellenbericht mit erfundenen Kennungen `FIKTIV-2026-000N`, Krankenhaus-Szenario, Logauszug), wurde für die Übungen erfunden und ist gekennzeichnet.
- Der Lehrplan P12 wurde nicht verändert; Befunde stehen in `lehrplan-korrekturen.md` der Übungsreihe (u. a. zeigt `ls -lR` die Rechte des Wurzelordners nicht, sodass die Abweichung `chmod 777` im Audit unentdeckt bleibt; `PasswordAuthentication no` allein lässt `keyboard-interactive` zu; `icacls`-Schalter für die Vererbung in Microsoft Learn anders benannt).
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Übungsreihe P10: VPN mit WireGuard und OpenVPN)

- `status` von P10 auf „gepusht“, Feld `ordner` ergänzt (Repository `netzwerk-und-firewall-uebungen`: `vpn-mit-wireguard-und-openvpn`).
- Die Übungsreihe (12 Module, 110 UE, 82,5 Stunden) ist ein Entwurf. **Nicht auf Debian 12 und nicht unter Hyper-V erprobt.** Die Linux-Befehle der Module 2 bis 12 wurden in zwei Netzwerk-Namespaces eines Cloud-Containers nachgestellt (Ubuntu 24.04, wireguard-go statt Kernelmodul, OpenVPN 2.6.19, EasyRSA 3.1.7, nftables 1.0.9); die Ausgaben liegen als `beispiele/` in den Modulen. Nicht geprüft: Debian 12, Hyper-V, systemd-Dienste, SSH/`scp`, Kernelmodule `dummy` und WireGuard, `dynamic_debug`. Modul 1 ist eine reine Fallstudie.
- Der Lehrplan P10 wurde nicht verändert; Befunde stehen in `lehrplan-korrekturen.md` der Übungsreihe (u. a. `wg syncconf` ändert Routen nicht, erster Ping muss vom Client kommen, `bad source address` erst ab `verb 6`).
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Übungsreihe P05: Hyper-V Administration)

- `status` von P05 auf „gepusht“, Feld `ordner` ergänzt (Repository `virtualisierung-uebungen`: `hyper-v-administration`).
- Die Übungsreihe (12 Module, 110 UE, 82,5 Stunden) ist ein Entwurf. **Es wurde kein Windows-Befehl ausgeführt**; Cmdlets und Parameter wurden, soweit in den Quellen der Übungen vermerkt, auf Microsoft Learn gelesen. Sechs PowerShell-Hilfsskripte sind ungeprüft (nicht ausgeführt, nicht mit PowerShell syntaxgeprüft).
- Der Lehrplan P05 wurde nicht verändert; Anmerkungen stehen in `lehrplan-korrekturen.md` der Übungsreihe.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Lehrpläne und Übungsreihen P50, P51, P52: Zusatz)

- Neu: Lehrpläne `lehrplaene/P50-troubleshooting-methodik.md` (8 Module, 47 UE; Prio 1: 43 UE, Prio 2: 4 UE), `lehrplaene/P51-projektmanagement-fuer-administratoren.md` (8 Module, 46 UE; Prio 1: 41 UE, Prio 2: 5 UE) und `lehrplaene/P52-it-englisch-fuer-administratoren.md` (8 Module, 46 UE; Prio 1: 42 UE, Prio 2: 4 UE). Modul 8 hat jeweils Priorität 2.
- `status` von P50, P51 und P52 auf „gepusht“, Feld `ordner` ergänzt (Repository `it-betrieb-uebungen`: `troubleshooting-methodik`, `projektmanagement-fuer-administratoren`, `it-englisch-fuer-administratoren`).
- Die Übungsreihen (35,25, 34,5 und 34,5 Stunden) sind Entwürfe. Real gelaufen sind nur die Python-Hilfsskripte (Zeitleiste, Eingrenzen, Routenverfolgung, Protokollprüfung, kritischer Pfad, Dreipunktschätzung, Fehlermeldungen, Glossar). Bei P50 wurde das Labor nicht aufgebaut und kein Befehl wie `ping` oder `journalctl` ausgeführt; von `Get-WinEvent` und `Test-NetConnection` sind nur Schlüssel bzw. Parameter auf Microsoft Learn gelesen (13.11.2026). Scrum Guide, RFC 2119 und `journalctl`-Handbuchseite wurden nicht abgerufen (Zugriff gesperrt bzw. nur Suchtreffer); alle englischen Texte in P52 sind erfunden und nicht von einer Lehrkraft geprüft.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Gruppe Recht und Compliance komplett: P47, P48, P49)

- `status` von P47, P48 und P49 auf „gepusht“, Feld `ordner` ergänzt (Repository `it-betrieb-uebungen`: `datenschutz-dsgvo-in-der-it`, `nis2-fuer-administratoren`, `iso-27001-grundlagen`). Die Gruppe „Recht und Compliance“ ist damit komplett.
- Die Übungsreihen (9, 8 und 9 Module; 36,75, 34,5 und 36,75 Stunden) sind Entwürfe ohne technisches Labor. Real gelaufen sind nur die Python-Rechenhilfen (Fristen, Einstufung nach Kursregel, Risikomatrix, Risikoregister, Kennzahlen, Protokollprüfung). Der Wortlaut von DSGVO, NIS-2-Richtlinie und NISG 2026 sowie die Norm ISO/IEC 27001 wurden nicht gelesen; Rechtsaussagen sind Kursannahmen, kein Rechtsrat.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Lehrpläne P47, P48, P49: Recht und Compliance)

- Neu: Lehrpläne `lehrplaene/P47-datenschutz-dsgvo-in-der-it.md` (9 Module, 49 UE; Prio 1: 45 UE, Prio 2: 4 UE), `lehrplaene/P48-nis2-fuer-administratoren.md` (8 Module, 46 UE; Prio 1: 40 UE, Prio 2: 6 UE) und `lehrplaene/P49-iso-27001-grundlagen.md` (9 Module, 49 UE; Prio 1: 45 UE, Prio 2: 4 UE). Alle drei wurden direkt nach der Grundanweisung geschrieben und von AnsibleArtisan4711 noch nicht geprüft.
- `status` von P47, P48 und P49 auf „Lehrplan erstellt“.
- Quellenstand (13.11.2026): P47 stützt sich bei den Meldepflichten auf eine WKO-Seite (Stand 23.10.2026); P48 auf Austrian Standards (NISG 2026, Inkrafttreten laut Quelle 01.10.2026, Seite ohne Datum, mit Widersprüchen bei Registrierungs- und Selbstdeklarationsfrist) sowie Wiedergaben von Art. 21 und 23 der NIS-2-Richtlinie; P49 auf die Produktseite von ISO/IEC 27001:2022 mit Amendment 1:2024. Gesetzestexte (EUR-Lex, RIS) und die Norm selbst wurden nicht gelesen; Rechtsaussagen sind Kursannahmen, kein Rechtsrat.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-13 (Gruppe IT-Betrieb und Prozesse komplett: P40, P41, P42, P43, P69, P70, P72)

- Neu: Lehrpläne `lehrplaene/P69-asset-verwaltung-und-cmdb.md` (8 Module, 45 UE; Prio 1: 39 UE, Prio 2: 6 UE) und `lehrplaene/P70-lizenzmanagement.md` (8 Module, 40 UE; Prio 1: 31 UE, Prio 2: 9 UE). Beide wurden direkt nach der Grundanweisung geschrieben und von AnsibleArtisan4711 noch nicht geprüft. Quellen: GLPI-Dokumentation (Voraussetzungen, Inventory-Seite) und ein archivierter Microsoft-Blog zu Windows Server 2016, jeweils mit Abrufdatum 13.11.2026; Lizenzregeln für aktuelle Produkte und rechtliche Aussagen sind nicht geprüft.
- `status` von P40, P41, P42, P43, P69, P70 und P72 auf „gepusht“, Feld `ordner` ergänzt (Repository `it-betrieb-uebungen`: `itil-4-grundlagen`, `incident-problem-und-change-management`, `ticketsysteme-in-der-praxis`, `sla-und-betriebshandbuch`, `asset-verwaltung-und-cmdb`, `lizenzmanagement`; P72 hatte `ordner` bereits). Die Gruppe „IT-Betrieb und Prozesse“ ist damit komplett.
- Die Übungsreihen sind Entwürfe. In GLPI, Zammad, Ubuntu, Hyper-V und Windows wurde nichts ausgeführt; real gelaufen sind nur die Python-Rechenhilfen.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-12 (Gruppe Client und Hardware komplett: P44, P45, P46)

- `status` von P44, P45 und P46 auf „gepusht“, Feld `ordner` ergänzt (`pc-hardware-und-fehlersuche`, `windows-11-client-administration`, `betriebssystem-rollout` im Repository `client-hardware-uebungen`). Die Gruppe „Client und Hardware“ ist damit komplett. Commits im Repository `client-hardware-uebungen`: 639f82b (P45), 8a341ee (P46), ad7df40 (P44).
- Die Übungsreihen sind Entwürfe und wurden nicht auf Windows oder Hyper-V ausgeführt.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-12 (Gruppe Windows-Server-Rollen komplett: P03, P04, P59, P61)

- Neu: Lehrplan `lehrplaene/P59-remotedesktopdienste-rds.md` (13 Module, 104 UE; Prio 1: 90 UE, Prio 2: 14 UE) und Lehrplan `lehrplaene/P61-windows-admin-center.md` (9 Module, 52 UE; Prio 1: 42 UE, Prio 2: 10 UE). Beide wurden direkt nach der Grundanweisung geschrieben und von AnsibleArtisan4711 noch nicht geprüft. Microsoft-Learn-Angaben stammen aus Suchtreffer-Auszügen vom 12.11.2026.
- `status` von P03, P04, P59 und P61 auf „gepusht“, Feld `ordner` ergänzt (`wsus-und-update-verwaltung`, `zertifikatsdienste-und-pki`, `remotedesktopdienste-rds`, `windows-admin-center` im Repository `windows-server-uebungen`). Die Gruppe „Windows-Server-Rollen“ (P01 bis P04, P59, P61) ist damit komplett. Die Übungsreihen sind Entwürfe und nicht auf Windows ausgeführt.
- Hinweis: Die Übungsreihen P59 und P61 und die beiden Lehrpläne liegen im selben Commit wie diese Änderung.
- README-Tabellen mit `python tools/build_prompts.py` erzeugt.

## 2026-11-12 (Links auf die Kursordner für P71, P72 und P45)

- Fehlerbehebung: In der README-Tabelle waren P71 und P72 in der Spalte „Repository“ nur als `geplant` ohne Link eingetragen, obwohl die Übungsreihen in `netzwerkdienste-uebungen/dhcp-grundlagen-und-betrieb` und `it-betrieb-uebungen/weiterbildung-it-systemtechnik` liegen.
- `daten/kurse.json`: Feld `ordner` bei P71, P72 und P45 (`client-hardware-uebungen/windows-11-client-administration`) ergänzt. Der Status bleibt „Lehrplan erstellt“, weil die Gruppen noch nicht vollständig sind.
- `tools/build_prompts.py`: Die Spalte „Repository“ und die Tabelle der Themen-Repositories verlinken jetzt, sobald `ordner` gesetzt ist (bisher nur bei Status „gepusht“). Die Legende im README wurde angepasst.
- README mit `python tools/build_prompts.py` neu erzeugt; alle anderen Zeilen sind unverändert.

## 2026-11-12 (Kurs P72 Weiterbildung IT-Systemtechnik)

- Neu: Kurs P72 „Weiterbildung IT-Systemtechnik (Querschnitt nach der Lehre)“ in `daten/kurse.json` (Priorität A, Gruppe IT-Betrieb und Prozesse, Repository `it-betrieb-uebungen`, Status Lehrplan erstellt) mit Prompt `prompts/P72-weiterbildung-it-systemtechnik.md` und Lehrplan `lehrplaene/P72-weiterbildung-it-systemtechnik.md` (12 Module, 110 UE; 10 Module Priorität 1 mit 93 UE, 2 Module Priorität 2 mit 17 UE).
- Kennzeichnung der Herkunft: Der Lehrplan wurde aus der Excel-Vorlage „Lehrplan - Weiterbildung IT Systemtechnik“ umgewandelt. Modultitel, Einheiten und Prioritäten stammen aus der Vorlage; Lernziele, Praxisaufgaben und Kontrollfragen sind neu geschrieben, weil die Vorlage dort nur gleichlautende Platzhaltertexte enthält. Abweichungen: Modul 5 (Linux-Server) wurde von Priorität 2 auf 1 angehoben; die Einheiten (UE) werden als 45-Minuten-Einheiten gelesen. Der Prompt wurde nachträglich der Vollständigkeit halber erzeugt.
- Hinweis: P72 ist ein Querschnittskurs mit Einstieg in jedes Gebiet. Überschneidungen mit den Spezialkursen (zum Beispiel DNS, DHCP, Backup, Monitoring, Windows-Client) wurden nicht im Einzelnen analysiert.
- Offen: Befehlsparameter und Pfade sind an den betroffenen Stellen als „nicht bestätigt“ gekennzeichnet; Microsoft-Learn-Angaben stammen aus Suchtreffer-Auszügen vom 12.11.2026. Nichts davon wurde im Labor ausgeführt.
- README-Tabelle und Zähler (72 Kurse) wurden mit `python tools/build_prompts.py` erzeugt. Die übrigen Kurse P01 bis P71 sind unverändert.

## 2026-11-12 (Kurs P71 DHCP)

- Neu: Kurs P71 „DHCP-Grundlagen und -Betrieb (Windows-Server und ISC Kea)“ in `daten/kurse.json` (Priorität A, Gruppe Netzwerkdienste und Firewall, Repository `netzwerkdienste-uebungen`, Status Lehrplan erstellt) mit Prompt `prompts/P71-dhcp-grundlagen-und-betrieb.md` und Lehrplan `lehrplaene/P71-dhcp-grundlagen-und-betrieb.md` (12 Module, 116 UE; 10 Module Priorität 1 mit 96 UE, 2 Module Priorität 2 mit 20 UE).
- Kennzeichnung der Herkunft: Der Lehrplan ist **nicht** aus dem Prompt über die Gem entstanden, sondern direkt von Claude nach dem Aufbau der Grundanweisung geschrieben. Der Prompt wurde nachträglich der Vollständigkeit halber erzeugt. Die DHCP-Lücke ergab sich aus der Auswertung der Excel-Lehrpläne (2026-11-12): Ein eigener DHCP-Lehrplan lag nicht vor.
- Offen: Der Lehrplan ist von mir noch nicht geprüft. Die RFC-Adressen wurden nicht abgerufen (als „nicht geprüft“ markiert); Befehlsparameter, Paketnamen und Pfade sind an den betroffenen Stellen als „nicht bestätigt“ gekennzeichnet; die aktuell unterstützte Kea-Version ist vor dem Einsatz zu prüfen. Nichts davon wurde im Labor ausgeführt.
- README-Tabelle und Zähler (71 Kurse) wurden mit `python tools/build_prompts.py` erzeugt. Die übrigen Kurse P01 bis P70 sind unverändert.

## 2026-11-11 (Themen-Repositories für die Kurse)

- Neu: Felder `repo` (Themen-Repository, bei allen 70 Kursen) und `ordner` (Kursordner, nur bei gepushten Kursen) in `daten/kurse.json`. Die Zuordnung folgt dem Plan mit 14 Themen-Repositories; offen sind P47 bis P49 (vorläufig `it-betrieb-uebungen`) und die Trennung von Firewall und VPN.
- `status` von P01 (`netzwerkdienste-uebungen/dns-grundlagen`) und P02 (`windows-server-uebungen/dateidienste-dfs-druckserver`) auf „gepusht“. Beide sind ausgearbeitet und liegen auf GitHub; Windows-Befehle sind nicht im Labor ausgeführt (siehe Prüfvermerke in den Repositories).
- `tools/build_prompts.py`: neue Spalte „Repository“ in der Kurstabelle (gepusht = Link auf den Kursordner, sonst das geplante Repository), neue Tabelle „Zuordnung zu den Themen-Repositories“ (Markierungen `REPOS-START`/`REPOS-ENDE`), Prüfung, dass `repo` gesetzt ist und bei „gepusht“ auch `ordner`.
- README: Der von Hand gepflegte Abschnitt „Einordnung in die Profil-README“ (Gruppen 9 bis 13) ist ersetzt durch den erzeugten Abschnitt „Zuordnung zu den Themen-Repositories“. Die Gruppen 9 bis 13 sind damit hinfällig.
- `daten/rahmen.json`: Legende des Status „gepusht“ angepasst. `tools/umsetzung_anlegen.py`: Docstring P01-P52 auf P01-P70.

## 2026-11-09 (Kurse P53–P70, Einordnung in die Profil-README)

- Neu: 18 Kurse in `daten/kurse.json` (P53 bis P70) mit Prompts in `prompts/`: Container (P53), Storage unter Linux (P54, P55), Cloud-Plattformen und Azure (P56 bis P58), Windows-Server und Virtualisierung (P59 bis P61), IT-Sicherheit (P62 bis P64), Automatisierung und Logging (P65, P66), Datenbanken (P67, P68), IT-Betrieb (P69, P70). Status aller neuen Kurse: offen. Die Kurse sind ein Vorschlag des Autors zusammen mit Claude, die Inhalte der Prompts sind nicht aus einer Quelle belegt.
- Neu: Abschnitt „Einordnung in die Profil-README“ in der README (von Hand gepflegt): Zuordnung der Kurse zu den Gruppen 2, 5, 7 und den neuen Gruppen 9 bis 13.
- Die Kurse P01 bis P52 sind unverändert.

## 2026-11-09 (Übungsreihen E01–E06)

- Neu: `daten/uebungen.json` mit den sechs eigenen Übungsreihen E01–E06, in der Reihenfolge der Fächerübersicht: E01 `multi-site-hybrid-cloud-ai-sec-lab`, E02 `netzwerk-uebungen-packet-tracer`, E03 `ad-uebungen-benutzerverwaltung`, E04 `wlan-gaeste-netz-uebung`, E05 `veeam-backup-uebung`, E06 `usv-shutdown-uebung`. Handgepflegt sind Titel, Thema, Repository und der lokale Ordner; der Aufbau (Module, Einheiten, Teile, Schritte, Lernziele, Kontrollfragen, Skripte, Stellen mit „nicht bestätigt“ oder „sinngemäß“) wird aus den Dateien der Repositories gelesen.
- Neu: `tools/uebungen_einlesen.py` liest diesen Aufbau aus den lokalen Repository-Ordnern (Feld `lokal`, überschreibbar mit `--pfad E03=Ordner`) und schreibt ihn in `daten/uebungen.json`. Nach neuen Übungen in einem der Repositories: einlesen, dann `build_prompts.py`.
- Neu: Ordner `uebungen/` mit einer Seite je Reihe (erzeugt) und die dritte Tabelle „Die 6 Übungsreihen“ in der README.
- `tools/umsetzung_anlegen.py`: akzeptiert `E01`–`E06`. Die Modulordner heißen wie im Repository. Bei E02–E06 enthält die Checkliste Voraussetzungen, Teile mit Schritten, Skripte, Prüfbefehle, Lernziele, Kontrollfragen und Erweiterungen; das Protokoll hat einen Block je Teil; `befehle-nicht-bestaetigt.md` listet die Stellen mit „nicht bestätigt“ oder „sinngemäß“. Bei E01 (Steps statt Übungen) gibt es je Step einen Protokollblock mit dem Feld „Tatsächlich umgesetzt: ja / teilweise / nur dokumentiert“, damit im Lebenslauf nur Realisiertes als umgesetzt erscheint.
- Stand der Quellen beim Einlesen (2026-11-09): E01 14 Module mit 92 Einheiten (13 Module mit je 7 Steps und der Anhang); E02 nur Modul 1 mit Übung 01.1, die Module 2 bis 8 sind in den Modul-READMEs als geplant geführt; E03, E05, E06 je eine Übung, E04 zwei Übungen. Die Übungen E03–E06 stehen in ihren READMEs als „Entwurf“, ihre Befehle sind teils „nicht bestätigt“.

## 2026-11-09 (Fächer K01–K16)

- Neu: `daten/faecher.json` mit den 16 Fächern K01–K16 (Linux Essentials bis Unternehmensgründung) aus der Fächerübersicht (Excel) des Autors: Typ (Kern/Erweiterung), Bereich, Voraussetzung, Gesamtstunden, Module mit ca. Stunden und Feld `repository` (`repo`). Die Nummerierung folgt der Reihenfolge in der Excel-Datei. Die 16 Repository-Namen stammen aus der Fächerübersicht (alle auf GitHub gepusht) und sind als Links in der README-Tabelle und auf den Fach-Seiten eingetragen; `ad-uebungen-benutzerverwaltung` ist eine eigene Übungsreihe und nicht das Repository von K06.
- Neu: Ordner `faecher/` mit einer Modulübersicht je Fach (erzeugt). Die README zeigt eine zweite Tabelle „Die 16 Fächer“ (Zähler, Module, Stunden, Voraussetzung, Repository).
- `tools/build_prompts.py`: erzeugt `faecher/` und die zweite Tabelle (Markierungen `FAECHER-START`/`FAECHER-ENDE`); bricht ab bei doppelten IDs oder Modulnummern mit Lücken.
- `tools/umsetzung_anlegen.py`: akzeptiert jetzt auch `K01`–`K16`. Da für diese Fächer nur Modultitel und Stunden vorliegen, sind Checklisten und Protokolle schlanker (Skriptkapitel, Übungen, Lernziele, Kontrollfragen als Abhakpunkte ohne Einzelaufgaben); `befehle-nicht-bestaetigt.md` entfällt.
- Kennzeichnung der Änderung am Rohmaterial: In der Excel-Datei stehen die Modultitel ohne Umlaute („Pruefung“, „Qualitaet“). Sie wurden über eine feste Wortliste ergänzt (24 Wörter, z. B. Prüfung, Qualität, Gründung, Geräte, für, Verträge); „Vertrage“ in K16 Modul 11 wurde als „Verträge“ gelesen. Fachnamen und Stunden sind unverändert. Die Modulstunden sind in der Quelle gleichmäßig verteilt und gerundet; ihre Summe weicht bei einigen Fächern um unter eine Stunde von der Gesamtdauer ab (K02: 294 statt 294,5).
- Die Fächer K01–K16 haben keinen Status wie die Kurse P01–P52; ihr Fortschritt steht weiter im Excel-Stundenplan.

## 2026-11-08 (Bilder-Index)

- Neu: `tools/bilder_index.py`. Es liest alle Markdown-Dateien eines Ordners (Standard: `Umsetzung` neben dem Repository) und schreibt `bilder-index.md` mit allen verlinkten Bildern (Ordner, Datei, Abschnitt, Beschreibung, Größe, Link). Es meldet Bilder ohne Verlinkung, Links auf fehlende Bilder und Bilder über 1 MB. Bilder werden nicht verändert.

## 2026-11-08 (Umsetzungsordner)

- Neu: `tools/umsetzung_anlegen.py`. Es liest einen Lehrplan aus `lehrplaene/` und legt je Modul einen Ordner mit Checkliste (Voraussetzungen, Lerneinheiten, Praxisaufgaben, Lernziele, Kontrollfragen, Prüfpunkte), Protokollvorlage je Praxisaufgabe, Fehlerprotokoll und den Ablageordnern `screenshots/`, `notizen/`, `ausgaben/` an. Dazu eine Übersicht mit Fortschrittstabelle, `befehle-nicht-bestaetigt.md` (Stellen mit „nicht bestätigt“ in den Praxisaufgaben) und `99-abschluss/` mit Checkliste und Sammlung der Lehrplan-Korrekturen. Das Skript überschreibt nichts.
- Die Umsetzungsordner liegen bewusst außerhalb des Repositories (Standard: Ordner neben dem Repository), weil dort Screenshots und Notizen entstehen. Fertiges Material kommt später in ein eigenes Repository je Fach.

## 2026-11-08 (erste Lehrpläne im Repository)

- Neu: Ordner `lehrplaene/` mit den 16 geprüften Lehrplänen (P01–P05, P10, P12, P16, P30, P40–P46), unverändert aus der jeweiligen „Finalen Version“ übernommen, einschließlich Prüfvermerk und offener Punkte. Dateiname wie die Prompt-Datei (`PNN-<slug>.md`).
- Status von P41, P42, P43, P45 und P46 auf „Lehrplan erstellt“ gesetzt; damit stehen 16 von 52 Kursen auf „Lehrplan erstellt“.
- `tools/build_prompts.py`: Neue Spalte „Lehrplan“ in der Tabelle (Link, wenn die Datei in `lehrplaene/` liegt); das Skript bricht ab, wenn ein Kurs auf „Lehrplan erstellt“ steht, aber die Datei fehlt.
- `daten/rahmen.json`: Legende der Statuswerte angepasst. Ausarbeitungen zu Übungen kommen in eigene Repositories („aufbereitet“, „gepusht“).
- Lizenz: Die Lehrpläne stehen wie die Prompts unter CC BY 4.0 (`LICENSE-DOCS.md`, README). Die Frage zur Schutzfähigkeit der KI-erzeugten Tabellen „Lerneinheiten laut Lehrplan“ ist damit nicht rechtlich geklärt, nur die Lizenz des Repositories festgelegt.
- Hinweis: Befehle in den Lehrplänen, die als „nicht bestätigt“ markiert sind, wurden nicht ausgeführt. Das steht in den Prüfvermerken.

## 2026-11-08 (Status in der README erklärt)

- `tools/build_prompts.py` und `daten/rahmen.json`: Vor der Tabelle in der README stehen jetzt ein Zähler (Kurse je Status) und eine Legende zu den vier Statuswerten. Neu in `rahmen.json`: `status_legende`, das Skript bricht ab, wenn ein Statuswert keine Legende hat. Anlass: Aus der Tabelle ging nicht hervor, was „Lehrplan erstellt“ bedeutet und dass die fertigen Lehrpläne nicht im Repository liegen.

## 2026-11-08 (nach der Prüfung von P40 und P44)

- Prüfvermerk der Grundanweisung: Zu jedem der neun Punkte sind die gefundenen und korrigierten Fehler (Modul und Art) zu nennen, oder „keine gefunden“ mit einer konkreten Stichprobe. Ein Punkt ohne beides gilt als nicht geprüft. Anlass: Auch mit Denkaufwand „Hoch“ bewertete die Gem P16, P40 und P44 mit „erfüllt“, obwohl unter anderem Quellen fehlten, Lernziele keine Aufgabe hatten und die Windows-Installation im Labor nirgends geplant war.
- `tools/build_prompts.py`: Das Thema „Troubleshooting und Diagnosewerkzeuge“ wird nur noch bei Kursen mit technischem Labor an die Kernthemen angehängt. Betroffen und neu erzeugt: P40, P41, P43, P47, P48, P49, P51, P52 (Kurse mit „kein technisches Labor nötig“).
- ITIL bleibt bei Version 4 (P40).

## 2026-11-08 (nach den Prüfungen von P02, P03, P04 und P16)

- Selbstprüfung der Grundanweisung von sieben auf neun Punkte erweitert und als nummerierte Liste gesetzt. Der Prüfvermerk verlangt zu jedem Punkt die konkret geprüften Module; Fehler sind vor der Ausgabe zu korrigieren und nicht nur im Prüfvermerk zu nennen.
- Neu: Punkt 2 (jede genutzte Rolle, Software oder jedes Feature hat eine Installationsaufgabe); Punkt 3 (auch Algorithmen, Protokolle und Dateiformate stehen in den Quellen); Punkt 4 (Auswahlen aus frühen Modulen decken spätere Verwendungen ab, Voraussetzungen stehen vor der Aufgabe, die sie braucht); Punkt 5 (Lerneinheiten mit Praxistitel haben eine Aufgabe, Zahlen in Kontrollfragen passen zu den Einheiten); Punkt 6 (Pflichtmodule nennen kein optionales Modul als Voraussetzung); Punkt 8 (Internetphasen, Namen und Adressen im Labor-Setup, Übertragungsweg für Dateien); Punkt 9 (Befehle liefern das Ziel der Aufgabe, zerstörende Befehle stehen nach Zielprüfung und Prüfpunkt). Regel 1 verlangt, erwartete Ausgaben und Fehlercodes nur zu nennen, wenn sie sicher sind.
- Anlass: P02 bis P04 und P16 hatten alle Punkte mit „erfüllt“ bewertet. Gefunden wurden unter anderem ein Pflichtmodul, das von einem optionalen abhing, Software und Inhalte ohne Internet, undefinierte Hostnamen in URLs, ein Webserver, der erst nach seiner Verwendung entstand, eine Auswahl in Modul 3, die spätere Verwendungen nicht abdeckte, ein Zertifikat ohne SAN trotz SAN im CSR, ein falscher Fehlercode, Lerneinheiten ohne Aufgabe und eine Kontrollfrage mit drei statt vier Schutzzielen. P16 wurde mit Denkaufwand „Hoch“ erzeugt; das Fehlermuster blieb ähnlich.

## 2026-11-08 (nach dem Test mit P12)

- Selbstprüfung der Grundanweisung geschärft: Punkt 3 nennt auch Standards, Gesetze und Verordnungen (DSGVO, CVSS, CIS Benchmarks); Punkt 4 verlangt, dass erwartete Ergebnisse zu früheren Modulen passen und Zugangssperren vorher einen Ersatzzugang testen; Punkt 5 unterscheidet Praxisaufgabe (anwenden, konfigurieren) und Kontrollfrage (kennen, verstehen), verlangt Abdeckung jedes genannten Begriffs und verbietet, ein Pflichtlernziel nur in einem optionalen Modul zu prüfen; Punkt 7 nennt Software, die ohne Internet im isolierten Labor installiert werden muss. Anlass: Der Lehrplan P12 (IT-Sicherheit) hatte alle sieben Punkte mit „erfüllt“ bewertet, obwohl mehrere Lernziele ungeprüft waren (VPN, Patch-Management, Risikobewertung), DSGVO und CVSS in den Quellen fehlten, ein Webserver und die Software ohne Internet nie installiert wurden, SSH-Passwort-Login vor dem Schlüsseltest abgeschaltet wurde und der Nmap-Nachweis den Firewall-Regeln widersprach.

## 2026-11-08 (nach dem Test mit P05)

- Selbstprüfung der Grundanweisung: Punkt 6 um die Regel ergänzt, dass der Rückbau von Änderungen nie von einem optionalen Modul abhängt; neuer Punkt 7 (Voraussetzungen wie Domäne, Zertifikate, gemeinsamer Speicher oder zusätzliche Hosts müssen im Labor-Setup aufgebaut oder ausgeschlossen sein). Anlass: Der Hyper-V-Lehrplan (P05) nannte eine Domäne `lab.internal`, baute sie aber nie auf, verlangte aber eine Live-Migration, die ohne Domäne nicht möglich ist, und legte den Rückbau der Nested-Umgebung in ein optionales Modul. Der Prüfvermerk hatte dennoch alle Punkte mit „erfüllt“ bewertet.

## 2026-11-08 (nach dem Test mit P01)

- Selbstprüfung der Grundanweisung um Punkt 6 erweitert (einschränkende Einstellungen in späteren Modulen, angekündigte Szenarien vollständig, Lernziele im Labor machbar) und die Bewertung „teilweise erfüllt“ eingeführt. Anlass: Der zweite Test (P01) hatte alle Punkte mit „erfüllt“ bewertet, obwohl Modul 9 an früheren Lauschadressen und ACLs scheiterte und ein TSIG-Lernziel im Lab nicht machbar war.

## 2026-11-08 (Umbau auf Variablen-Form)

- Gem-Grundanweisung überarbeitet und als `gem/grundanweisung.md` ins Repository aufgenommen. Neu: Dokumentstruktur mit festen Überschriftsebenen, Zeile „Gesamt“ in der Master-Tabelle, Quellenregeln (Format, Verifikation, jede Norm und jeder RFC in der Liste), Labor-Setup mit „erforderlich“ und „optional“, Ausnahme für Cloud-Kurse (Test-Tenant) und für Kurse ohne technisches Labor, Hinweis, dass Scans nur gegen eigene Lab-VMs laufen, UE = 45 Minuten, Dateiname `lehrplan_<kursname>.md`, Selbstprüfung mit Prüfvermerk im Chat.
- Neue Vorlage `gem/vorlage-variablen.md`.
- Alle 52 Prompts auf die Variablen-Form umgebaut (Fokus-Technologien, Vorkenntnisse, Umfang, Kernthemen, Abgrenzung, Labor-Ressourcen, Zusätzliche Hinweise). Neue Felder `fokus` und `labor` in `daten/kurse.json`, das Feld `praxis` entfällt, `zielgruppe` steht nur noch in der Grundanweisung.

## 2026-11-08 (später am Tag)

- Repository öffentlich gestellt und im Profil verlinkt. `LICENSE` (MIT, Skript) und `LICENSE-DOCS.md` (CC BY 4.0, Texte) ergänzt, README um Abschnitte „Entstehung“ und „Lizenz“ erweitert.

## 2026-11-08

- Erste Fassung: 52 Prompts in 16 Themengebieten (Priorität A, B, C), erzeugt aus `daten/kurse.json`.
- Gemeinsamer Rahmen: Zielgruppe Auszubildende, Quereinsteiger und angehende Systemadministratoren/Systemtechniker (Österreich/EU); große Kurse etwa 12 Module und 100 bis 120 Stunden, kleine Kurse (Recht, IT-Betrieb, Zusatz, PC-Hardware) etwa 8 Module und 40 bis 60 Stunden.
- Gemeinsame Regeln in allen Prompts: keine erfundenen Fakten, Versionen oder Befehle; Unsicheres als „nicht bestätigt“; keine geschützten Texte oder Prüfungsfragen; eigene Szenarien mit `example.com`; Übungen nur in isolierten Umgebungen; Ausgabeformat gemäß Grundanweisung der Gem.
