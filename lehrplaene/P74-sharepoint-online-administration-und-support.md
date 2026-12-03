# Lehrplan: SharePoint Online: Administration und Support

| | |
|---|---|
| **Zielgruppe** | Angehende IT-Supporter und Admins, die SharePoint Online betreuen (Österreich/EU) |
| **Vorkenntnisse** | Konten und Gruppen in Microsoft 365; Grundlagen aus P75 empfohlen; für Modul 7 PowerShell-Grundlagen |
| **Gesamtumfang** | 8 Module, 48 UE zu 45 Minuten (36 Stunden) |
| **Fokus-Technologien** | SharePoint Online, SharePoint Admin Center, OneDrive-Synchronisation, SharePoint Online Management Shell |
| **Thematische Abgrenzung (Out of Scope)** | SharePoint Server (lokal), Entwicklung (SPFx), Power Platform, Purview-Compliance im Detail, Migrationen |

> Stand 03.12.2026: Entwurf, von AnsibleArtisan4711 noch nicht geprüft.

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen: Sites, Bibliotheken, Listen und Zusammenhänge | 1 | 5 |
| 2 | Sites anlegen und strukturieren | 1 | 6 |
| 3 | Berechtigungen | 1 | 8 |
| 4 | Freigeben und externer Zugriff | 1 | 7 |
| 5 | Dokumente: Versionen, Wiederherstellung, Metadaten | 1 | 6 |
| 6 | Synchronisation und typische Störungen | 1 | 6 |
| 7 | Admin Center, Speicher und PowerShell | 2 | 5 |
| 8 | Fehlersuche und Abschlussprojekt mit Support-Tickets | 1 | 5 |
| **Gesamt** | | Priorität 1: 7, Priorität 2: 1 | **48** |

Priorität 1 ist Pflicht, Priorität 2 Vertiefung. Kein Pflichtmodul setzt ein Modul mit Priorität 2 voraus.

### 2. Quellen

- Microsoft, „Permission levels in SharePoint“, <https://learn.microsoft.com/sharepoint/understanding-permission-levels>
- Microsoft, „Sharing and permissions in the SharePoint modern experience“, <https://learn.microsoft.com/sharepoint/modern-experience-sharing-permissions>
- Microsoft, „Planning your SharePoint hub sites“, <https://learn.microsoft.com/sharepoint/planning-hub-sites>
- Microsoft, „Manage sharing settings for SharePoint and OneDrive“, <https://learn.microsoft.com/sharepoint/turn-external-sharing-on-or-off>
- Microsoft, „Change the sharing settings for a site“, <https://learn.microsoft.com/sharepoint/change-external-sharing-site>
- Microsoft, „Restore deleted items from the site collection recycle bin“, <https://learn.microsoft.com/sharepoint/restore-deleted-items-from-site-collection-recycle-bin>
- Microsoft, „Version history limits“, <https://learn.microsoft.com/sharepoint/document-library-version-history-limits>
- Microsoft, „Manage site storage limits“, <https://learn.microsoft.com/sharepoint/manage-site-collection-storage-limits>
- Microsoft, „Troubleshoot sync issues“, <https://learn.microsoft.com/troubleshoot/sharepoint/sync/troubleshoot-sync-issues>
- Microsoft, „Create a site“, <https://learn.microsoft.com/sharepoint/create-site-collection>
- Microsoft, „Create a hub site“, <https://learn.microsoft.com/sharepoint/create-hub-site>
- Microsoft Support, „Restore a shared library“, <https://support.microsoft.com/en-us/sharepoint/documents-and-library/restore-a-shared-library>
- Microsoft Support, „Sync SharePoint and Teams files with your computer“, <https://support.microsoft.com/en-us/sharepoint/sync/sync-sharepoint-and-teams-files-with-your-computer>
- Microsoft Support, „Reset OneDrive“, <https://support.microsoft.com/de-de/office/zur%C3%BCcksetzen-von-onedrive-34701e00-bf7b-42db-b960-84905399050c>
- PnP PowerShell, Installation, Anmeldung und Cmdlet-Referenz, <https://pnp.github.io/powershell/>
- Microsoft, „Get started with SharePoint Online Management Shell“, <https://learn.microsoft.com/powershell/sharepoint/sharepoint-online/connect-sharepoint-online>

### 3. Labor-Setup & Rahmenbedingungen

- **erforderlich ab Modul 1:** Microsoft-365-Testtenant mit SharePoint-Online-Lizenzen und Testkonten (anna.test, bernd.test, ein externes Testpostfach, das dir gehört). Laufzeit und Kosten beim Anbieter prüfen.
- **erforderlich in Modul 6 und 7:** Windows-11-VM CL01 mit OneDrive-Client; für Modul 7 die SharePoint Online Management Shell.
- Für die Kommandozeile: SharePoint Online Management Shell und PnP PowerShell (PowerShell 7.4 oder neuer, eigene App-Registrierung im Testtenant).
- Für Aufgaben im Admin Center ist die Rolle SharePoint-Administrator im Testtenant nötig. Keinen produktiven Tenant verwenden; mandantenweite Einstellungen nur im Testtenant ändern.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen: Sites, Bibliotheken, Listen und Zusammenhänge

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Site, Bibliothek, Liste und Seite unterscheiden
    * erklären, wo Dateien aus Teams und OneDrive liegen
    * eine Site-Adresse und deren Zweck aus einem Ticket ableiten
