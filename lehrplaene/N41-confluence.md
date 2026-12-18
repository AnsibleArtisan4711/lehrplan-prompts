# Lehrplan: Confluence

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | IT-Grundlagen |
| **Gesamtumfang** | 12 Module, 105 UE (zu 45 Minuten; 78,75 Stunden) |
| **Fokus-Technologien** | Atlassian Confluence: Spaces, Seiten, Vorlagen, Berechtigungen, Dokumentationsstruktur, Runbooks, Jira-Integration, Administration, Suche, Migration, Automation und APIs, Kosten und Betrieb |
| **Thematische Abgrenzung (Out of Scope)** | Übungs- und Lernmaterial, kein Ersatz für die Atlassian-Dokumentation. **Es lief kein Confluence und kein Jira.** Die Übungsskripte sind Python- und SQLite-Modelle mit einem erfundenen Wiki (Muster GmbH, 6 Spaces, 21 Seiten) und einem lokalen Mock-Server. Kein Überschnitt mit den Kursen Jira Service Management (N33) und den Lehrplänen zu Dokumentationspflichten; keine Prüfungsfragen. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Confluence Grundlagen, Einsatzszenarien und Zielbild | 1 | 9 |
| 2 | Spaces, Seitenstruktur und Navigation | 1 | 9 |
| 3 | Seitenbearbeitung, Templates und Content-Qualität | 1 | 9 |
| 4 | Dokumentation, Runbooks und Wissensmanagement | 1 | 9 |
| 5 | Berechtigungen, Security und Datenschutz | 1 | 10 |
| 6 | Zusammenarbeit, Reviews und Freigabeprozesse | 2 | 8 |
| 7 | Jira-Integration und Atlassian-Ökosystem | 2 | 8 |
| 8 | Administration, Governance und Betriebsmodell | 2 | 9 |
| 9 | Suchen, Metadaten und Auffindbarkeit | 2 | 8 |
| 10 | Migration, Import und Content-Lifecycle | 2 | 9 |
| 11 | Automation, APIs und Reporting | 2 | 9 |
| 12 | Kosten, Skalierung, Resilienz, Roadmap und Troubleshooting | 3 | 8 |
| **Gesamt** | 12 Module | 5 × Priorität 1, 6 × Priorität 2, 1 × Priorität 3 | **105** |

**Priorität 1** (Pflicht) sind die Module 1, 2, 3, 4, 5 (46 UE). **Priorität 2** (empfohlen) sind die Module 6, 7, 8, 9, 10, 11 (51 UE), **Priorität 3** (Vertiefung) ist Modul 12 (8 UE). Die Prioritäten sind ein Vorschlag der Ausarbeitung nach dem Prompt N41; der Prompt nennt keine.

### 2. Quellen

**Gelesen:** Der Prompt `prompts/N41-confluence.md` (Reihe „Lehrplan-Prompts“) mit zwölf Kernthemen. Einen Excel-Lehrplan gibt es für N41 **nicht**; Modultitel, UE und Einheiten sind eine Ausarbeitung aus dem Prompt. Die Einheitentitel entsprechen den acht Schritten der Übungsskripte. Für Teil B wurden am 18.12.2026 drei Atlassian-Seiten als Suchauszug gelesen (Anlegen eines Space, Seitenbeschränkungen, Labels). Alle weiteren Aussagen zu Confluence sind Fachwissen und **nicht bestätigt**; Versions-, Lizenz- und Supportstände wurden nicht geprüft.

**Abweichung vom Prompt:** Der Prompt nennt „etwa 12 Module“ und 100 bis 120 UE; umgesetzt sind 12 Module mit 105 UE. Das Thema „Troubleshooting und Diagnosewerkzeuge“ ist in Modul 12 mit Kosten, Skalierung und Resilienz zusammengelegt.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Prompt:** 1 × Linux-Server-VM oder Testinstanz des Anbieters; Fallstudien und Vorlagen mit fiktiven Unternehmen. Umgesetzt: Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3 (SQLite ist Teil von Python). Eine Confluence-Testinstanz für den freiwilligen Teil B wurde **nicht** aufgebaut.

**Skripte:** Alle Skripte arbeiten unter `/tmp/cf41` und räumen am Ende auf. `cf_daten.py` erzeugt das erfundene Wiki mit festem Zufallsstartwert (gleiche Zahlen bei jedem Lauf); Modul 11 startet einen lokalen Mock-Server auf `127.0.0.1` mit freiem Port.

