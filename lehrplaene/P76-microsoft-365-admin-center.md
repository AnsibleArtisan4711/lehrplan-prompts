# Lehrplan: Microsoft-365-Admin-Center

| | |
|---|---|
| **Zielgruppe** | IT-Support und angehende Microsoft-365-Administration (Österreich/EU) |
| **Vorkenntnisse** | Sicherer Umgang mit dem Browser; Begriffe Benutzer, Gruppe und Lizenz |
| **Gesamtumfang** | 9 Module, 40 UE zu 45 Minuten (30 Stunden) |
| **Fokus-Technologien** | Microsoft 365, Entra, Exchange, SharePoint, Teams, Defender, Purview, Service health, Usage reports |
| **Thematische Abgrenzung (Out of Scope)** | Intune (P29), Conditional Access (A08), vertiefte Exchange-Administration (P37), SharePoint-Verwaltung (P74), Anwendersupport am Gerät (P75), Zertifizierungsvorbereitung (A12) |

> Stand 04.12.2026: Entwurf, von AnsibleArtisan4711 noch nicht geprüft.

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Orientierung, Rollen und Regeln | 1 | 4 |
| 2 | Microsoft 365 Admin Center | 1 | 6 |
| 3 | Entra Admin Center | 1 | 6 |
| 4 | Exchange Admin Center | 1 | 4 |
| 5 | SharePoint Admin Center | 1 | 4 |
| 6 | Teams Admin Center | 1 | 3 |
| 7 | Defender und Purview | 2 | 3 |
| 8 | Betrieb und Monitoring | 1 | 6 |
| 9 | Fallstudien aus dem Support | 1 | 4 |
| **Gesamt** | | Priorität 1: 8, Priorität 2: 1 | **40** |

Priorität 1 ist Pflicht, Priorität 2 Vertiefung. Kein Pflichtmodul setzt ein Modul mit Priorität 2 voraus.

### 2. Quellen

- Microsoft, „About admin roles in the Microsoft 365 admin center“, <https://learn.microsoft.com/microsoft-365/admin/add-users/about-admin-roles>
- Microsoft, „Overview of the Microsoft 365 admin center“, <https://learn.microsoft.com/microsoft-365/admin/admin-overview/admin-center-overview>
- Microsoft, „Restore-MgDirectoryDeletedItem“, <https://learn.microsoft.com/powershell/module/microsoft.graph.identity.directorymanagement/restore-mgdirectorydeleteditem>
- Microsoft, „Microsoft Entra data retention“, <https://learn.microsoft.com/entra/identity/monitoring-health/reference-reports-data-retention>
- Microsoft, „How to download logs in Microsoft Entra ID“, <https://learn.microsoft.com/entra/identity/monitoring-health/howto-download-logs>
- Microsoft, „Microsoft Entra licensing“, <https://learn.microsoft.com/entra/fundamentals/licensing>
- Microsoft, „Message trace in the Exchange admin center“, <https://learn.microsoft.com/exchange/monitoring/trace-an-email-message/message-trace-modern-eac>
- Microsoft, „Get-MessageTraceDetailV2“, <https://learn.microsoft.com/powershell/module/exchangepowershell/get-messagetracedetailv2>
- Microsoft, „Manage mail flow rules in Exchange Online“, <https://learn.microsoft.com/exchange/security-and-compliance/mail-flow-rules/manage-mail-flow-rules>
- Microsoft, „Configure email forwarding for a mailbox“, <https://learn.microsoft.com/exchange/recipients/user-mailboxes/email-forwarding>
- Microsoft, „Manage sites in the SharePoint admin center“, <https://learn.microsoft.com/sharepoint/manage-sites-in-new-admin-center>
- Microsoft, „Manage sharing settings for SharePoint and OneDrive“, <https://learn.microsoft.com/sharepoint/turn-external-sharing-on-or-off>
- Microsoft, „Change the sharing settings for a site“, <https://learn.microsoft.com/sharepoint/change-external-sharing-site>
- Microsoft, „Get started with SharePoint Online Management Shell“, <https://learn.microsoft.com/powershell/sharepoint/sharepoint-online/connect-sharepoint-online>
- Microsoft, „Manage Teams with Microsoft Teams PowerShell“, <https://learn.microsoft.com/microsoftteams/teams-powershell-managing-teams>
- Microsoft, „Get-CsTeamsMeetingPolicy“, <https://learn.microsoft.com/powershell/module/microsoftteams/get-csteamsmeetingpolicy>
- Microsoft, „Manage meeting and events policies in Microsoft Teams“, <https://learn.microsoft.com/microsoftteams/meeting-policies-overview>
- Microsoft, „Search the audit log“, <https://learn.microsoft.com/purview/audit-search>
- Microsoft, „Audit log search in the Microsoft Defender portal“, <https://learn.microsoft.com/defender-office-365/audit-log-search-defender-portal>
- Microsoft, „Learn about auditing solutions in Microsoft Purview“, <https://learn.microsoft.com/purview/audit-solutions-overview>
- Microsoft, „Track new and changed features in the Message center“, <https://learn.microsoft.com/microsoft-365/admin/manage/message-center>
- Microsoft, „How to check Microsoft 365 service health“, <https://learn.microsoft.com/microsoft-365/enterprise/view-service-health>
- Microsoft, „Reports show anonymous user names“, <https://learn.microsoft.com/troubleshoot/microsoft-365/admin/miscellaneous/reports-show-anonymous-user-name>
- Microsoft, „Get-MgServiceAnnouncementHealthOverview“, <https://learn.microsoft.com/powershell/module/microsoft.graph.devices.serviceannouncement/get-mgserviceannouncementhealthoverview>
- Microsoft, „Get-MgReportOffice365ActiveUserDetail“, <https://learn.microsoft.com/powershell/module/microsoft.graph.reports/get-mgreportoffice365activeuserdetail>
- Microsoft, „Connect to all Microsoft 365 services in a single PowerShell window“, <https://learn.microsoft.com/microsoft-365/enterprise/connect-to-all-microsoft-365-services-in-a-single-windows-powershell-window>

