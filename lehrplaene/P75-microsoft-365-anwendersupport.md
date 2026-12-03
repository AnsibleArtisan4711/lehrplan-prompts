# Lehrplan: Microsoft-365-Anwendersupport

| | |
|---|---|
| **Zielgruppe** | Angehende IT-Supporter im 1st und 2nd Level (Österreich/EU) |
| **Vorkenntnisse** | Windows-Grundlagen, Benutzerkonten und Gruppen; IP- und DNS-Grundbegriffe |
| **Gesamtumfang** | 8 Module, 45 UE zu 45 Minuten (33,75 Stunden) |
| **Fokus-Technologien** | Microsoft 365 Apps, Outlook, Microsoft Teams, OneDrive, Lizenzen, Anmeldung |
| **Thematische Abgrenzung (Out of Scope)** | Tenant-Aufbau, Exchange-Administration (P37), Intune (P29), SharePoint-Berechtigungen und -Verwaltung (P74), MFA-Einführung (A10) |

> Stand 03.12.2026: Entwurf, von AnsibleArtisan4711 noch nicht geprüft.

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Support-Grundlagen: Dienste, Rollen und Dienststatus | 1 | 5 |
| 2 | Konten, Lizenzen und Anmeldung | 1 | 6 |
| 3 | Microsoft 365 Apps: Aktivierung, Updates, Reparatur | 1 | 6 |
| 4 | Outlook und Postfächer | 1 | 6 |
| 5 | Microsoft Teams | 1 | 6 |
| 6 | OneDrive und Synchronisation | 1 | 5 |
| 7 | Mobile Geräte und Sicherheitsfälle | 1 | 5 |
| 8 | Abschlussprojekt: Ticket-Tag bei der Kranich Bürotechnik | 1 | 6 |
| **Gesamt** | | Priorität 1: 8, Priorität 2: 0 | **45** |

Priorität 1 ist Pflicht, Priorität 2 Vertiefung. Kein Pflichtmodul setzt ein Modul mit Priorität 2 voraus.

### 2. Quellen

- Microsoft, „How to check Microsoft 365 service health“, Stand nicht geprüft, <https://learn.microsoft.com/microsoft-365/enterprise/view-service-health>
- Microsoft, „Check the license and activation status for Microsoft 365 Apps“, <https://learn.microsoft.com/microsoft-365-apps/licensing-activation/vnextdiag>
- Microsoft, „Reset activation state for Microsoft 365 Apps“, <https://learn.microsoft.com/troubleshoot/microsoft-365-apps/activation/reset-activation-state>
- Microsoft, „Architecture changes in new Outlook“, <https://learn.microsoft.com/microsoft-365-apps/outlook/administration/architecture-changes-new-outlook>
- Microsoft, „Shared mailboxes“, <https://learn.microsoft.com/exchange/collaboration/shared-mailboxes/shared-mailboxes>
- Microsoft, „Clear the Teams client cache“, <https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/clear-teams-cache>
- Microsoft, „Troubleshoot sync issues“ (OneDrive/SharePoint), <https://learn.microsoft.com/troubleshoot/sharepoint/sync/troubleshoot-sync-issues>
- Microsoft, „Restore deleted items from the site collection recycle bin“, <https://learn.microsoft.com/sharepoint/restore-deleted-items-from-site-collection-recycle-bin>

### 3. Labor-Setup & Rahmenbedingungen

- **erforderlich ab Modul 1:** Microsoft-365-Testtenant mit mindestens drei Testkonten (support1, anna.test, bernd.test) und Lizenzen für Exchange Online, Teams, OneDrive und Desktop-Apps. Laufzeit und Kosten von Testzugängen vor dem Start beim Anbieter prüfen.
- **erforderlich ab Modul 2:** eine Windows-11-VM (CL01, Edition Pro oder Enterprise) mit Internetzugang; kein Zugriff auf das Produktivnetz nötig.
- Keinen produktiven Tenant verwenden. Wenn nur der eigene Tenant zur Verfügung steht: ausschließlich Testkonten, keine mandantenweiten Einstellungen ändern.

## B. Detaillierter Modulaufbau

### Modul 1: Support-Grundlagen: Dienste, Rollen und Dienststatus

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * die Dienste Exchange Online, Teams, OneDrive und SharePoint und ihr Zusammenspiel erklären
    * ein Ticket mit den nötigen Angaben aufnehmen
    * zwischen Störung beim Anbieter, im Konto und am Gerät unterscheiden
* **Voraussetzungen:** keine Vormodule

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Dienste und ihr Zusammenspiel | 2 |
| 1.2 | Ticketaufnahme und Eingrenzung nach Ebene (Dienst, Konto, Gerät, Netz) | 2 |
| 1.3 | Dienststatus und Admin-Rollen im Support | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Landkarte der Dienste:** Zeichne, wo diese vier Dinge liegen: eine E-Mail, eine Datei in einem Chat, eine Datei in einem Team-Kanal, die eigene Arbeitsdatei in OneDrive.
2. **Ticket aufnehmen:** Meldung: „Bei mir geht Microsoft nicht.“ Formuliere sechs Rückfragen und eine Eingrenzungsreihenfolge.
3. **Dienststatus prüfen:** Öffne im Admin Center den Bereich Health > Service health mit support1. Notiere, welche Rolle dafür genügt hat, und was du tust, wenn du dich nicht anmelden kannst.