**Nicht ausgeführt:** Alles, was Confluence, Jira, CQL, REST-Schnittstellen, Makros und Atlassian-Dienste betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Confluence Grundlagen, Einsatzszenarien und Zielbild

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Einsatzszenarien von Confluence gegen Ticketsystem und Dateiablage abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende Spaces, Seiten und Seitenstatus unterscheiden und zählen.
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen wie Aufrufe je Space und wenig genutzte Seiten berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende typische Anti-Patterns (Seiten ohne Label, offene TODO) finden.
* **Voraussetzungen:** Grundkenntnisse IT-Betrieb

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Einsatzszenarien: Anforderungen dem passenden Werkzeug zuordnen (Regelmodell) | 1,12 |
| 1.2 | Zielbild: Spaces, Seiten und Inhalte zählen (echte SQL-Abfrage) | 1,12 |
| 1.3 | Seitenbaum: eine Wissensstruktur als Baum ausgeben | 1,12 |
| 1.4 | Begriffe: Seitenstatus zählen (current, draft, archived) | 1,12 |
| 1.5 | Rollen im Zielbild: Gruppen und Nutzer (echte Auswertung) | 1,12 |
| 1.6 | Kennzahlen: Seitenaufrufe je Space und wenig genutzte Seiten | 1,12 |
| 1.7 | Atlassian-Ökosystem im Überblick (Fachwissen, nicht geprüft) | 1,12 |
| 1.8 | Anti-Patterns: Seiten ohne Label und Seiten mit TODO finden | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Einsatzszenarien und Zielbild (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Ordne in Schritt 1 die vier Anforderungen dem passenden Werkzeug zu und notiere aus Schritt 2 die Seitenzahl je Space.
2. **Seitenbaum und Status (Einheiten 1.3 und 1.4):** Zeichne den Seitenbaum des Space IT aus Schritt 3 und zähle in Schritt 4 die Seiten je Status.
3. **Rollen und Kennzahlen (Einheiten 1.5 und 1.6):** Lies Schritt 5 und 6: Gruppen, inaktives Konto, Aufrufe je Space und wenig genutzte Seiten.
4. **Ökosystem und Anti-Patterns (Einheiten 1.7 und 1.8):** Lies Schritt 7 und 8: Nenne die Atlassian-Produkte der Tabelle und die Seiten ohne Label sowie mit TODO.

#### Kontrollfragen

1. Wie viele Seiten hat das Wiki?
2. Welcher Space hat die meisten Aufrufe?
3. Welches Konto ist inaktiv?
4. Welche Seite enthält ein TODO?

### Modul 2: Spaces, Seitenstruktur und Navigation

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Space-Typen (team, persönlich) unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Seitenbäume ausgeben, Tiefe messen und Waisen finden.
  * Nach Abschluss dieses Moduls kann der Lernende ein Namensschema für Seitentitel prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Archivierungskandidaten nach Alter bestimmen.
* **Voraussetzungen:** Modul 01

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Space-Typen: team und persönlich unterscheiden (echte Abfrage) | 1,12 |
| 2.2 | Seitenbaum je Space ausgeben | 1,12 |
| 2.3 | Tiefe des Baums messen (Navigation soll flach bleiben) | 1,12 |
| 2.4 | Waisen finden: Seiten mit nicht vorhandenem Elternteil | 1,12 |
| 2.5 | Namensschema der Seitentitel prüfen (Muster: Runbook <Thema>) | 1,12 |
| 2.6 | Breadcrumb: Pfad einer Seite von der Startseite aus | 1,12 |
| 2.7 | Startseite und Verlinkung: Seiten ohne eingehende Verweise (Modell) | 1,12 |
| 2.8 | Archivierung planen: Spaces mit seit über 365 Tagen unveränderten Seiten | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Space-Typen und Seitenbäume (Einheiten 2.1 und 2.2):** Führe `bash spaces.sh` aus. Nenne die Space-Typen und Eigentümer aus Schritt 1 und zeichne die Bäume aus Schritt 2.
2. **Tiefe und Waisen (Einheiten 2.3 und 2.4):** Lies Schritt 3 und 4: maximale Tiefe und Waisen.
3. **Namensschema und Breadcrumb (Einheiten 2.5 und 2.6):** Lies Schritt 5 und 6: Welcher Titel entspricht dem Muster `Runbook <Thema>` nicht? Gib den Pfad der VPN-Seite an.
4. **Verlinkung und Archivierung (Einheiten 2.7 und 2.8):** Lies Schritt 7 und 8: Seiten ohne eingehende Verweise und Seiten älter als 365 Tage je Space.

#### Kontrollfragen

1. Wie tief ist der Baum maximal?
2. Gibt es Waisen?
3. Welcher Titel wird mit prüfen markiert?
4. Wie viele Seiten im Space ALT sind älter als 365 Tage?

### Modul 3: Seitenbearbeitung, Templates und Content-Qualität

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Makros und Struktur einer Seite aus dem Speicherformat lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Platzhalter in Vorlagen ersetzen.
  * Nach Abschluss dieses Moduls kann der Lernende Links, Platzhalter und offene Arbeiten finden.
  * Nach Abschluss dieses Moduls kann der Lernende Seiten nach Alter für Qualitätsrunden sortieren.
* **Voraussetzungen:** Modul 01 und 02

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Speicherformat lesen: Makros einer Seite aus dem XML ziehen (echt: Python-XML) | 1,12 |
| 3.2 | Seitenstruktur prüfen: Überschriften und Länge | 1,12 |
| 3.3 | Template: Platzhalter ersetzen (Meeting-Notizen) | 1,12 |
| 3.4 | Content-Qualität: Platzhalter und offene Arbeiten finden | 1,12 |
| 3.5 | Links prüfen: relative und alte Links (Modell, ohne Netz) | 1,12 |
| 3.6 | Lesbarkeit: Seiten mit nur einem Absatz ohne Gliederung | 1,12 |
| 3.7 | Versionsvergleich als Modell: zwei Textfassungen mit difflib | 1,12 |
| 3.8 | Qualitätsliste: Seiten nach Alter sortieren | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Speicherformat und Struktur (Einheiten 3.1 und 3.2):** Führe `bash seitenbearbeitung.sh` aus. Nenne das Makro und die Zählwerte aus Schritt 1; werte Schritt 2 aus: Zeichenzahl und Überschriften.
2. **Vorlage und Qualität (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4: das Ergebnis der Vorlage und die Seite mit offenem Platzhalter.
3. **Links und Lesbarkeit (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6: absolute und relative Links und die als einfach gebaut markierten Seiten.
4. **Versionsvergleich und Alter (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8: die Diff-Zeile und die fünf ältesten Seiten.

#### Kontrollfragen

1. Welches Makro enthält die untersuchte Seite?
2. Wie lautet das Ergebnis der Vorlage?
3. Welche Seite hat einen absoluten Link?
4. Welche Seite ist die älteste?

### Modul 4: Dokumentation, Runbooks und Wissensmanagement

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Runbooks über Labels finden und auf Pflichtteile prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende veraltete Seiten und Wissensartikel nach Nutzung bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende doppelte Themen erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Prüfpläne für Reviews ableiten.
* **Voraussetzungen:** Modul 01 bis 03

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Runbooks finden: Seiten mit dem Label runbook | 1,12 |
| 4.2 | Runbook-Pflichtteile prüfen (Muster: Vorgehen, Zertifikat/Prüfung) | 1,12 |
| 4.3 | Veraltete Runbooks: nicht geändert seit mehr als 180 Tage | 1,12 |
| 4.4 | Wissensartikel (KB): Aufrufe und Alter der Artikel | 1,12 |
| 4.5 | Doppelte Themen: ähnliche Titel erkennen (difflib) | 1,12 |
| 4.6 | Verantwortliche: Seiten ohne aktiven Autor | 1,12 |
| 4.7 | Checklisten: offene Aufgaben in Seiten zählen | 1,12 |
| 4.8 | Prüfplan: Review-Termine nach Alter vorschlagen | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Runbooks und Pflichtteile (Einheiten 4.1 und 4.2):** Führe `bash dokumentation.sh` aus. Nenne die Runbooks aus Schritt 1 und wer die Pflichtteile aus Schritt 2 erfüllt.
2. **Alter und Wissensartikel (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4: Welches Runbook ist veraltet? Welche KB-Artikel werden am meisten gelesen und wie alt sind sie?
3. **Doppelte Themen und Verantwortliche (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6: ähnliche Titel und Seiten ohne aktiven Autor.
4. **Checklisten und Prüfplan (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8: offene Aufgaben und vorgeschlagene Reviews.

#### Kontrollfragen

1. Wie viele Seiten tragen das Label runbook?
2. Welches Runbook ist veraltet?
3. Welche Titel sind sich am ähnlichsten?
4. Wie viele offene Aufgaben hat die Onboarding-Checkliste?

### Modul 5: Berechtigungen, Security und Datenschutz

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Space-Berechtigungen als Matrix darstellen.
  * Nach Abschluss dieses Moduls kann der Lernende Seitenbeschränkungen und anonymen Zugriff prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Least Privilege und inaktive Konten bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende personenbezogene Daten im Text finden.
* **Voraussetzungen:** Modul 01 bis 04

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Space-Berechtigungen als Matrix (Gruppe gegen Space) | 1,25 |
| 5.2 | Wirksame Rechte: darf Nutzer X im Space Y bearbeiten? (Modell) | 1,25 |
| 5.3 | Seitenbeschränkungen: Seiten mit Einschränkungen und ihre Ausnahmen | 1,25 |
| 5.4 | Anonymer Zugriff: welche Spaces sind öffentlich lesbar? | 1,25 |
| 5.5 | Least Privilege: Admin-Rechte und inaktive Konten | 1,25 |
| 5.6 | Vertrauliche Inhalte: Label vertraulich gegen Beschränkung prüfen | 1,25 |
| 5.7 | Datenschutz: personenbezogene Daten im Text suchen (einfache Muster) | 1,25 |
| 5.8 | Audit-Modell: Änderungen mit Autor und Datum aufzählen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Matrix und wirksame Rechte (Einheiten 5.1 und 5.2):** Führe `bash berechtigungen.sh` aus. Lies die Matrix in Schritt 1 und beantworte mit Schritt 2, wer im IT-Space bearbeiten darf.
2. **Beschränkungen und anonymer Zugriff (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4: Seiten mit Beschränkung und öffentlich lesbare Spaces.
3. **Least Privilege und vertrauliche Inhalte (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6: Admins, inaktive Konten, Anmeldung über 90 Tage, Beschränkung der vertraulichen Seite.
4. **Datenschutz und Audit (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8: gefundene E-Mail-Adressen und das Änderungsprotokoll.

#### Kontrollfragen

1. Welche Spaces sind öffentlich lesbar?
2. Wer darf Gehaltsbänder ansehen und bearbeiten?
3. Wer ist Admin und wer lange nicht angemeldet?
4. Welche E-Mail-Adresse steht im Text?

### Modul 6: Zusammenarbeit, Reviews und Freigabeprozesse

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende einen Freigabeprozess als Zustandsautomat beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende das Vier-Augen-Prinzip prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Review-Fristen und überfällige Entwürfe finden.
  * Nach Abschluss dieses Moduls kann der Lernende Aufgaben, Erwähnungen und Benachrichtigungen auswerten.
* **Voraussetzungen:** Modul 01 bis 05

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Seitenzustand als Zustandsautomat: erlaubte Übergänge | 1 |
| 6.2 | Vier-Augen-Prinzip: Autor und Freigeber müssen verschieden sein | 1 |
| 6.3 | Review-Fristen: überfällige Reviews finden | 1 |
| 6.4 | Kommentare und Erwähnungen zählen (Modell mit Beispieldaten) | 1 |
| 6.5 | Aufgaben aus Seiten: offene Aufgaben je Verantwortlichem (Modell) | 1 |
| 6.6 | Benachrichtigungen: wer wird bei Änderung informiert? (Beobachter-Modell) | 1 |
| 6.7 | Änderungsprotokoll: nur die Seiten der letzten 14 Tage | 1 |
| 6.8 | Freigabe-Bericht: Seiten nach Status und Alter | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Zustände und Vier-Augen-Prinzip (Einheiten 6.1 und 6.2):** Führe `bash zusammenarbeit.sh` aus. Nenne die erlaubten Übergänge aus Schritt 1 und die Verletzung des Vier-Augen-Prinzips aus Schritt 2.
2. **Fristen und Kommentare (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4: überfällige Entwürfe, Kommentare je Seite, Erwähnungen.
3. **Aufgaben und Benachrichtigungen (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6: offene Aufgaben je Person und Benachrichtigte je Seite.
4. **Protokoll und Freigabebericht (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8: Änderungen der letzten 14 Tage und Seiten je Status.

#### Kontrollfragen

1. Ist der Übergang draft nach approved erlaubt?
2. Wo ist das Vier-Augen-Prinzip verletzt?
3. Welcher Entwurf ist überfällig?
4. Wie viele Änderungen in den letzten 14 Tagen?

### Modul 7: Jira-Integration und Atlassian-Ökosystem

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Verknüpfungen zwischen Seiten und Vorgängen auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Vorgangsschlüssel mit regulären Ausdrücken erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Seiten ohne Vorgang und Vorgänge ohne Seite finden.
  * Nach Abschluss dieses Moduls kann der Lernende das Zusammenspiel von Jira, JSM und Confluence beschreiben.
* **Voraussetzungen:** Modul 01 bis 04

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Verknüpfungen Seite zu Vorgang (Tabelle jira) | 1 |
| 7.2 | Seiten mit den meisten Vorgängen | 1 |
| 7.3 | Vorgangsschlüssel aus Text erkennen (Regulärer Ausdruck) | 1 |
| 7.4 | Wissen zu Vorgängen: Vorgänge ohne Seite (Modell) | 1 |
| 7.5 | Seiten ohne Vorgang: Runbooks, die nirgends verlinkt sind | 1 |
| 7.6 | Projekt-Präfixe zählen (OPS, HELP) | 1 |
| 7.7 | Wissensartikel in einer Servicedesk-Antwort: Treffer nach Stichwort (Modell) | 1 |
| 7.8 | Ökosystem: Verbindungen als Tabelle (Fachwissen, nicht geprüft) | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Verknüpfungen (Einheiten 7.1 und 7.2):** Führe `bash jira.sh` aus. Nenne die Verknüpfungen aus Schritt 1 und die Seite mit den meisten Vorgängen aus Schritt 2.
2. **Schlüssel erkennen und Lücken (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4: die erkannten Schlüssel und die Vorgänge ohne Dokumentation.
3. **Runbooks ohne Vorgang und Präfixe (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6: Runbooks ohne Vorgang und Zählung nach Präfix.
4. **Wissensartikel und Ökosystem (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8: Treffer für Passwort und Drucker und die Verbindungstabelle.

#### Kontrollfragen

1. Wie viele Verknüpfungen gibt es?
2. Welche Seite hat zwei Vorgänge?
3. Welche Vorgänge haben keine Seite?
4. Wie viele Vorgänge je Präfix?

### Modul 8: Administration, Governance und Betriebsmodell

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Spaces ohne aktiven Eigentümer finden.
  * Nach Abschluss dieses Moduls kann der Lernende Lizenznutzung und Anmeldungen auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende Namensregeln für Space-Schlüssel prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende ein Betriebsmodell (RACI) und ein Änderungsprotokoll beschreiben.
* **Voraussetzungen:** Modul 01 bis 05

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Space-Eigentümer: Spaces ohne aktiven Eigentümer | 1,12 |
| 8.2 | Lizenznutzung: aktive Nutzer und Anmeldung in 30 Tagen | 1,12 |
| 8.3 | Governance-Regeln: Namensschema für Space-Schlüssel (Großbuchstaben) | 1,12 |
| 8.4 | Gruppen statt Einzelnutzer: Rechte an Personen finden | 1,12 |
| 8.5 | Betriebsmodell: Aufgaben und Zuständigkeit (RACI als Tabelle) | 1,12 |
| 8.6 | Änderungsmanagement: Konfigurationsänderungen mit Datum als Protokoll (Modell) | 1,12 |
| 8.7 | Hygiene: persönliche Spaces und deren Größe | 1,12 |
| 8.8 | Verwaltungs-Bericht: Spaces mit Seiten, Aufrufen und letzter Änderung | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Eigentümer und Lizenzen (Einheiten 8.1 und 8.2):** Führe `bash administration.sh` aus. Finde in Schritt 1 den Space ohne aktiven Eigentümer und werte Schritt 2 aus.
2. **Regeln und Gruppen (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4: den abweichenden Space-Schlüssel und Rechte an Einzelpersonen.
3. **Betriebsmodell und Änderungen (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6: RACI-Tabelle und Protokoll.
4. **Hygiene und Bericht (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8: persönliche Spaces und den Verwaltungsbericht.

#### Kontrollfragen

1. Welcher Space hat keinen aktiven Eigentümer?
2. Wie viele aktive Konten, wie viele in 30 Tagen angemeldet?
3. Welcher Schlüssel weicht ab?
4. Welches Recht hängt an einer Person?

### Modul 9: Suchen, Metadaten und Auffindbarkeit

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Labels auswerten und vereinheitlichen.
  * Nach Abschluss dieses Moduls kann der Lernende Seiten ohne Label finden.
  * Nach Abschluss dieses Moduls kann der Lernende Treffer nach Häufigkeit ordnen und mit SQLite FTS5 suchen.
  * Nach Abschluss dieses Moduls kann der Lernende CQL-Abfragen nach Form prüfen.
* **Voraussetzungen:** Modul 01 bis 04

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Volltextsuche als Modell: Stichwort in Titel und Text | 1 |
| 9.2 | Labels: Häufigkeit (Metadaten) | 1 |
| 9.3 | Seiten ohne Label: schlechte Auffindbarkeit | 1 |
| 9.4 | Ähnliche Labels vereinheitlichen (Schreibweisen) | 1 |
| 9.5 | Rangfolge: Treffer nach Häufigkeit des Suchworts (einfaches Modell) | 1 |
| 9.6 | Volltext mit SQLite FTS5 (echte Suchtechnik, nicht Confluence) | 1 |
| 9.7 | Veraltete Treffer ausblenden: Archiv und Entwürfe | 1 |
| 9.8 | CQL (Atlassian-Abfragesprache) als Text: Muster und Prüfung per Muster | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Volltext und Labels (Einheiten 9.1 und 9.2):** Führe `bash suche.sh` aus. Nenne die Treffer aus Schritt 1 und die Labelhäufigkeit aus Schritt 2.
2. **Lücken und Schreibweisen (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4: Seiten ohne Label und ähnliche Labels.
3. **Rangfolge und FTS5 (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6: Treffer nach Häufigkeit und das FTS5-Ergebnis.
4. **Archiv ausblenden und CQL (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8: Status der Seiten und die Formprüfung der CQL-Beispiele.

#### Kontrollfragen

1. Welches Label ist am häufigsten?
2. Welche Seite findet das Stichwort VPN?
3. Wie viele Treffer hat Passwort zurücksetzen im Modell?
4. Welche CQL-Zeile ist unvollständig?

### Modul 10: Migration, Import und Content-Lifecycle

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende ein Inventar vor der Migration erstellen.
  * Nach Abschluss dieses Moduls kann der Lernende Bereinigungskandidaten bestimmen.
  * Nach Abschluss dieses Moduls kann der Lernende Space-Schlüssel-Zuordnungen prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Migrationswellen planen.
* **Voraussetzungen:** Modul 01 bis 05

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Inventar vor der Migration: Seiten je Space und Status | 1,12 |
| 10.2 | Bereinigung: Kandidaten zum Löschen oder Archivieren | 1,12 |
| 10.3 | Mapping: alte Space-Schlüssel auf neue (Tabelle prüfen) | 1,12 |
| 10.4 | Import aus Markdown: einfache Umwandlung in Speicherformat (Modell) | 1,12 |
| 10.5 | Links nach der Migration: relative Ziele ohne Seite (Modell) | 1,12 |
| 10.6 | Lebenszyklus: Seiten nach Alter in Klassen | 1,12 |
| 10.7 | Aufbewahrung: Seiten, die laut Regel 7 Jahre bleiben (Modell) | 1,12 |
| 10.8 | Wellenplan: Spaces nach Größe in Migrationswellen | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Inventar und Bereinigung (Einheiten 10.1 und 10.2):** Führe `bash migration.sh` aus. Lies Schritt 1 und 2: Inventar und Kandidaten.
2. **Mapping und Import (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4: doppelte Ziele, fehlende Quellen und die Markdown-Umwandlung.
3. **Links und Lebenszyklus (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6: fehlendes Linkziel und die Klassen.
4. **Aufbewahrung und Wellen (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8: Aufbewahrungsregel und Wellenplan.

#### Kontrollfragen

1. Welche Quelle im Mapping fehlt?
2. Welches Linkziel fehlt?
3. Wie viele Seiten sind zum Archivieren vorgesehen?
4. Welche Spaces sind in Welle 1?

### Modul 11: Automation, APIs und Reporting

* **Priorität:** 2 (empfohlen)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende eine REST-Nutzlast als JSON bauen und prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende einen lokalen Mock-Server abfragen.
  * Nach Abschluss dieses Moduls kann der Lernende Zugangsdaten sicher behandeln.
  * Nach Abschluss dieses Moduls kann der Lernende Berichte als CSV und JSON ausgeben.
* **Voraussetzungen:** Modul 01 bis 04; Grundlagen HTTP und JSON

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | REST-Nutzlast als JSON bauen und prüfen (Seite anlegen) | 1,12 |
| 11.2 | Mock-Server starten und per HTTP abfragen (nicht Confluence) | 1,12 |
| 11.3 | Authentifizierung als Muster: Kopfzeile bauen (ohne echtes Token) | 1,12 |
| 11.4 | Bericht: Seiten je Autor (CSV) | 1,12 |
| 11.5 | Regel als Modell: Seiten mit Label runbook älter als 180 Tage melden | 1,12 |
| 11.6 | Massenänderung zuerst als Trockenlauf: Labels setzen | 1,12 |
| 11.7 | Rate Limit beachten: Wiederholungen mit Wartezeit (Modell der Rückoff-Logik) | 1,12 |
| 11.8 | Bericht: wenig genutzte Seiten (Dashboard-Daten als JSON) | 1,12 |

#### Praxisaufgaben (Hands-on Lab)

1. **Nutzlast und Mock-Server (Einheiten 11.1 und 11.2):** Führe `bash automation.sh` aus. Nenne die Schlüssel aus Schritt 1 und beschreibe die Antwort in Schritt 2.
2. **Authentifizierung und CSV (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4: die Kopfzeile und den Bericht je Autor.
3. **Regel und Trockenlauf (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6: gemeldete Runbooks und geplante Labels.
4. **Backoff und Dashboard-Daten (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8: Wartezeiten und JSON-Bericht.

#### Kontrollfragen

1. Welche Schlüssel hat die Nutzlast?
2. Wer hat die meisten Seiten?
3. Wie viele Änderungen plant der Trockenlauf?
4. Welche Wartezeiten nennt der Backoff?

### Modul 12: Kosten, Skalierung, Resilienz, Roadmap und Troubleshooting

* **Priorität:** 3 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Kosten aus Nutzerzahl und Preis rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Einsparungen durch inaktive Konten abschätzen.
  * Nach Abschluss dieses Moduls kann der Lernende Sicherung und Integrität prüfen und RPO und RTO nennen.
  * Nach Abschluss dieses Moduls kann der Lernende Symptome in eine Prüfreihenfolge bringen.
* **Voraussetzungen:** Modul 01 bis 08

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Kostenmodell: Nutzer mal Preis (erfundener Preis) | 1 |
| 12.2 | Sparen: aktive Konten ohne Anmeldung in 45 Tagen | 1 |
| 12.3 | Skalierung: Größe in Seiten und Text | 1 |
| 12.4 | Resilienz: Sicherung der Wiki-Datenbank (echt, SQLite) | 1 |
| 12.5 | RPO und RTO: Sicherungsabstand und Wiederanlauf (Rechnung) | 1 |
| 12.6 | Roadmap: Maßnahmen nach Aufwand und Nutzen sortieren (Modell) | 1 |
| 12.7 | Troubleshooting: Symptom zu erstem Prüfschritt (Prüfreihenfolge) | 1 |
| 12.8 | Abschlussbericht: Kennzahlen des Wikis | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Kosten (Einheiten 12.1 und 12.2):** Führe `bash betrieb.sh` aus. Rechne Schritt 1 nach und nenne die Einsparung aus Schritt 2.
2. **Größe und Sicherung (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4: Seiten, Zeichen und die Ergebnisse der Sicherungskopie.
3. **RPO, RTO und Roadmap (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6: RPO, RTO und die Rangfolge.
4. **Troubleshooting und Bericht (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8: Prüfreihenfolgen und Kennzahlen.

#### Kontrollfragen

1. Was kosten 7 Nutzer im Modell?
2. Welche Konten sind für die Einsparung zu prüfen?
3. Wie groß ist das Wiki?
4. Welche Maßnahme steht in der Roadmap vorn?