### 3. Labor-Setup & Rahmenbedingungen

- **Microsoft-365-Testtenant** mit einem Administratorkonto und zwei Testkonten (`test-user01`, `test-user02`). Laufzeit und Kosten von Testzugängen vor dem Start beim Anbieter prüfen.
- Lizenzen mit Postfach, SharePoint und Teams für die Testkonten, soweit vorhanden. Ohne Lizenz sind einzelne Schritte nur zu beschreiben.
- Windows-PC mit Webbrowser und PowerShell; Module siehe Werkzeuge einrichten.
- Im produktiven Tenant: **nur lesen**. Änderungen ausschließlich an eigenen Testobjekten mit dem Präfix `test-`; keine mandantenweiten Einstellungen ändern.

## B. Detaillierter Modulaufbau

### Modul 1: Orientierung, Rollen und Regeln

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * die Admin Center benennen und ihrem Dienst zuordnen
    * für eine Aufgabe eine Rolle mit möglichst wenigen Rechten wählen
    * ein Admin Center sicher öffnen und darin eine Seite finden
* **Voraussetzungen:** keine Vormodule

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Dienste und ihre Admin Center | 1 |
| 1.2 | Rollen und geringste Rechte | 1 |
| 1.3 | Navigation und Suche | 1 |
| 1.4 | Test- und Produktivtenant, Notfallkonto, Dokumentation | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Admin-Center-Landkarte:** Öffne jedes angebotene Admin Center einmal und lege eine Tabelle an: Name, Adresse, Zweck, drei Menüpunkte, mit deiner Lizenz nutzbar (ja, nein, unklar).
2. **Rollen ansehen:** Stelle fest, wer in deinem Tenant Globaler Administrator ist, ohne etwas zu ändern.
3. **Rolle zur Aufgabe:** Ordne diesen fünf Aufgaben die Rolle mit den geringsten Rechten zu und begründe: (a) Kennwort einer Mitarbeiterin zurücksetzen, (b) Nutzungsbericht lesen, (c) neuer Mitarbeiterin eine Lizenz geben, (d) alle Einstellungen für eine Prüfung ansehen, (e) neuen Benutzer anlegen.
4. **Regeln für das eigene Arbeiten:** Schreibe eine halbe Seite „Meine Regeln im Admin Center“: Was ändere ich im Produktivtenant nie? Wie heißen Testobjekte? Wie dokumentiere ich? Was darf in keinem Screenshot stehen? Wozu braucht es ein Notfallkonto?