#### Kontrollfragen

1. Warum prüfst du zuerst den Dienststatus?
2. Was sagt dir, dass etwas im Browser funktioniert, in der App aber nicht?
3. Warum braucht der 1st Level keine globale Administratorrolle?

### Modul 2: Konten, Lizenzen und Anmeldung

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Lizenz- und Kontozustand eines Benutzers prüfen
    * Anmeldeprobleme systematisch eingrenzen
    * den Gerätestatus mit dsregcmd auslesen
* **Voraussetzungen:** Modul 1

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Lizenzen und Dienstpläne prüfen | 2 |
| 2.2 | Kennwort, Sperre, abgemeldete Sitzungen | 2 |
| 2.3 | Gespeicherte Anmeldedaten und Gerätestatus | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Fehlende Lizenz nachstellen:** Entziehe anna.test eine Lizenz (nur im Testtenant), beobachte das Verhalten in Web-Apps, weise sie wieder zu. Dokumentiere Verzögerung und Meldungen.
2. **Anmeldeproblem eingrenzen:** Fall: bernd.test kann sich seit heute nicht anmelden. Schreibe eine Prüfliste und setze das Kennwort mit Änderungszwang zurück. Wie stellst du vorher die Identität fest?
3. **Gerätestatus lesen:** Führe auf CL01 `dsregcmd /status` aus. Notiere AzureAdJoined, DomainJoined und EnterpriseJoined. Sieh dir in der Anmeldeinformationsverwaltung die Einträge zu Office an, ohne sie zu löschen.

#### Kontrollfragen

1. Warum fragst du nie nach dem Kennwort?
2. Was bewirkt das Widerrufen von Sitzungen?
3. Welche drei Werte aus dsregcmd zeigen die Art der Geräteanbindung?

### Modul 3: Microsoft 365 Apps: Aktivierung, Updates, Reparatur

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * den Aktivierungsstatus prüfen
    * bei Startproblemen in sinnvoller Reihenfolge vorgehen
    * entscheiden, wann eine Reparatur gerechtfertigt ist
* **Voraussetzungen:** Modul 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Aktivierung und Lizenzstatus am Gerät | 2 |
| 3.2 | Startprobleme und Add-ins | 2 |
| 3.3 | Updatekanal, Reparatur, Neuinstallation | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Status auslesen:** Führe im Installationsordner (`C:\Program Files\Microsoft Office\Office16`) `.\vnextdiag.ps1 -action list` aus und erkläre die Ausgabe. Entferne nichts.
2. **Word startet nicht:** Schreibe eine Reihenfolge von fünf Schritten vom harmlosesten zum eingreifendsten. Starte Word einmal im abgesicherten Modus (`winword /safe`, im Labor prüfen).
3. **Reparaturentscheidung:** Vergleiche Schnell- und Onlinereparatur: Dauer, Internetbedarf, Risiko. Was kündigst du der Anwenderin vorher an?

#### Kontrollfragen

1. Warum ist die Reihenfolge vom Harmlosen zum Eingreifenden wichtig?
2. Womit prüfst du die Aktivierung von Microsoft 365 Apps per Skript?
3. Was zeigt dir ein erfolgreicher Start im abgesicherten Modus?

### Modul 4: Outlook und Postfächer

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Fehler zwischen Postfach und Client unterscheiden
    * Probleme in klassischem und neuem Outlook unterschiedlich behandeln
    * freigegebene Postfächer und ihre Rechte erklären
* **Voraussetzungen:** Modul 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Gegenprobe mit Outlook im Web | 1 |
| 4.2 | Klassisches und neues Outlook: Profile, abgesicherter Modus | 3 |
| 4.3 | Freigegebene Postfächer, Full Access und Send As | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Gegenprobe:** Fall: „Meine Mails fehlen.“ Prüfe in Outlook im Web Posteingang, Ordner, Filter, Regeln, Junk und Gelöschte Elemente. Schreibe auf, was du aus dem Ergebnis schließt.
2. **Zwei Clients, zwei Wege:** Lege im klassischen Outlook ein zweites Testprofil an. Starte das neue Outlook mit `olk.exe --safe`. Erkläre, warum es dort keine neuen Profile als Lösungsweg gibt.
3. **Freigegebenes Postfach:** Gib anna.test auf ein Testpostfach info@kranich.example nur Full Access und versuche zu senden. Ergänze dann Send As. (Wenn dir die Rolle fehlt: beschreibe den Antrag an den 2nd Level.)

#### Kontrollfragen

1. Welcher Schritt trennt Postfach- von Clientproblemen?
2. Warum reicht Full Access nicht zum Senden als das Postfach?
3. Wie startest du das neue Outlook im abgesicherten Modus?
4. Wann eskalierst du eine Regel im Postfach?