* **Voraussetzungen:** keine Vormodule

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Bausteine: Site, Bibliothek, Liste, Seite | 2 |
| 1.2 | SharePoint, Teams und OneDrive | 2 |
| 1.3 | Rollen: Besitzer, Site-Administrator, SharePoint-Administrator | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Bausteine anfassen:** Lege in einer Test-Site eine Bibliothek „Angebote“ und eine Liste „Geräteausgabe“ mit fünf Einträgen an.
2. **Wo liegt die Datei?:** Teile eine Datei in einem Chat und lade eine in einen Team-Kanal. Finde beide über den Browser wieder und notiere die Adressen.
3. **Wer darf was?:** Erstelle eine Tabelle mit drei Rollen und je zwei Aufgaben, die nur diese Rolle (oder höher) erledigt.

#### Kontrollfragen

1. Worin unterscheiden sich Bibliothek und Liste?
2. Wo liegt eine in einem Chat geteilte Datei?
3. Wer registriert eine Hub-Site?

### Modul 2: Sites anlegen und strukturieren

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * zwischen Team-, Kommunikations- und Hub-Site begründet wählen
    * eine Struktur mit Hub-Site planen
    * Namen und Besitzer regeln
* **Voraussetzungen:** Modul 1

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Team- oder Kommunikationssite | 2 |
| 2.2 | Hub-Sites und Navigation | 2 |
| 2.3 | Benennung, Besitzer, Lebenszyklus | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Drei Anfragen:** Entscheide: (a) Projektteam mit acht Personen, (b) Richtlinienportal für alle, (c) Austausch mit einem Partner. Begründe und lege zwei davon an.
2. **Hub planen:** Zeichne für die Kranich Bürotechnik einen Hub „Intranet“ mit drei verbundenen Sites. Setze ihn um, falls dir die Rolle zur Verfügung steht. Prüfe mit bernd.test, was er sieht.
3. **Regelblatt:** Schreibe eine halbe Seite: Namensschema, mindestens zwei Besitzer, Prüfung ungenutzter Sites, wer neue Sites beantragt.

#### Kontrollfragen

1. Ändert eine Hub-Zuordnung Berechtigungen?
2. Wann eine Kommunikationssite?
3. Warum mindestens zwei Besitzer?

### Modul 3: Berechtigungen

* **Priorität:** 1
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Gruppen und Berechtigungsstufen erklären
    * Vererbung gezielt unterbrechen und wiederherstellen
    * für einen Benutzer nachvollziehen, warum er Zugriff hat oder nicht
* **Voraussetzungen:** Module 1 und 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Gruppen und Stufen | 3 |
| 3.2 | Vererbung und eindeutige Berechtigungen | 3 |
| 3.3 | Zugriffe prüfen und Anfragen bearbeiten | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Standardgruppen:** Ordne Besitzer, Mitglieder und Besucher ihren Stufen zu. Vergleiche die Verwaltung bei Teamsite und Kommunikationssite.
2. **Vertraulicher Ordner:** Fall: In „Angebote“ soll der Ordner „Kalkulation“ nur für anna.test sichtbar sein. Setze es um, teste mit bernd.test und stelle danach die Vererbung wieder her. Welche bessere Lösung schlägst du vor?
3. **Warum sieht er das?:** Fall: bernd.test sieht eine Datei, die er nicht sehen sollte. Nenne alle Wege, über die er Zugriff haben kann, und prüfe sie in dieser Reihenfolge.

#### Kontrollfragen

1. Was bedeutet unterbrochene Vererbung?
2. Wodurch kann ein Anwender unbemerkt die Vererbung unterbrechen?
3. Warum Gruppen statt Einzelrechte?
4. Wer genehmigt Zugriff?

### Modul 4: Freigeben und externer Zugriff

* **Priorität:** 1
* **Zeitaufwand:** 7 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Freigabestufen auf Organisations- und Site-Ebene erklären
    * den passenden Linktyp wählen
    * eine ausgegraute Freigabeoption eingrenzen
* **Voraussetzungen:** Modul 3

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Ebenen der Freigabeeinstellung | 2 |
| 4.2 | Linktypen und Gäste | 3 |
| 4.3 | Freigabeprobleme und Widerruf | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Vier Stufen:** Stelle in einer Tabelle dar: Anyone, Neue und vorhandene Gäste, Vorhandene Gäste, Nur Personen in der Organisation. Lies die aktuelle Einstellung des Testtenants und einer Test-Site.
2. **Gast einladen:** Teile aus einer Test-Site eine Datei mit deinem externen Testpostfach als Gast. Dokumentiere, was der Empfänger tun muss und was im Verzeichnis erscheint.
3. **„Der Knopf ist grau“:** Stelle den Fall nach (Site auf „nur Organisation“) und beschreibe die Prüfreihenfolge. Entziehe danach den Zugriff des Gasts vollständig.