#### Kontrollfragen

1. Was darf ein Global Reader nicht?
2. Warum soll es wenige Globale Administratoren geben?
3. Wie erreichst du ein Admin Center, dessen Adresse du nicht kennst?

### Modul 2: Microsoft 365 Admin Center

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Benutzer anlegen, bearbeiten, löschen und wiederherstellen
    * Lizenzstände lesen und eine Lizenz zuweisen
    * Gruppentypen unterscheiden und die wichtigsten Seiten finden
* **Voraussetzungen:** Modul 01

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Startseite, Navigation, Hilfe und Supportanfrage | 1 |
| 2.2 | Benutzer anlegen, bearbeiten, löschen, wiederherstellen | 2 |
| 2.3 | Lizenzen und Abrechnung lesen | 1 |
| 2.4 | Gruppentypen und freigegebene Postfächer | 1 |
| 2.5 | Organisationseinstellungen und Domänen (nur lesen) | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Navigation und Hilfe:** Finde fünf Seiten über die Suche im Admin Center und beschreibe, wie du eine Supportanfrage stellen würdest (ohne sie abzusenden).
2. **Lebenslauf eines Testkontos:** Lege `test-user01` an, setze das Kennwort zurück, lösche das Konto und stelle es wieder her. Räume am Ende des Kurses auf.
3. **Lizenzübersicht:** Erstelle eine Übersicht: Produkt, gekaufte, zugewiesene und freie Lizenzen. Nur lesen. Wenn eine Lizenz frei ist (Testtenant), weise sie `test-user01` zu und entferne sie wieder.
4. **Gruppe anlegen und vergleichen:** Lege eine Sicherheitsgruppe `test-gruppe01` an, füge `test-user01` hinzu, vergleiche die angebotenen Gruppentypen und lösche die Gruppe wieder. Beschreibe, wann ein freigegebenes Postfach besser passt.
5. **Organisation und Domänen:** Lies die Domänen und drei organisationsweite Einstellungen. Ändere nichts.

#### Kontrollfragen

1. Worin unterscheiden sich Microsoft-365-Gruppe und Sicherheitsgruppe?
2. Was passiert mit einem gelöschten Benutzer?
3. Wo siehst du freie Lizenzen?

### Modul 3: Entra Admin Center

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Benutzer, Gruppen, Rollen, Anmeldemethoden und Geräte im Entra Admin Center finden
    * eine fehlgeschlagene Anmeldung in den Sign-in logs nachvollziehen
    * Änderungen im Verzeichnis über die Audit logs belegen
* **Voraussetzungen:** Modul 02

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Benutzer, Gruppen, Rollen im Verzeichnis | 1 |
| 3.2 | Anmeldemethoden, MFA, Security Defaults (nur lesen) | 1 |
| 3.3 | Geräte: registriert und eingebunden | 1 |
| 3.4 | Sign-in logs lesen und filtern | 2 |
| 3.5 | Audit logs lesen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Zwei Sichten auf dasselbe Konto:** Vergleiche `test-user01` im Microsoft 365 und im Entra Admin Center: Welche Angaben gibt es nur an einer Stelle?
2. **Anmeldeschutz ansehen:** Stelle fest, ob Security Defaults eingeschaltet sind und welche Anmeldemethoden `test-user01` registriert hat. Ändere nichts.
3. **Geräte einordnen:** Vergleiche die Geräteliste in Entra mit dem Zustand deines Test-PCs.
4. **Fehlanmeldung nachvollziehen:** Melde `test-user01` einmal absichtlich mit falschem Kennwort an, suche den Eintrag in den Sign-in logs und notiere Zeit, Anwendung, Status und Fehlergrund.
5. **Änderung belegen:** Suche in den Audit logs, wann und von wem `test-user01` angelegt wurde.

#### Kontrollfragen

1. Was ist der Unterschied zwischen Sign-in log und Audit log?
2. Welche Rolle genügt mindestens zum Lesen der Protokolle?
3. Was bedeutet „Microsoft Entra registered“ gegenüber „joined“?

### Modul 4: Exchange Admin Center

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Empfängertypen unterscheiden und Postfächer finden
    * Postfachberechtigungen und Weiterleitungen prüfen
    * den Weg einer Nachricht mit Message trace verfolgen
