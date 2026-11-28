# Lehrplan: Microsoft 365 Administrator (MS-102)

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Netzwerktechnik (DNS, IP), im Umgang mit Windows und der Befehlszeile und mit Identitäten (Benutzer, Gruppen); Erfahrung mit Microsoft 365 ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 114 UE (zu 45 Minuten; 85,5 Stunden) |
| **Fokus-Technologien** | Architektur, Lizenzen und Rollen, Identität mit Entra ID, Zugriffsschutz, Microsoft 365 Apps und Clientbereitstellung, Exchange Online, SharePoint Online und OneDrive, Teams, Endpoint Management, Security Operations, Compliance und Information Protection, Monitoring und Betrieb sowie Automatisierung, Migration, Kosten und Wiederanlauf mit einem Abschlussprojekt (ohne Prüfungsfragen) |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die Microsoft-Dokumentation und kein Prüfungsmaterial. **Es lief kein Microsoft 365, kein Entra ID, kein Exchange Online, kein Intune, kein Defender, kein Purview und kein PowerShell.** Die Übungsskripte sind **Python-Modelle mit erfundenen Daten** (Rechnungen, Entscheidungsregeln, Prüflisten, einzelne echte Auswertungen von Textdateien) und zeigen Prinzipien; sie sind **nicht auf Microsoft 365 ausgeführt**. Aussagen zu Funktionen, Namen, Lizenzen und Grenzwerten von Microsoft sind Fachwissen und **nicht bestätigt**. Ob die Prüfung MS-102 in dieser Form aktuell angeboten wird und welche Themen sie enthält, wurde **nicht geprüft**. Das Ausprobieren in einem Testtenant ist in den Aufgaben als optionaler Teil beschrieben. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Microsoft 365 Administrator: Architektur und Rollen | 1 | 8 |
| 2 | Identität mit Microsoft Entra ID | 1 | 10 |
| 3 | Zugriffsschutz und Conditional Access | 1 | 10 |
| 4 | Microsoft 365 Apps und Clientbereitstellung | 2 | 8 |
| 5 | Exchange Online Administration | 1 | 10 |
| 6 | SharePoint Online und OneDrive | 1 | 10 |
| 7 | Microsoft Teams Administration | 2 | 8 |
| 8 | Endpoint Management und Gerätebetrieb | 1 | 10 |
| 9 | Security Operations und Defender XDR | 1 | 10 |
| 10 | Compliance, Information Protection und Governance | 1 | 10 |
| 11 | Monitoring, Troubleshooting und Betrieb | 2 | 8 |
| 12 | Automation, Migration, Kosten und BCDR | 2 | 12 |
| **Gesamt** | 12 Module | 8 × Priorität 1, 4 × Priorität 2 | **114** |