#### Kontrollfragen

1. Welcher Wert gilt bei Abweichung zwischen Organisation und Site?
2. Warum sind Anyone-Links riskant?
3. Wer darf eine Lockerung der Freigabe entscheiden?

### Modul 5: Dokumente: Versionen, Wiederherstellung, Metadaten

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * frühere Versionen und gelöschte Elemente wiederherstellen
    * Versionsgrenzen erklären
    * Spalten und Ansichten statt tiefer Ordner nutzen
* **Voraussetzungen:** Modul 1

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Versionen und Versionsgrenzen | 2 |
| 5.2 | Zweistufiger Papierkorb und gelöschte Sites | 2 |
| 5.3 | Metadaten und Ansichten | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Alter Stand:** Ändere eine Datei dreimal und stelle Version 1 wieder her. Lies nach, was die Einstellung „Automatisch“ für Versionsgrenzen bezweckt.
2. **Papierkorbstufen:** Lösche eine Datei, entferne sie auch aus dem ersten Papierkorb und stelle sie aus der zweiten Stufe wieder her. Berechne für eine am 01.12. gelöschte Datei die Frist.
3. **Spalten statt Ordner:** Baue in „Angebote“ die Spalten Kunde und Status und eine Ansicht „offen“.

#### Kontrollfragen

1. Wie lange ist Gelöschtes laut Microsoft Learn wiederherstellbar?
2. Wer sieht die zweite Papierkorbstufe?
3. Warum Metadaten statt tiefer Ordner?

### Modul 6: Synchronisation und typische Störungen

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * eine Bibliothek synchronisieren und den Status beurteilen
    * häufige Ursachen für Synchronisationsfehler prüfen
    * eine Synchronisation ohne Datenverlust neu einrichten
* **Voraussetzungen:** Module 1 und 5

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Synchronisieren oder Verknüpfung | 2 |
| 6.2 | Fehlerursachen: Namen, Pfade, Rechte, Sperren, Anmeldung | 2 |
| 6.3 | Neu einrichten ohne Datenverlust | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Einrichten:** Synchronisiere „Angebote“ auf CL01 und vergleiche mit einer Verknüpfung zu OneDrive.
2. **Fehler nachstellen:** Erzeuge einen Konflikt mit einer Textdatei und prüfe einen sehr langen Pfad. Prüfe außerdem, ob für die Bibliothek das Synchronisieren erlaubt ist.
3. **Neustart der Synchronisation:** Beende die Synchronisation der Bibliothek, benenne den alten Ordner um und richte neu ein.

#### Kontrollfragen

1. Was passiert beim Beenden der Synchronisation mit den Dateien?
2. Warum fehlt manchmal die Schaltfläche zum Synchronisieren?
3. Was sicherst du vor jedem Neuaufbau?

### Modul 7: Admin Center, Speicher und PowerShell

* **Priorität:** 2
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Sites, Speicher und Freigabestufen im Admin Center prüfen
    * Speicherprobleme eingrenzen
    * mit PowerShell lesend auswerten
* **Voraussetzungen:** Module 2 und 4; PowerShell-Grundlagen

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Aktive und gelöschte Sites | 1 |
| 7.2 | Speicher und Limits | 2 |
| 7.3 | Lesende Auswertung mit PowerShell | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Überblick:** Notiere aus „Aktive Websites“ für drei Sites: Besitzer, Speicher, Freigabestufe.
2. **Site voll:** Fall: Eine Site meldet zu wenig Speicher. Beschreibe Prüfungen und Optionen.
3. **Bericht ohne Änderung:** Verbinde dich und exportiere eine Liste:

#### Kontrollfragen

1. Welcher Befehl stellt die Verbindung her?
2. Vergrößert ein höheres Site-Limit den Mandantenspeicher?
3. Warum zuerst nur Get-Befehle?

### Modul 8: Fehlersuche und Abschlussprojekt mit Support-Tickets

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * SharePoint-Tickets systematisch eingrenzen
    * Lösung und Übergabe dokumentieren
* **Voraussetzungen:** Module 1 bis 6

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Vorgehen: Wer, was, wo, seit wann | 1 |
| 8.2 | Ticketbearbeitung | 3 |
| 8.3 | Dokumentation und Übergabe | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Fragenblatt:** Erstelle ein einseitiges Aufnahmeblatt für SharePoint-Tickets.
2. **Vier Tickets:** Bearbeite: (T1) „Zugriff verweigert“ auf einen Teamordner; (T2) externer Kunde kann Link nicht öffnen; (T3) gestern gelöschter Ordner; (T4) Datei synchronisiert nicht. Je Ticket: Hypothesen, Prüfschritte, Lösung.
3. **Abschlussdokument:** Schreibe zu T1 einen Wissensartikel und zu einem Fall eine Eskalation an die SharePoint-Administration.

#### Kontrollfragen

1. Was erfragst du zuerst?
2. Wann eskalierst du?
3. Warum ein Wissensartikel?