* **Voraussetzungen:** Modul 02; für die Übungen Exchange-Administratorrechte

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Empfängertypen | 1 |
| 4.2 | Postfachberechtigungen und Weiterleitungen | 1 |
| 4.3 | Message trace | 1 |
| 4.4 | Mailflussregeln (nur lesen) | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Empfängerübersicht:** Erstelle eine Tabelle der Empfängertypen deines Tenants mit Anzahl, Zweck und Lizenzbedarf (Lizenzbedarf bei Microsoft nachlesen).
2. **Freigegebenes Postfach und Rechte:** Lege ein Testpostfach `test-info` an, gib `test-user01` Full Access und prüfe danach, wo Weiterleitungen sichtbar wären. Räume auf.
3. **Nachricht verfolgen:** Sende eine Testnachricht an ein eigenes Testpostfach und verfolge sie mit Message trace. Halte Status und Zeitpunkte fest.
4. **Regeln lesen und Fall durchdenken:** Lies die vorhandenen Mailflussregeln (nichts ändern) und schreibe zum Fall „Die Rechnung des Lieferanten kam nicht an“ deine Prüfreihenfolge auf.

#### Kontrollfragen

1. Welche Ergebnisse kann ein Message trace zeigen?
2. Wann ist ein freigegebenes Postfach sinnvoller als ein Verteiler?
3. Warum sind Weiterleitungen nach außen ein Risiko?

### Modul 5: SharePoint Admin Center

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Sites mit Besitzern, Speicher und Aktivität überblicken
    * Berechtigungen einer Site prüfen
    * Freigabeeinstellungen von Organisation und Site beurteilen
* **Voraussetzungen:** Modul 02

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Websiteübersicht, Besitzer, Vorlagen | 1 |
| 5.2 | Berechtigungen auf Site-Ebene | 1 |
| 5.3 | Externe Freigabe: Organisation und Site | 1 |
| 5.4 | Speicher und OneDrive | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Sites inventarisieren:** Erstelle eine Liste der Sites: Zweck, Besitzer, Speicher, letzte Aktivität. Nur lesen.
2. **Test-Site und Leserecht:** Lege eine Test-Site an, gib `test-user01` Leserecht, prüfe es und lösche die Site wieder.
3. **Freigabeeinstellungen lesen:** Lies die Freigabeeinstellungen der Organisation und einer Site und erkläre sie in eigenen Worten. Nichts ändern.

#### Kontrollfragen

1. Wer ist für eine Site verantwortlich?
2. Kann eine Site offener freigeben als die Organisation?
3. Wo siehst du den Speicherverbrauch?

### Modul 6: Teams Admin Center

* **Priorität:** 1
* **Zeitaufwand:** 3 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Teams mit Besitzern und Mitgliedern finden
    * organisationsweite Vorgaben von eigenen Richtlinien unterscheiden
    * bei Teams-Problemen den richtigen Ort für die Prüfung wählen
* **Voraussetzungen:** Modul 02

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Teams verwalten, Besitzer und Mitglieder | 1 |
| 6.2 | Organisationsweite Vorgaben und eigene Richtlinien | 1 |
| 6.3 | Fehlersuche: Benutzer, Besprechung, Anrufqualität | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Teams und Besitzer:** Liste alle Teams mit Besitzern und markiere solche mit nur einem oder keinem Besitzer.
2. **Richtlinien vergleichen:** Vergleiche die globale Besprechungsrichtlinie mit einer weiteren (nur lesen).
3. **Fall: Gast kann nicht beitreten:** Schreibe auf, wo du in welcher Reihenfolge prüfst, wenn eine externe Person nicht an einer Besprechung oder einem Team teilnehmen kann. Prüfe dabei einen Testbenutzer.

#### Kontrollfragen

1. Was ist der Unterschied zwischen organisationsweiter Vorgabe und eigener Richtlinie?
2. Warum braucht ein Team zwei Besitzer?
3. Welche anderen Admin Center sind bei Teams-Problemen beteiligt?

### Modul 7: Defender und Purview