**Priorität 1** (Pflicht) sind die Module 1, 2, 3, 5, 6, 8, 9 und 10 (78 UE). **Priorität 2** (empfohlen) sind die Module 4, 7, 11 und 12 (36 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Microsoft 365 Administrator (MS-102)“ (Kopie; Original unverändert) mit 12 Modulen, 96 Einheiten, 114 UE. Es wurde **keine externe Quelle** (Microsoft Learn, Prüfungsbeschreibung, Handbücher) gelesen. Aussagen zu Funktionen, Namen und Lizenzen sind Fachwissen und **nicht bestätigt**; Zahlen, Preise und Namen sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitentitel sind im Excel schematisch formuliert; die Aufgaben konkretisieren sie. Die Einheit „Prüfungsprofil und Skills“ (Modul 1) ist als eigene Aufgabenlandkarte ohne Prüfungsgewichte umgesetzt.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3. Für den optionalen Teil der Aufgaben ist ein Microsoft-365-Testtenant sinnvoll (Testbenutzer, Testlizenzen, Testdomäne); er wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/ms12` und räumen am Ende auf. Das Lernmodell für Modul 3 steht in `ca_model.py`.

**Nicht ausgeführt:** Alles, was Microsoft 365, Entra ID, Exchange Online, SharePoint, Teams, Intune, Defender, Purview, Graph, PowerShell und das Bereitstellungswerkzeug für Office betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Microsoft 365 Administrator: Architektur und Rollen

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Aufgabenbereiche eines Microsoft-365-Administrators ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Lizenzpläne und Servicepläne vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Aufgaben nach minimalen Rechten einer Rolle zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Domänen und DNS-Einträge prüfen und ein Benennungsmuster anwenden.
* **Voraussetzungen:** Grundkenntnisse DNS.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | MS-102 Prüfungsprofil und Skills: Prüfungsbereiche und Gewichtung einordnen; Typische Admin-Szenarien erkennen | 1 |
| 1.2 | Microsoft 365 Tenant-Grundlagen: Tenant-Struktur, Regionen und Dienste verstehen; Admin Center sicher navigieren | 1 |
| 1.3 | Lizenzmodelle und Servicepläne: Microsoft 365 Pläne vergleichen; Servicepläne gezielt aktivieren oder deaktivieren | 1 |
| 1.4 | Admin Center Uebersicht: Microsoft 365, Entra, Exchange, Teams und Purview Center unterscheiden | 1 |
| 1.5 | Rollen und Least Privilege: Rollenmodell und RBAC erklären; Privilegien nach Aufgaben trennen | 1 |
| 1.6 | Hybrid- und Cloud-Architektur: Cloud-only, Hybrid Identity und Koexistenz unterscheiden | 1 |
| 1.7 | Namensräume und Domains: Custom Domains, DNS-Anforderungen und Verifikation planen | 1 |
| 1.8 | Governance-Baseline: Standards für Benennung, Rollen, Gruppen und Lifecycle definieren | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Aufgabenlandkarte und Tenant (Einheiten 1.1 und 1.2):** Führe `bash architektur.sh` aus. Lies Schritt 1 und 2 und ordne die Aufgabenbereiche den Modulen dieses Kurses zu. Beschreibe, was ein Tenant ist, und ergänze die Landkarte um einen eigenen Bereich.
2. **Lizenzen und Admin-Center (Einheiten 1.3 und 1.4):** Lies Schritt 3 und 4. Nenne die Servicepläne von „Standard“ ohne Teams und ordne eine eigene Aufgabe dem passenden Portal zu. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Rollen und Architekturvarianten (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6. Begründe, warum die Rolle „Globaler Administrator“ nur für „Rollen vergeben“ im Beispiel nötig ist, und ordne drei Firmen den Varianten Cloud-only und Hybrid zu.
4. **Domänen und Governance (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8. Nenne den fehlenden DNS-Eintrag und die Namen, die nicht dem Schema entsprechen. Entwirf ein eigenes Benennungsmuster.

#### Kontrollfragen

1. Was verbindet die Dienste in einem Tenant?
2. Was unterscheidet die Pläne im Beispiel?
3. Warum wenige globale Administratoren?
4. Wann braucht man Hybrid mit Koexistenz?

### Modul 2: Identität mit Microsoft Entra ID

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Massenimporte vor dem Lauf prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende befristete und abgelaufene Rollen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Synchronisationsverfahren vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Joiner-Mover-Leaver-Aufgaben ordnen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Benutzer- und Gruppenverwaltung: Benutzer, Kontakte und Gruppen verwalten; Dynamische Gruppen konzeptionell nutzen | 1,25 |
| 2.2 | Entra ID Rollen: Administrative Rollen zuordnen; Privileged Identity Management einordnen | 1,25 |
| 2.3 | Authentifizierungsmethoden: Password Hash Sync, Pass-through und Federation vergleichen | 1,25 |
| 2.4 | Self-Service Password Reset: SSPR planen, aktivieren und testen | 1,25 |
| 2.5 | MFA-Grundlagen: MFA-Methoden bewerten; Registrierungskampagnen planen | 1,25 |
| 2.6 | Identity Protection: Risky Users und Sign-in Risk verstehen | 1,25 |
| 2.7 | Lifecycle-Prozesse: Joiner, Mover, Leaver Prozesse abbilden | 1,25 |
| 2.8 | Hybrid Identity Betrieb: Entra Connect Health und Synchronisationsfehler einordnen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Benutzerimport und Rollen (Einheiten 2.1 und 2.2):** Führe `bash identitaet.sh` aus. Lies Schritt 1 und 2. Nenne die Fehler beim Import und beschreibe, warum die Rolle von `cem` ein Befund ist.
2. **Synchronisation und Selbstbedienung (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4. Vergleiche die drei Verfahren und nenne die Voraussetzung der Selbstbedienung im Beispiel. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Registrierung und Risiko (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6. Rechne die Quoten nach und sortiere die Meldungen nach der Regel des Skripts.
4. **Lebenszyklus und Fehler (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8. Beschreibe die Aufgaben beim Austritt in der richtigen Reihenfolge und ordne die Synchronisationsfehler ihren Ursachen zu.

#### Kontrollfragen

1. Wie viele Zeilen des Imports sind in Ordnung?
2. Was bedeutet „aktiv bis“ bei einer Rolle?
3. Wann ist Selbstbedienung zum Zurücksetzen im Beispiel möglich?
4. Was gehört zum Austritt?

### Modul 3: Zugriffsschutz und Conditional Access

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Signale, Bedingungen und Controls unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Sicherheitsstandardeinstellungen gegen Richtlinien abwägen.
  * Nach Abschluss dieses Moduls kann der Lernende Notfallkonten in Richtlinien berücksichtigen.
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinien im Bericht-Modus testen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Conditional Access Architektur: Signale, Bedingungen, Grant Controls und Session Controls erklären | 1,25 |
| 3.2 | MFA-Strategien: MFA risikobasiert und benutzerfreundlich planen | 1,25 |
| 3.3 | Security Defaults vs. CA: Einsatzgrenzen und Wechselwirkungen verstehen | 1,25 |
| 3.4 | Named Locations und Gerätestatus: Standorte, Plattformen und Compliance-Signale verwenden | 1,25 |
| 3.5 | Break-Glass Konten: Notfallkonten sicher erstellen und überwachen | 1,25 |
| 3.6 | Session Controls: App-Enforced Restrictions und Sign-in Frequency einsetzen | 1,25 |
| 3.7 | Policy Testing: What-if Tool und Report-only Modus nutzen | 1,25 |
| 3.8 | Troubleshooting CA: Blockierte Anmeldungen mit Sign-in Logs analysieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Architektur und MFA-Strategie (Einheiten 3.1 und 3.2):** Führe `bash zugriffsschutz.sh` aus. Lies Schritt 1 und 2 und beschreibe das Ergebnis mit und ohne MFA. Rechne die Aufforderungen nach.
2. **Standardeinstellungen, Orte und Geräte (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Erkläre, wann Sicherheitsstandardeinstellungen genügen, und beschreibe die Wirkung der Richtlinie je Adresse und Gerät. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Notfallkonten und Sitzung (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Nenne die Richtlinien, in denen Notfallkonten fehlen, und rechne die Aufforderungen je Intervall nach.
4. **Test und Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Beschreibe den Unterschied zwischen Bericht-Modus und Durchsetzung und lies die blockierte Anmeldung im Protokoll.

#### Kontrollfragen

1. Wann gibt das Modell „Anforderung offen“?
2. Was senkt die Zahl der Aufforderungen?
3. Warum Notfallkonten ausnehmen?
4. Was ändert der Bericht-Modus?

### Modul 4: Microsoft 365 Apps und Clientbereitstellung

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Desktop-, Web- und mobile Apps unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende eine Bereitstellungskonfiguration als Datei lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Update-Kanäle und Ringe planen.
  * Nach Abschluss dieses Moduls kann der Lernende Add-ins nach Signatur und Herkunft bewerten.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Microsoft 365 Apps Architektur: Apps for Enterprise, Web Apps und mobile Apps unterscheiden | 1 |
| 4.2 | Office Deployment Tool: Konfigurationsdateien erstellen; Installation automatisieren | 1 |
| 4.3 | Update-Kanäle: Current, Monthly Enterprise und Semi-Annual bewerten | 1 |
| 4.4 | Cloud Policy Service: Office-Richtlinien zentral verwalten | 1 |
| 4.5 | Add-ins und Makros: Sicherheitsrisiken und Governance festlegen | 1 |
| 4.6 | Intune App Deployment: Apps zuweisen und Installationsstatus prüfen | 1 |
| 4.7 | Activation und Shared Computer: Aktivierungsszenarien für VDI und Shared Devices planen | 1 |
| 4.8 | Client-Troubleshooting: Installationslogs, Aktivierung und Updatefehler analysieren | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Architektur und Konfigurationsdatei (Einheiten 4.1 und 4.2):** Führe `bash clientbereitstellung.sh` aus. Lies Schritt 1 und 2. Lies im Skript den Aufbau der XML-Datei und beschreibe die Elemente. Ändere den Kanal im Skript und führe es erneut aus.
2. **Kanäle und Richtlinien (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Beschreibe, warum ein Pilotring vor dem breiten Ring sinnvoll ist, und nenne die fehlende Einstellung.
3. **Add-ins und Zuweisung (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Begründe, warum das alte Makro-Tool zu prüfen ist, und rechne die Anteile nach. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
4. **Gemeinsame Geräte und Fehlersuche (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Beschreibe das Verfahren für virtuelle Desktops und schreibe die Prüfreihenfolge für „App meldet nicht lizenziert“ auf.

#### Kontrollfragen

1. Wozu eine Konfigurationsdatei?
2. Welcher Kanal liefert am seltensten Funktionsupdates?
3. Wann gilt ein Add-in als unbedenklich im Beispiel?
4. Wann ist die Aktivierung für gemeinsam genutzte Geräte nötig?

### Modul 5: Exchange Online Administration

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Empfängerarten und Postfachtypen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Transportregeln und ihre Reihenfolge lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Delegation mit minimalen Rechten prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Kopfzeilen einer Nachricht auswerten.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Exchange Admin Center: Empfänger, Organisation und Mailflow verwalten | 1,25 |
| 5.2 | Postfachtypen: User, Shared, Room und Equipment Mailboxes unterscheiden | 1,25 |
| 5.3 | Mailflow und Connectors: Accepted Domains, Connectors und Transport Rules konfigurieren | 1,25 |
| 5.4 | Anti-Spam und Anti-Malware: Defender for Office 365 Schutzfunktionen einordnen | 1,25 |
| 5.5 | Exchange RBAC: Rollen und Role Groups sicher delegieren | 1,25 |
| 5.6 | Archivierung und Aufbewahrung: Online Archive und Retention-Anforderungen umsetzen | 1,25 |
| 5.7 | Migration und Koexistenz: Cutover, Staged, Hybrid und IMAP Migration unterscheiden | 1,25 |
| 5.8 | Exchange Troubleshooting: Message Trace, NDRs und Quarantine analysieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Empfänger und Postfachtypen (Einheiten 5.1 und 5.2):** Führe `bash exchange.sh` aus. Lies Schritt 1 und 2 und nenne den Konflikt bei den Adressen und die Zuordnung der Postfachtypen.
2. **Mailfluss und Schutz (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Erkläre, warum die dritte Nachricht zwei Regeln auslöst, und ordne die Bewertungen den Aktionen zu. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Rollen, Archiv und Migration (Einheiten 5.5 und 5.6):** Lies Schritt 5 bis 7. Beschreibe die Rollengruppe, die zu prüfen ist, und das Verfahren je Firmengröße im Modell.
4. **Kopfzeilen und Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 8. Lies die Kopfzeilen der erzeugten Datei selbst und beschreibe den Weg der Nachricht und den Befund. Ändere das Ergebnis der Prüfung auf `spf=pass` und beschreibe die Folge.

#### Kontrollfragen

1. Was ist der Konflikt in Schritt 1?
2. Welche Regel greift bei „VERTRAULICH Preise“ an eine fremde Adresse?
3. Welche Rollengruppe ist zu weit gefasst?
4. Was zeigt `spf=fail`?

### Modul 6: SharePoint Online und OneDrive

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Websites, Hubs und Bibliotheken strukturieren.
  * Nach Abschluss dieses Moduls kann der Lernende Berechtigungen mit eindeutigen Rechten bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Freigabeebenen gegen Vorgaben prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende den Lebenszyklus von Websites planen.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | SharePoint Architektur: Sites, Hubs, Libraries und Lists strukturieren | 1,25 |
| 6.2 | OneDrive Verwaltung: Provisionierung, Sync und Speicherlimits steuern | 1,25 |
| 6.3 | Berechtigungsmodell: SharePoint-Gruppen, M365-Gruppen und direkte Rechte vergleichen | 1,25 |
| 6.4 | External Sharing: Freigabeebenen und Gastzugriff absichern | 1,25 |
| 6.5 | Information Architecture: Metadaten, Content Types und Navigation planen | 1,25 |
| 6.6 | Sync Client Betrieb: Known Folder Move und Sync-Fehler beheben | 1,25 |
| 6.7 | Site Lifecycle: Erstellung, Klassifizierung und Archivierung steuern | 1,25 |
| 6.8 | Governance und Reports: Site Usage, Sharing Reports und Richtlinien nutzen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Struktur und Speicher (Einheiten 6.1 und 6.2):** Führe `bash sharepoint.sh` aus. Lies Schritt 1 und 2 und zeichne den Baum. Nenne den Benutzer über der Grenze.
2. **Berechtigungen und Freigabe (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Erkläre, warum `cem` die Bibliothek nicht sieht, und nenne die Websites mit zu offener Freigabe. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Metadaten und Synchronisation (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Beschreibe den Vorteil von Metadaten und nenne die Dateien, die den Abgleich stören.
4. **Lebenszyklus und Berichte (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Nenne die Websites, die zur Archivierung zu prüfen sind, und rechne die Anteile nach.

#### Kontrollfragen

1. Warum sieht `cem` die Bibliothek nicht?
2. Welche Freigabe ist zu offen?
3. Welche Zeichen stören die Synchronisation im Beispiel?
4. Wann wird archiviert?

### Modul 7: Microsoft Teams Administration

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Teams, Kanäle und Gruppen einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinienzuweisung und Vorrang erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Besprechungs- und Nachrichtenrichtlinien prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Gesprächsqualität bewerten.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Teams Architektur: Teams, Channels, Chats und Microsoft 365 Groups verbinden | 1 |
| 7.2 | Teams Admin Center: Benutzer, Teams und Richtlinien verwalten | 1 |
| 7.3 | Meeting Policies: Lobby, Recording, Transcription und Content Sharing steuern | 1 |
| 7.4 | Messaging Policies: Chat, Giphy, externe Kommunikation und Moderation konfigurieren | 1 |
| 7.5 | Guest und External Access: Gastzugriff und Federation sicher unterscheiden | 1 |
| 7.6 | Apps in Teams: App Permission Policies und Setup Policies nutzen | 1 |
| 7.7 | Teams Phone Grundlagen: Calling Plans, Direct Routing und Operator Connect einordnen | 1 |
| 7.8 | Teams Troubleshooting: Call Quality Dashboard und Benutzerdiagnose verwenden | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Architektur und Richtlinien (Einheiten 7.1 und 7.2):** Führe `bash teams.sh` aus. Lies Schritt 1 und 2 und beschreibe, welche Richtlinie je Benutzer gilt und welche Annahme das Modell trifft.
2. **Besprechungen und Nachrichten (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Nenne die Abweichung der Besprechungsrichtlinie und beschreibe die drei Nachrichtenprofile.
3. **Gäste und Apps (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Erkläre den Unterschied zwischen Gast und externem Zugriff und begründe die Entscheidung bei der unbekannten App. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
4. **Telefonie und Qualität (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Ordne die Szenarien den Anschlussarten zu und bewerte die Messwerte.

#### Kontrollfragen

1. Welche Richtlinie hat `cem`?
2. Welche Besprechungseinstellung weicht ab?
3. Was ist der Unterschied zwischen Gast und externem Zugriff?
4. Warum ist Heimarbeit „prüfen“?

### Modul 8: Endpoint Management und Gerätebetrieb

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende MDM und MAM unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Enrollment-Verfahren nach Szenario wählen.
  * Nach Abschluss dieses Moduls kann der Lernende Compliance- und Profilkonflikte erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Updateringe planen.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Intune Grundlagen: MDM/MAM, Enrollment und Mandantenanbindung verstehen | 1,25 |
| 8.2 | Enrollment Methoden: Windows Autopilot, Company Portal und Bulk Enrollment vergleichen | 1,25 |
| 8.3 | Compliance Policies: Gerätezustand messen und CA-Signale liefern | 1,25 |
| 8.4 | Configuration Profiles: Einstellungen per Settings Catalog bereitstellen | 1,25 |
| 8.5 | Endpoint Security Baselines: Hardening für Windows Endpoints anwenden | 1,25 |
| 8.6 | Windows Update for Business: Ringe, Deadlines und Safeguards planen | 1,25 |
| 8.7 | App Protection Policies: Unternehmensdaten auf mobilen Geräten schützen | 1,25 |
| 8.8 | Endpoint Troubleshooting: Device Actions, Logs und Sync-Status analysieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Verwaltungsarten und Enrollment (Einheiten 8.1 und 8.2):** Führe `bash endpoint.sh` aus. Lies Schritt 1 und 2 und ordne drei Geräte der passenden Verwaltungsart und dem Verfahren zu.
2. **Compliance und Profile (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Nenne die Gründe der nicht konformen Geräte und den Konflikt der Profile. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Baseline und Updates (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Nenne die Abweichung von der Vorlage und rechne die Summe der Ringe nach.
4. **App-Schutz und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Nenne die fehlende Einstellung und schreibe die Prüfreihenfolge für „Profil wird nicht angewendet“ auf.

#### Kontrollfragen

1. Wann reicht App-Schutz?
2. Warum ist `mac-03` nicht konform?
3. Was ist der Konflikt in Schritt 4?
4. Wie viele Geräte umfassen die Ringe?

### Modul 9: Security Operations und Defender XDR

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Maßnahmen nach Nutzen und Aufwand ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende verdächtige Adressen nach Merkmalen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Meldungen zu Vorfällen zusammenfassen.
  * Nach Abschluss dieses Moduls kann der Lernende einfache Abfragen formulieren.
* **Voraussetzungen:** Modul 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Microsoft Secure Score: Risiken priorisieren und Verbesserungsmassnahmen ableiten | 1,25 |
| 9.2 | Defender for Office 365: Safe Links, Safe Attachments und Anti-Phishing steuern | 1,25 |
| 9.3 | Defender for Endpoint: Onboarding, EDR und Exposure Management einordnen | 1,25 |
| 9.4 | Defender for Identity: Identitätsbasierte Angriffe erkennen | 1,25 |
| 9.5 | Defender for Cloud Apps: Shadow IT, OAuth Apps und Session Controls überblicken | 1,25 |
| 9.6 | Incident Queue: Alerts korrelieren und Incidents triagieren | 1,25 |
| 9.7 | Hunting Grundlagen: KQL-Grundlagen für einfache Abfragen verstehen | 1,25 |
| 9.8 | Hardening Playbooks: Standardmassnahmen für Admins, Mail und Endpoints definieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Sicherheitsbewertung und Links (Einheiten 9.1 und 9.2):** Führe `bash sicherheit.sh` aus. Lies Schritt 1 und 2. Ordne die Maßnahmen nach dem Verhältnis und nenne die Gründe der Linkbefunde.
2. **Endpunkte und Identitätsangriffe (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Rechne die Anteile nach und beschreibe die Regel für den Alarm. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Cloud-Apps und Vorfälle (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Begründe, warum der Vorfall von `anna` hohe Priorität hat.
4. **Abfragen und Härtung (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Erkläre die Abfrage und ergänze die Härtungsliste um eine Maßnahme.

#### Kontrollfragen

1. Welche Maßnahme steht im Beispiel oben?
2. Warum ist die Adresse mit „lab-example“ verdächtig?
3. Wann gibt es einen Alarm?
4. Was tut `summarize` im Beispiel?

### Modul 10: Compliance, Information Protection und Governance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Anforderungen Compliance-Lösungen zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Muster für Datenverlust verstehen.
  * Nach Abschluss dieses Moduls kann der Lernende Aufbewahrungsfristen berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Ausnahmen mit Nachweis verwalten.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Microsoft Purview Portal: Compliance-Lösungen und Rollen überblicken | 1,25 |
| 10.2 | Sensitivity Labels: Klassifizierung und Schutz für Dateien, Mails und Sites planen | 1,25 |
| 10.3 | DLP Policies: Datenabfluss in Exchange, SharePoint, OneDrive und Teams verhindern | 1,25 |
| 10.4 | Retention Labels und Policies: Aufbewahrung und Löschung regelbasiert steuern | 1,25 |
| 10.5 | eDiscovery Grundlagen: Cases, Holds, Searches und Exports einordnen | 1,25 |
| 10.6 | Audit und Activity Explorer: Aktivitäten nachvollziehen und Untersuchungen unterstützen | 1,25 |
| 10.7 | Insider Risk Uebersicht: Risikoszenarien und Datenschutzgrenzen verstehen | 1,25 |
| 10.8 | Compliance Governance: Richtlinien, Ausnahmeprozesse und Nachweise dokumentieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Lösungen und Bezeichnungen (Einheiten 10.1 und 10.2):** Führe `bash compliance.sh` aus. Lies Schritt 1 und 2 und ordne drei Anforderungen den Lösungen zu. Beschreibe die Wirkung der Stufen.
2. **Datenverlust und Aufbewahrung (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Beschreibe, wie die Muster in Schritt 3 wirken und warum die erste Zeile zwei Treffer hat. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **eDiscovery und Protokoll (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Schreibe den Ablauf eines Falls in eigenen Worten auf und filtere das Protokoll nach einer anderen Aktion.
4. **Insider-Risiken und Governance (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Nenne die fehlende Voraussetzung und die Befunde im Register.

#### Kontrollfragen

1. Warum hat die erste Zeile in Schritt 3 zwei Treffer?
2. Was ist der Zweck des Holds im Ablauf?
3. Welche Voraussetzung fehlt bei Insider-Risiken?
4. Welche Ausnahme ist ein Befund?

### Modul 11: Monitoring, Troubleshooting und Betrieb

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Dienstmeldungen nach Auswirkung bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Protokolle systematisch lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Qualitätskennzahlen berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Betriebshandbücher mit Pflichtfeldern aufbauen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Service Health und Message Center: Störungen bewerten und Aenderungen planen | 1 |
| 11.2 | Admin Reports: Nutzung, Aktivität und Adoption auswerten | 1 |
| 11.3 | Audit Logs: Benutzer- und Adminaktionen nachvollziehen | 1 |
| 11.4 | Sign-in Logs: Authentifizierungsprobleme systematisch analysieren | 1 |
| 11.5 | Mailflow Diagnose: Message Trace und Headeranalyse anwenden | 1 |
| 11.6 | Teams Diagnose: Meetings, Calls und Netzwerkqualität auswerten | 1 |
| 11.7 | SharePoint/OneDrive Fehlerbilder: Sync, Berechtigungen und Sharing-Probleme strukturieren | 1 |
| 11.8 | Operational Runbooks: Standardabläufe für Incidents und Changes erstellen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Dienstzustand und Berichte (Einheiten 11.1 und 11.2):** Führe `bash betrieb.sh` aus. Lies Schritt 1 und 2 und ordne die Meldungen. Rechne die Aktivität nach.
2. **Überwachungs- und Anmeldeprotokoll (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Nenne die doppelte Aktion und beschreibe die Fehlerhäufigkeit. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Nachrichten und Besprechungen (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Lies die Zählung der Nachrichtenzustände und rechne den Anteil schlechter Gespräche nach.
4. **Fehlerbilder und Handbuch (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Ordne die Fehlerbilder und ergänze das fehlende Feld im Betriebshandbuch.

#### Kontrollfragen

1. Wann legt man einen Vorfall an?
2. Welche Aktion wurde doppelt ausgeführt?
3. Wie hoch ist der Anteil schlechter Gespräche bei Heimarbeit?
4. Welches Pflichtfeld fehlt im Handbuch?

### Modul 12: Automation, Migration, Kosten und BCDR

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 12 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Abfrageergebnisse als JSON lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Aufgaben wiederholbar mit Protokoll gestalten.
  * Nach Abschluss dieses Moduls kann der Lernende Migrationsschritte nach Abhängigkeiten ordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Lücken zwischen Anforderungen und Wiederherstellungsfristen erkennen.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | PowerShell für Microsoft 365: Exchange Online, Teams und Graph Module einsetzen | 1,5 |
| 12.2 | Microsoft Graph Grundlagen: API-Konzepte, Berechtigungen und einfache Abfragen verstehen | 1,5 |
| 12.3 | Automation Patterns: Wiederholbare Admin-Aufgaben skripten und protokollieren | 1,5 |
| 12.4 | IaC und Policy-as-Code Grundlagen: Konfigurationen versionieren und nachvollziehbar machen | 1,5 |
| 12.5 | Migration Planning: Identität, Mail, Dateien, Teams und Endpoints planen | 1,5 |
| 12.6 | Kosten- und Lizenzoptimierung: Lizenznutzung analysieren und Servicepläne optimieren | 1,5 |
| 12.7 | Backup und BCDR Konzepte: Native Recovery, Aufbewahrung und Drittanbieteroptionen vergleichen | 1,5 |
| 12.8 | Abschlussprojekt MS-102: End-to-End Betriebs- und Sicherheitskonzept für einen Tenant erstellen | 1,5 |

#### Praxisaufgaben (Hands-on Lab)

1. **Skripte und Abfragen (Einheiten 12.1 und 12.2):** Führe `bash automation.sh` aus. Lies Schritt 1 und 2 und beschreibe die Struktur der JSON-Antwort. Ändere einen Wert und lies erneut.
2. **Wiederholbarkeit und Soll gegen Ist (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Beschreibe das Protokoll und nenne die Abweichung. Optional (nicht ausgeführt): Wiederhole das in einem Microsoft-365-Testtenant und vergleiche.
3. **Migration und Kosten (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Erkläre die Reihenfolge und rechne die Kosten nach.
4. **Wiederherstellung und Abschlussprojekt (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Nenne die Lücke bei den Fristen und plane die offenen Kapitel des Abschlusskonzepts.

#### Kontrollfragen

1. Warum steht „Identität“ am Anfang der Migration?
2. Wie hoch sind die Kosten ungenutzter Lizenzen im Beispiel?
3. Wo ist die Lücke bei den Fristen?
4. Was ist die Abweichung in Schritt 4?