### Modul 5: Microsoft Teams

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Audio- und Videoprobleme eingrenzen
    * Berechtigungs- von Clientproblemen in Teams unterscheiden
    * den Teams-Cache nur gezielt zurücksetzen
* **Voraussetzungen:** Modul 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Geräte und Berechtigungen für Besprechungen | 2 |
| 5.2 | Mitgliedschaft, Kanäle, Gäste | 2 |
| 5.3 | Web-Gegenprobe, Cache und Zurücksetzen | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Niemand hört mich:** Erstelle einen Prüfablauf und führe ihn mit einem Testanruf aus.
2. **Team fehlt:** Fall: anna.test sieht ein Team nicht, in dem sie arbeiten soll. Wer darf sie hinzufügen und was prüfst du?
3. **Gezielt zurücksetzen:** Setze die neue Teams-App im Labor zurück (Windows-Einstellungen > Apps > Installierte Apps > Microsoft Teams > Erweiterte Optionen > Zurücksetzen). Nenne zwei Fälle, in denen du das nicht tust.

#### Kontrollfragen

1. Warum ist Cacheleeren bei fehlenden Nachrichten falsch?
2. Wer entscheidet über die Mitgliedschaft in einem Team?
3. Was prüft die Browser-Gegenprobe bei Audioproblemen?

### Modul 6: OneDrive und Synchronisation

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * den Synchronisationsstatus beurteilen
    * Konflikte und nicht unterstützte Namen behandeln
    * gelöschte Dateien wiederherstellen
* **Voraussetzungen:** Modul 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Status, Dateien bei Bedarf, bekannte Ordner | 2 |
| 6.2 | Konflikte, Namen, Pfade | 2 |
| 6.3 | Papierkorb und Versionen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Status lesen:** Synchronisiere auf CL01 den OneDrive-Ordner von anna.test, schalte eine Datei auf „immer verfügbar“ und eine auf „nur online“. Teste ohne Netz.
2. **Konflikt erzeugen:** Pausiere die Synchronisation, ändere eine Textdatei lokal und im Web unterschiedlich, setze fort. Beschreibe das Ergebnis und die Bereinigung.
3. **Wiederherstellen:** Lösche eine Testdatei und stelle sie aus dem Papierkorb im Web wieder her. Stelle danach eine frühere Version einer anderen Datei wieder her.

#### Kontrollfragen

1. Warum ist Synchronisation kein Backup?
2. Wie lange nennt Microsoft Learn für den SharePoint-Papierkorb?
3. Was tust du vor dem Aufheben der Verknüpfung?

### Modul 7: Mobile Geräte und Sicherheitsfälle

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * ein verlorenes Smartphone richtig behandeln
    * eine Phishing-Meldung aufnehmen und weitergeben
* **Voraussetzungen:** Module 1 und 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Verlorenes oder neues Mobilgerät | 2 |
| 7.2 | Phishing und kompromittiertes Konto | 3 |

#### Praxisaufgaben (Hands-on Lab)

1. **Handy weg:** Schreibe den Ablauf für „Diensthandy im Zug vergessen“: wer, was, in welcher Reihenfolge, was dokumentiert wird.
2. **Auf Link geklickt:** Fall: bernd.test hat Zugangsdaten auf einer fremden Seite eingegeben. Schreibe die ersten sechs Schritte und die Ticketnotiz.

#### Kontrollfragen

1. Warum reicht ein Kennwortwechsel allein nicht?
2. Wer entscheidet über Meldepflichten?
3. Was dokumentierst du bei Verlust eines Geräts?

### Modul 8: Abschlussprojekt: Ticket-Tag bei der Kranich Bürotechnik

* **Priorität:** 1
* **Zeitaufwand:** 6 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * mehrere Tickets priorisieren
    * Fälle mit den Methoden der Vormodule lösen und dokumentieren
    * einen Wissensartikel schreiben
* **Voraussetzungen:** Module 1 bis 7

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Priorisieren | 1 |
| 8.2 | Fälle bearbeiten | 4 |
| 8.3 | Wissensartikel und Übergabe | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Warteschlange ordnen:** Ordne und begründe: (T1) Eine Person kann Hintergrundbild in Teams nicht ändern. (T2) Die ganze Buchhaltung bekommt seit 08:00 keine Mails. (T3) Geschäftsführerin: Mikrofon geht nicht, Termin in 20 Minuten. (T4) Anwender hat Kennwort auf fremder Seite eingegeben. (T5) Synchronisationsfehler bei einer Datei.
2. **Zwei Fälle durchspielen:** Bearbeite T3 und T5 im Labor oder auf Papier: Hypothesen, Prüfschritte, Ergebnis, Lösung, Rückmeldung an die Person.
3. **Artikel und Übergabe:** Schreibe einen Wissensartikel zu einem Fall und eine Übergabe an den 2nd Level zu T2.

#### Kontrollfragen

1. Wonach priorisierst du?
2. Was gehört in jede Übergabe?
3. Wann ist ein Wissensartikel brauchbar?