* **Priorität:** 2
* **Zeitaufwand:** 3 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * die Aufgaben von Defender und Purview unterscheiden
    * im Überwachungsprotokoll nach einer Aktivität suchen
    * erkennen, welche Funktionen mit der vorhandenen Lizenz nutzbar sind
* **Voraussetzungen:** Module 03 und 04

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Defender: Orientierung, Meldungen, Quarantäne | 1 |
| 7.2 | Purview: Überwachung und Aufbewahrung | 1 |
| 7.3 | Lizenzgrenzen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Portale durchsehen:** Gehe beide Portale durch und markiere je Menüpunkt: nutzbar, Lizenz fehlt, unklar. Nichts aktivieren, keine Testversion starten.
2. **Im Überwachungsprotokoll suchen:** Suche nach den Aktivitäten, mit denen du in Modul 05 die Test-Site oder in Modul 02 ein Testkonto verwaltet hast.
3. **Lizenzgrenzen belegen:** Gleiche drei „unklar“ markierte Punkte mit den Dienstbeschreibungen von Microsoft ab.

#### Kontrollfragen

1. Welches Portal öffnest du bei einer verdächtigen E-Mail, welches bei einer Aufbewahrungsfrage?
2. Worin unterscheidet sich das Purview-Audit von den Entra-Protokollen?
3. Woran erkennst du eine fehlende Lizenz?

### Modul 8: Betrieb und Monitoring

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Störungen und Hinweise im Service health lesen
    * Beiträge im Message center bewerten und Fristen erkennen
    * Nutzungsdiagramme lesen und benennen, was sie nicht aussagen
    * aus den Beobachtungen eine nächste Aktion ableiten
* **Voraussetzungen:** Module 02 und 03

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Service health: Incidents, Advisories, Verlauf | 1 |
| 8.2 | Message center: Kategorien, Fristen, Einstellungen | 1 |
| 8.3 | Usage reports: Zeiträume, aktive Benutzer, Export | 2 |
| 8.4 | Datenschutz in Berichten | 1 |
| 8.5 | Wochenroutine und Protokoll | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Service health auswerten:** Werte aktuelle Meldungen und den Verlauf aus: betroffener Dienst, Dauer, Auswirkung auf deine Organisation.
2. **Message center bewerten:** Wähle drei Beiträge und entscheide je: nichts tun, beobachten, handeln (bis wann).
3. **Nutzung lesen:** Vergleiche einen Bericht über 7 und 30 Tage und beschreibe den Verlauf in drei Sätzen. Nenne auch, was das Diagramm nicht aussagt.
4. **Datenschutz in Berichten:** Prüfe, ob Namen verborgen sind, und schreibe auf, unter welchen Bedingungen man sie sichtbar machen dürfte. Nicht ändern.
5. **Wochenroutine:** Führe die Routine zweimal im Abstand von einer Woche durch.

#### Kontrollfragen

1. Wo steht eine ungeplante Störung, wo eine geplante Änderung?
2. Warum erscheint die Aktivität von heute noch nicht im Bericht?
3. Warum bleiben Namen standardmäßig verborgen?

### Modul 9: Fallstudien aus dem Support

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * eine Störungsmeldung dem richtigen Admin Center zuordnen
    * den Prüfweg vom Allgemeinen zum Einzelnen gehen
    * Ergebnis, Lösung und Übergabe nachvollziehbar dokumentieren
* **Voraussetzungen:** Module 01 bis 06 und 08

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Fall: Anmeldung | 1 |
| 9.2 | Fall: E-Mail | 1 |
| 9.3 | Fall: Teamdateien | 1 |
| 9.4 | Fall: „Bei uns geht gar nichts“ | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **„Ich kann mich nicht anmelden“:** `test-user02` meldet: „Seit heute früh komme ich nicht mehr hinein.“
2. **„Meine E-Mail kommt nicht an“:** Eine Person wartet auf eine Nachricht von `test-user01`.
3. **„Ich komme nicht auf die Teamdateien“:** Eine Person sieht die Dateien eines Teams nicht.
4. **„Bei uns geht gar nichts“:** Eine Abteilungsleitung meldet, dass „alles steht“. Du hast keine weiteren Angaben.

#### Kontrollfragen

1. Was prüfst du, bevor du bei einem einzelnen Benutzer suchst?
2. Wann übergibst du?
3. Was darf in einem Ticket nicht stehen?
