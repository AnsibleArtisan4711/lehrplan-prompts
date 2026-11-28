# Lehrplan: Conditional Access

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse in Microsoft Entra ID (Benutzer, Gruppen, Anmeldung) und im Umgang mit der Befehlszeile; Erfahrung mit Microsoft 365 ist hilfreich, aber nicht nötig |
| **Gesamtumfang** | 12 Module, 105 UE (zu 45 Minuten; 78,75 Stunden) |
| **Fokus-Technologien** | Zero-Trust-Gedanke und Richtlinienentwurf, Identität und privilegierter Zugriff, Authentifizierung und MFA, Cloud-Apps, Gerätezustand, Standort und Legacy-Protokolle, Risikosignale, Sitzungssteuerung, Betrieb und Protokolle, Governance, Automatisierung als Code sowie Migration, Kosten und Wiederanlauf |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ist ein **Übungs- und Lernmaterial**, kein Ersatz für die Microsoft-Dokumentation. **Es lief kein Entra ID, kein Microsoft 365, kein Intune und kein PowerShell.** Die Übungsskripte sind **Python-Modelle mit erfundenen Daten** (ein Lernmodell der Richtlinienauswertung, Rechnungen, Entscheidungsregeln, Prüflisten) und zeigen Prinzipien; sie sind **nicht auf Entra ID ausgeführt**. Das Modell vereinfacht stark und ist **nicht** das Verhalten des echten Dienstes. Aussagen zu Funktionen, Namen, Lizenzen und Grenzwerten von Microsoft sind Fachwissen und **nicht bestätigt**. Das Ausprobieren in einem Entra-Testtenant (zuerst im Bericht-Modus) ist in den Aufgaben als optionaler Teil beschrieben. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Zero-Trust-Architektur und CA-Design | 1 | 8 |
| 2 | Identität, Benutzergruppen und privilegierter Zugriff | 1 | 8 |
| 3 | Authentifizierung, MFA und Authentication Strengths | 1 | 9 |
| 4 | Cloud Apps, Ressourcen und Zugriffskontexte | 1 | 8 |
| 5 | Gerätezustand, Plattformen und Intune-Compliance | 1 | 9 |
| 6 | Netzwerk, Standort und Legacy Authentication | 1 | 8 |
| 7 | Risiko, Identity Protection und adaptive Policies | 1 | 9 |
| 8 | Session Controls, Defender for Cloud Apps und Token-Schutz | 2 | 9 |
| 9 | Betrieb, Monitoring, Logging und Troubleshooting | 1 | 10 |
| 10 | Governance, Compliance und Policy-Standards | 2 | 8 |
| 11 | Automation, Microsoft Graph und Infrastructure as Code | 2 | 10 |
| 12 | Migration, Kosten, Resilienz und BCDR | 2 | 9 |
| **Gesamt** | 12 Module | 8 × Priorität 1, 4 × Priorität 2 | **105** |

**Priorität 1** (Pflicht) sind die Module 1 bis 7 und 9 (69 UE). **Priorität 2** (empfohlen) sind die Module 8, 10, 11 und 12 (36 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Conditional Access“ (Kopie; Original unverändert) mit 12 Modulen, 96 Einheiten, 105 UE. Es wurde **keine externe Quelle** (Microsoft Learn, Handbücher) gelesen. Aussagen zu Funktionen, Namen und Lizenzen sind Fachwissen und **nicht bestätigt**; Zahlen, Preise und Namen sind erfunden.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen. Die Einheitentitel sind im Excel schematisch formuliert; die Aufgaben konkretisieren sie.

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** Es ist kein eigenes Labor vorgegeben. Die Modellskripte laufen auf einem beliebigen Linux-System mit Python 3. Für den optionalen Teil der Aufgaben ist ein Entra-Testtenant sinnvoll (mit Testbenutzern, zwei Notfallkonten und Richtlinien zuerst im Bericht-Modus); er wurde hier **nicht** aufgebaut.

**Skripte:** Alle Skripte laufen unter Linux im Verzeichnis `/tmp/ca08` und räumen am Ende auf. Das gemeinsame Lernmodell steht in `ca_model.py`.

**Nicht ausgeführt:** Alles, was Entra ID, Microsoft 365, Intune, Defender, Graph, PowerShell und Terraform betrifft.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Zero-Trust-Architektur und CA-Design

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Signale, Bedingungen und Controls einer Richtlinie unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende den Lebenszyklus aus, nur Bericht und an einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende ein Namensschema und die Ausnahme der Notfallkonten prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Konflikte zwischen Richtlinien nach der Regel „Block gewinnt, alle Anforderungen gelten“ auswerten.
* **Voraussetzungen:** Grundkenntnisse in Entra ID.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | CA-Rolle im Zero-Trust-Modell: Einordnung von Identität, Gerät, Standort und Anwendung; Abgrenzung zu Netzwerk-Perimeter und klassischer Firewall; Verständnis für If-Then-Logik von CA-Policies | 1 |
| 1.2 | Lizenzierung und Tenant-Voraussetzungen: P1/P2-relevante Funktionen unterscheiden; Abhängigkeiten zu Entra ID, Intune und Defender erkennen; Prüfung typischer Tenant-Baselines | 1 |
| 1.3 | Policy-Lebenszyklus: Planen, testen, ausrollen, überwachen und verbessern; Report-only, Pilotgruppe und Rollback definieren | 1 |
| 1.4 | Signale, Bedingungen und Controls: Benutzer, Gruppen, Apps, Plattformen, Standort und Risiko zuordnen; Grant Controls und Session Controls voneinander trennen | 1 |
| 1.5 | Naming und Dokumentationsstandard: Namensschema für Policies erstellen; Owner, Zweck, Scope und Change-ID dokumentieren | 0,75 |
| 1.6 | Break-Glass-Strategie: Notfallkonten planen und absichern; Ausschlüsse begründen und regelmäßig prüfen | 1 |
| 1.7 | Policy-Konflikte und Priorisierung: Mehrere gleichzeitig greifende Policies analysieren; Block-Policies, MFA und Device Controls bewerten | 1 |
| 1.8 | Erstes Zielbild für eine CA-Baseline: Baseline für Admins, Benutzer und Gäste skizzieren; Sicherheitsnutzen gegen Benutzerwirkung abwägen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Signale, Bedingungen und Controls (Einheiten 1.1 und 1.2):** Führe `bash grundlagen.sh` aus. Lies Schritt 1 und beschreibe, warum dieselbe Anmeldung ohne und mit MFA verschieden ausgewertet wird. Lies danach `ca_model.py` und nenne die vier möglichen Ergebnisse.
2. **Lizenzen, Voraussetzungen und Lebenszyklus (Einheiten 1.3 und 1.4):** Lies Schritt 2 und 3. Nenne die fehlende Voraussetzung und ihre Folge. Beschreibe den Unterschied zwischen „aus“, „nur Bericht“ und „an“. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Namensschema und Notfallkonten (Einheiten 1.5 und 1.6):** Lies Schritt 4 und 5. Erkläre, warum zwei Namen nicht dem Schema entsprechen, und nenne die Richtlinien, bei denen Notfallkonten fehlen.
4. **Konflikte, Baseline und Entwurf (Einheiten 1.7 und 1.8):** Lies Schritt 6 bis 8. Erkläre die Regel „alle zutreffenden Richtlinien, Block gewinnt“ und fülle die Tabelle aus Schritt 8 um eine eigene Richtlinie aus.

#### Kontrollfragen

1. Wann wertet eine Richtlinie aus?
2. Was bewirkt „nur Bericht“?
3. Warum Notfallkonten ausnehmen?
4. Was passiert bei mehreren zutreffenden Richtlinien?

### Modul 2: Identität, Benutzergruppen und privilegierter Zugriff

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Einschluss und Ausschluss einer Richtlinie richtig anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinien für privilegierte Rollen und Gäste beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Ausnahmen mit Begründung und Ablauf prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende die Wirkung von Gruppenänderungen und Tokens zeitlich einordnen.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Benutzer- und Gruppen-Scope: Include- und Exclude-Logik korrekt anwenden; Pilot-, Produktions- und Ausnahmegruppen trennen | 1 |
| 2.2 | Directory Roles und Admin-Zugriff: Rollenbasierte CA-Zuweisung planen; Admin-Portale mit stärkeren Controls schützen | 1 |
| 2.3 | Dynamische Gruppen: Attribute für dynamische Mitgliedschaft bewerten; Aenderungswirkung auf CA-Rollouts abschätzen | 1 |
| 2.4 | Gäste und B2B-Zugriff: Externe Benutzer gesondert behandeln; MFA-Anforderungen und Cross-Tenant-Szenarien einordnen | 1 |
| 2.5 | Privileged Identity Management Bezug: CA mit Just-in-Time-Adminzugriff kombinieren; Aktivierung und Zugriffspfad unterscheiden | 1 |
| 2.6 | Ausnahmen sicher betreiben: Ausnahmen minimal halten; Reviews und Ablaufdaten für Exclusions definieren | 0,75 |
| 2.7 | Service- und Workload-Identitäten: Menschliche und nicht-menschliche Identitäten trennen; Risiken durch pauschale Ausschlüsse vermeiden | 1 |
| 2.8 | Fehler durch Token und Gruppenänderungen: Token-Lebensdauer und Neuanmeldung berücksichtigen; Verzögerte Policy-Wirkung nachvollziehen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Benutzer- und Gruppen-Scope (Einheiten 2.1 und 2.2):** Führe `bash identitaet.sh` aus. Lies Schritt 1 und beschreibe, warum ein Ausschluss den Einschluss überstimmt. Ändere im Skript die Ausschlussliste und beschreibe die Wirkung.
2. **Rollen und Gäste (Einheiten 2.3 und 2.4):** Lies Schritt 2 und 4. Nenne den Unterschied zwischen normaler und phishingresistenter MFA bei Administratoren und ordne die Gästearten zu. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Dynamische Gruppen und befristete Rollen (Einheiten 2.5 und 2.6):** Lies Schritt 3 und 5. Erkläre, warum Mitgliedschaften verzögert wirken, und beschreibe, was bei Ablauf einer befristeten Rolle mit der Richtlinie passiert.
4. **Ausnahmen, Workload-Identitäten und Zeitlinie (Einheiten 2.7 und 2.8):** Lies Schritt 6 bis 8. Nenne die Befunde bei den Ausnahmen, beschreibe die Prüffrage bei Dienstprinzipalen und erkläre die Zeitlinie aus Schritt 8.

#### Kontrollfragen

1. Wer gewinnt bei Einschluss und Ausschluss?
2. Welche Anforderung passt zu Administratoren?
3. Was gehört in jede Ausnahme?
4. Warum greift eine Gruppenänderung nicht sofort?

### Modul 3: Authentifizierung, MFA und Authentication Strengths

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende MFA und Authentifizierungsstärken unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende phishingresistente Methoden für privilegierte Konten begründen.
  * Nach Abschluss dieses Moduls kann der Lernende die Registrierung von Methoden bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Aufforderungen und Benutzererfahrung abwägen.
* **Voraussetzungen:** Modul 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | MFA-Grundlagen in CA: MFA als Grant Control einsetzen; Prompt-Häufigkeit und Benutzerwirkung verstehen | 1 |
| 3.2 | Authentication Strengths: Vordefinierte und eigene Stärken unterscheiden; Methodenkombinationen pro Zugriffsszenario festlegen | 1,25 |
| 3.3 | Phishingresistente MFA: FIDO2, Zertifikat und Windows Hello for Business einordnen; Einsatz für Admins und kritische Apps planen | 1,25 |
| 3.4 | Security Info Registration: Registrierung sicher erzwingen; Ausnahmen und Helpdesk-Prozesse definieren | 1 |
| 3.5 | MFA für Gäste: Trust-Modelle und Gast-MFA bewerten; Unterschiede zwischen Home- und Resource-Tenant verstehen | 1 |
| 3.6 | Starke Methoden pro App: Sensible Anwendungen mit höherer Authentifizierungsstärke schützen; Standard-Apps mit angemessenen Controls betreiben | 1 |
| 3.7 | Benutzererfahrung und Adoption: Prompt-Fatigue reduzieren; Kommunikation und Pilotfeedback einplanen | 0,75 |
| 3.8 | Troubleshooting MFA: Fehlende Methoden, blockierte Registrierung und falsche Claims analysieren; Sign-in Logs für MFA-Ereignisse nutzen | 1,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **MFA als Anforderung und Stärken (Einheiten 3.1 und 3.2):** Führe `bash mfa.sh` aus. Lies Schritt 1 und 2 und beschreibe, welche Methoden welcher Stärke angehören und warum SMS nicht phishingresistent ist.
2. **Phishingresistente MFA und Registrierung (Einheiten 3.3 und 3.4):** Lies Schritt 3 und 4. Erkläre die Wirkung der Methode auf das Ergebnis und nenne die Benutzer ohne Methode und mit nur einer Methode. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Gäste und Schutzklassen (Einheiten 3.5 und 3.6):** Lies Schritt 5 und 6. Beschreibe, wann die MFA eines Heimatverzeichnisses zählt, und ordne eine eigene App einer Schutzklasse zu.
4. **Benutzererfahrung und Fehlersuche (Einheiten 3.7 und 3.8):** Lies Schritt 7 und 8. Rechne die Aufforderungen nach und schreibe die Prüfreihenfolge für „Admin kommt nicht mehr hinein“ auf.

#### Kontrollfragen

1. Welche Stärke ist am strengsten im Modell?
2. Warum ist eine einzige registrierte Methode ein Risiko?
3. Wann genügt bei Gästen die MFA des Heimatverzeichnisses?
4. Was senkt die Zahl der Aufforderungen?

### Modul 4: Cloud Apps, Ressourcen und Zugriffskontexte

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinien für alle oder einzelne Apps abwägen.
  * Nach Abschluss dieses Moduls kann der Lernende Abhängigkeiten zwischen Apps berücksichtigen.
  * Nach Abschluss dieses Moduls kann der Lernende Verwaltungsschnittstellen eigens absichern.
  * Nach Abschluss dieses Moduls kann der Lernende Ausschlüsse von Apps dokumentieren.
* **Voraussetzungen:** Modul 3.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Cloud-App-Auswahl: Alle Cloud Apps, einzelne Apps und App-Sammlungen unterscheiden; Risiko falscher App-Auswahl erkennen | 1 |
| 4.2 | Microsoft 365 App-Abhängigkeiten: Exchange, SharePoint, Teams und Office-Clients einordnen; Serviceabhängigkeiten bei Block-Policies beachten | 1 |
| 4.3 | Azure Management absichern: Azure Portal, ARM und CLI-Zugriffe schützen; Admin-Controls für Management-Ebene definieren | 1 |
| 4.4 | On-Premises Apps über App Proxy: CA für veröffentlichte interne Apps nutzen; Legacy-Zugriffe und Authentifizierungsfluss prüfen | 1 |
| 4.5 | Authentication Context: Sensible Aktionen innerhalb von Apps absichern; Kontextbasierte Anforderungen an Datenklassen koppeln | 1 |
| 4.6 | SaaS-Integration: Enterprise Apps und SSO-Verknüpfung betrachten; App-Zugriff nach Kritikalität klassifizieren | 1 |
| 4.7 | App-Ausschlüsse dokumentieren: Technische Serviceabhängigkeiten begründen; Ausschlüsse mit Ablaufdatum versehen | 0,75 |
| 4.8 | Fehlerbilder bei App-Zugriff: Falsch gewählte Zielressourcen diagnostizieren; Sign-in Details und CA-Tab auswerten | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **App-Auswahl und Abhängigkeiten (Einheiten 4.1 und 4.2):** Führe `bash apps.sh` aus. Lies Schritt 1 und 2 und erkläre, warum eine Richtlinie für alle Apps Lücken vermeidet und welche Apps indirekt betroffen sind.
2. **Verwaltung und lokale Apps (Einheiten 4.3 und 4.4):** Lies Schritt 3 und 4. Beschreibe die Wirkung der eigenen Richtlinie für die Azure-Verwaltung und die Schritte der Veröffentlichung einer lokalen App. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Authentifizierungskontext und SaaS (Einheiten 4.5 und 4.6):** Lies Schritt 5 und 6. Erkläre, was der Schutz einer Aktion statt einer App bedeutet, und nenne die Lücken im Inventar.
4. **Ausschlüsse und Fehlerbilder (Einheiten 4.7 und 4.8):** Lies Schritt 7 und 8. Nenne die fehlenden Pflichtangaben und schreibe die Prüfreihenfolge für „Schleife bei der Anmeldung“ auf.

#### Kontrollfragen

1. Warum eine Richtlinie für alle Apps?
2. Was zeigt Schritt 2?
3. Wozu der Authentifizierungskontext?
4. Was gehört zu einem App-Ausschluss?

### Modul 5: Gerätezustand, Plattformen und Intune-Compliance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Registrierungsarten nach Vertrauen einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Compliance-Regeln auf Geräte anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende ODER- und UND-Anforderungen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende App-Schutz für private Geräte prüfen.
* **Voraussetzungen:** Modul 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Geräteidentität in Entra ID: Registered, joined und hybrid joined unterscheiden; Einfluss auf Token und Zugriff verstehen | 1 |
| 5.2 | Intune Compliance: Compliance Policies als CA-Signal verwenden; Nicht compliant Status und Grace Periods bewerten | 1,25 |
| 5.3 | Require compliant device: Grant Control korrekt einsetzen; Einsatzgrenzen für BYOD und unmanaged Devices erkennen | 1 |
| 5.4 | Require hybrid joined device: Hybrid Join für verwaltete Windows-Geräte bewerten; Abhängigkeit zu AD Connect und Device Registration verstehen | 1 |
| 5.5 | Device Filters: Policies auf bestimmte Geräteattribute einschränken; Privileged Access Workstations gezielt schützen | 1 |
| 5.6 | Plattformbedingungen: Windows, macOS, iOS, Android und Linux differenzieren; Unknown Platform als Risiko behandeln | 1 |
| 5.7 | App Protection Policies: Mobile App Management für BYOD nutzen; Approved Client App und App Protection abgrenzen | 1 |
| 5.8 | Device-Troubleshooting: Compliance-Status, Zertifikate und Join-Status prüfen; Benutzerprompts bei Report-only und Compliance verstehen | 1,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Geräteidentität und Compliance (Einheiten 5.1 und 5.2):** Führe `bash geraete.sh` aus. Lies Schritt 1 und 2 und ordne die Registrierungsarten nach Vertrauen. Nenne die Gründe der nicht konformen Geräte.
2. **Konform-Anforderung und ODER-Logik (Einheiten 5.3 und 5.4):** Lies Schritt 3 und 4. Erkläre den Unterschied zwischen „alle Anforderungen“ und „eine der Anforderungen“ an den drei Beispielen. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Filter und Plattformen (Einheiten 5.5 und 5.6):** Lies Schritt 5 und 6. Beschreibe, warum ein Kiosk vom Gerätezwang ausgenommen wird, und was bei einer unbekannten Plattform geschieht.
4. **App-Schutz und Fehlersuche (Einheiten 5.7 und 5.8):** Lies Schritt 7 und 8. Nenne die fehlende Einstellung und schreibe die Prüfreihenfolge für „Gerät gilt als nicht konform“ auf.

#### Kontrollfragen

1. Welche Geräte haben hohes Vertrauen?
2. Warum ist `pc-02` nicht konform?
3. Was bewirkt „eine der Anforderungen“?
4. Wozu App-Schutz?

### Modul 6: Netzwerk, Standort und Legacy Authentication

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Adressen benannten Orten zuordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Standortbedingungen kritisch bewerten.
  * Nach Abschluss dieses Moduls kann der Lernende Legacy-Authentifizierung erkennen und stufenweise blockieren.
  * Nach Abschluss dieses Moduls kann der Lernende Netzbereiche statt Einzeladressen pflegen.
* **Voraussetzungen:** Modul 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Named Locations: IP-Ranges und Länder/Regionen definieren; Trusted Locations sparsam verwenden | 1 |
| 6.2 | Standortbasierte MFA: MFA ausserhalb vertrauenswürdiger Netze erzwingen; Risiko von Standortausnahmen bewerten | 1 |
| 6.3 | Block by Location: Zugriffe aus unerwünschten Regionen blockieren; Geschäftliche Ausnahmen und Reisen einplanen | 1 |
| 6.4 | VPN und ZTNA-Auswirkungen: Egress-IP, Split Tunnel und Cloud Breakout analysieren; Fehlklassifikation durch Netzwerkdesign vermeiden | 1 |
| 6.5 | Legacy Authentication erkennen: Unsichere Protokolle in Sign-in Logs identifizieren; Betroffene Clients und Postfächer erfassen | 1 |
| 6.6 | Legacy Authentication blockieren: Stufenweisen Rollout mit Report-only planen; Ausnahmen für technische Altlasten kontrollieren | 1 |
| 6.7 | IPv6 und dynamische IPs: Adressbereiche aktuell halten; Providerwechsel und Cloud-Proxies berücksichtigen | 0,75 |
| 6.8 | Troubleshooting Standort: IP-Erkennung, Named Location Match und Client App prüfen; False Positives dokumentieren und korrigieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Benannte Orte (Einheiten 6.1 und 6.2):** Führe `bash standort.sh` aus. Lies Schritt 1 und 2 und beschreibe die Zuordnung der Adressen zu Orten. Erkläre, warum „im Firmennetz keine MFA“ nur eingeschränkt sinnvoll ist.
2. **Länder und VPN (Einheiten 6.3 und 6.4):** Lies Schritt 3 und 4. Erkläre, warum `ben` trotz derselben Adresse nicht blockiert wird (Ausnahmegruppe), und beschreibe die Wirkung eines VPN auf die sichtbare Adresse. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Legacy-Protokolle (Einheiten 6.5 und 6.6):** Lies Schritt 5 und 6. Nenne die Benutzer mit alten Protokollen und beschreibe den Weg vom Bericht-Modus zur Sperre.
4. **IPv6 und Fehlersuche (Einheiten 6.7 und 6.8):** Lies Schritt 7 und 8. Erkläre, warum Netzbereiche besser sind als Einzeladressen, und schreibe die Prüfreihenfolge für „Reisender wird blockiert“ auf.

#### Kontrollfragen

1. Warum ist „Firmennetz = vertrauenswürdig“ riskant?
2. Wie wirkt ein VPN auf Ortsbedingungen?
3. Wie führt man eine Sperre der Legacy-Protokolle ein?
4. Warum Bereiche statt Einzeladressen?

### Modul 7: Risiko, Identity Protection und adaptive Policies

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Benutzer- und Anmelderisiko unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinien nach Risikostufen formulieren.
  * Nach Abschluss dieses Moduls kann der Lernende Selbstbehebung und deren Voraussetzungen erklären.
  * Nach Abschluss dieses Moduls kann der Lernende befristete Ausnahmen prüfen.
* **Voraussetzungen:** Modul 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | User Risk vs Sign-in Risk: Langfristiges Kontorisiko und situatives Anmelderisiko unterscheiden; Policy-Reaktion pro Risikotyp festlegen | 1 |
| 7.2 | Risk Levels: Low, medium und high bewerten; Block, MFA und Passwortänderung sinnvoll zuordnen | 1 |
| 7.3 | Risk-based MFA: MFA bei riskanten Anmeldungen erzwingen; Benutzerwirkung und False Positives prüfen | 1 |
| 7.4 | Password Change Control: Self-Service Password Reset Voraussetzungen einordnen; Benutzerrisiko durch Passwortänderung reduzieren | 1 |
| 7.5 | Identity Protection Alerts: Risk Events analysieren; Incident-Triage und Verantwortlichkeiten festlegen | 1 |
| 7.6 | Gäste und externe Risiken: Risikosignale bei externen Identitäten bewerten; B2B-Grenzen und Trust-Einstellungen beachten | 1 |
| 7.7 | Risikobasierte Ausnahmen: Business-kritische Konten nicht pauschal blockieren; Notfallpfade und Eskalation definieren | 0,75 |
| 7.8 | Troubleshooting Risiko: Risk Detections und Sign-in Details korrelieren; Fehlalarme dokumentieren und remediieren | 2,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Benutzerrisiko und Anmelderisiko (Einheiten 7.1 und 7.2):** Führe `bash risiko.sh` aus. Lies Schritt 1 und 2 und beschreibe den Unterschied der beiden Risikoarten und das Verhalten je Stufe.
2. **Risikobasierte MFA und Selbstbehebung (Einheiten 7.3 und 7.4):** Lies Schritt 3 und 4. Erkläre die Kombination mit dem Firmennetz und die Voraussetzung der Kennwortänderung. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Warnungen und Gäste (Einheiten 7.5 und 7.6):** Lies Schritt 5 und 6. Sortiere die Warnungen nach Dringlichkeit und beschreibe die getrennte Regel für Gäste.
4. **Ausnahmen und Fehlersuche (Einheiten 7.7 und 7.8):** Lies Schritt 7 und 8. Nenne die abgelaufene Ausnahme und schreibe die Prüfreihenfolge für „Richtlinie greift nie“ auf.

#### Kontrollfragen

1. Was ist Anmelderisiko?
2. Was ist Benutzerrisiko?
3. Welche Voraussetzung hat die Selbstbehebung?
4. Warum Ausnahmen befristen?

### Modul 8: Session Controls, Defender for Cloud Apps und Token-Schutz

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Sitzungssteuerungen von Zugriffsanforderungen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende Anmeldehäufigkeit und Sitzungsdauer abwägen.
  * Nach Abschluss dieses Moduls kann der Lernende den Nutzen der Echtzeit-Auswertung erklären.
  * Nach Abschluss dieses Moduls kann der Lernende die Idee des Tokenschutzes beschreiben.
* **Voraussetzungen:** Modul 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Session Controls Grundlagen: Grant Controls und Session Controls unterscheiden; Anwendungsfälle für Sitzungssteuerung definieren | 1 |
| 8.2 | App-enforced Restrictions: Eingeschränkten Zugriff für Exchange und SharePoint nutzen; Browserzugriff von unmanaged Devices begrenzen | 1 |
| 8.3 | Defender for Cloud Apps Integration: Sitzungen über Reverse Proxy kontrollieren; Download, Upload und Copy/Paste-Regeln einordnen | 1,25 |
| 8.4 | Sign-in Frequency: Erneute Anmeldung risikobasiert planen; Produktivität und Sicherheit abwägen | 1 |
| 8.5 | Persistent Browser Session: Persistente Sitzungen steuern; Kiosk, Shared Device und Privatgeräte bewerten | 1 |
| 8.6 | Continuous Access Evaluation: Tokennahe Reaktionen auf Risiko- und Statusänderungen verstehen; Grenzen und unterstützte Szenarien einordnen | 1 |
| 8.7 | Token Protection: Token-Diebstahl als Angriffspfad verstehen; Einsatzszenarien und Clientvoraussetzungen prüfen | 1 |
| 8.8 | Session-Troubleshooting: Unerwartete Abmeldungen, fehlende App-Steuerung und Proxy-Probleme analysieren; Browser-, Client- und Netzwerkpfade vergleichen | 1,75 |

#### Praxisaufgaben (Hands-on Lab)

1. **Einschränkungen in der Sitzung (Einheiten 8.1 und 8.2):** Führe `bash sitzung.sh` aus. Lies Schritt 1 und 2 und beschreibe den Unterschied zwischen Zugriff verweigern und Zugriff einschränken.
2. **Proxy und Anmeldehäufigkeit (Einheiten 8.3 und 8.4):** Lies Schritt 3 und 4. Beschreibe die drei Entscheidungen des Proxy-Modells und rechne die Aufforderungen je Jahr nach. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Dauerhafte Sitzung und Echtzeit (Einheiten 8.5 und 8.6):** Lies Schritt 5 und 6. Begründe die Regel für gemeinsam genutzte Geräte und rechne das Zeitfenster nach der Sperre nach.
4. **Tokenschutz und Fehlersuche (Einheiten 8.7 und 8.8):** Lies Schritt 7 und 8. Erkläre die Bindung des Tokens an ein Gerät und schreibe die Prüfreihenfolge für „Zugriff nach Sperre noch möglich“ auf.

#### Kontrollfragen

1. Was ist eine Sitzungssteuerung?
2. Wie viele Aufforderungen im Jahr bei 90 Tagen?
3. Warum ist eine dauerhafte Sitzung am Kiosk ungeeignet?
4. Wozu die Bindung eines Tokens?

### Modul 9: Betrieb, Monitoring, Logging und Troubleshooting

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende das Anmeldeprotokoll nach Richtlinie und Fehler auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende den Bericht-Modus vor der Aktivierung nutzen.
  * Nach Abschluss dieses Moduls kann der Lernende Änderungen an Richtlinien nachverfolgen.
  * Nach Abschluss dieses Moduls kann der Lernende Kennzahlen für den Betrieb bilden.
* **Voraussetzungen:** Modul 8.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Sign-in Logs lesen: CA-Status, angewendete Policies und Failure-Grund auswerten; Interaktive und nicht-interaktive Sign-ins unterscheiden | 1,25 |
| 9.2 | Report-only Auswertung: Success, Failure, User action required und Not applied interpretieren; Impact vor Enforcement bewerten | 1 |
| 9.3 | What-if Tool: Policy-Ergebnis für Benutzer, App und Bedingungen simulieren; Hypothesen vor Rollout validieren | 1 |
| 9.4 | Conditional Access Insights Workbook: Policy-Wirkung visualisieren; Trends und betroffene Benutzergruppen erkennen | 1 |
| 9.5 | Audit Logs und Change Tracking: Policy-Aenderungen nachvollziehen; Aendernde Person, Zeitpunkt und Objekt prüfen | 1 |
| 9.6 | Kusto- und Log-Analytics-Grundlagen: Sign-in Daten für Reports abfragen; Standardabfragen für Blockaden und MFA erstellen | 1,25 |
| 9.7 | Fehlerbilder im Helpdesk: MFA-Schleifen, Device-Fehler und App-Blockaden klassifizieren; Runbooks für First-Level-Support erstellen | 1,25 |
| 9.8 | Betriebskennzahlen: Blockrate, MFA-Rate, Risk Events und Ausnahmen messen; Policy Health regelmäßig reviewen | 2,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Anmeldeprotokoll und Bericht-Modus (Einheiten 9.1 und 9.2):** Führe `bash betrieb.sh` aus. Lies Schritt 1 und 2 und nenne die Fehler je Richtlinie und die betroffenen Benutzer. Erkläre, wer bei aktiver Richtlinie betroffen wäre.
2. **What-If und Auswertung (Einheiten 9.3 und 9.4):** Lies Schritt 3 und 4. Nenne die zutreffenden Richtlinien und das Ergebnis und rechne den Fehleranteil der Apps nach. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Änderungen und Abfragen (Einheiten 9.5 und 9.6):** Lies Schritt 5 und 6. Beschreibe die Änderungen zwischen den Ständen und die Entsprechung der Abfrage.
4. **Helpdesk und Kennzahlen (Einheiten 9.7 und 9.8):** Lies Schritt 7 und 8. Ordne die Symptome und rechne die Kennzahlen nach. Ergänze eine eigene Kennzahl.

#### Kontrollfragen

1. Was zeigt der Bericht-Modus?
2. Wozu What-If?
3. Wo stehen Änderungen an Richtlinien?
4. Was misst die MFA-Abdeckung?

### Modul 10: Governance, Compliance und Policy-Standards

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Verantwortlichkeiten für Richtlinien festlegen.
  * Nach Abschluss dieses Moduls kann der Lernende Soll und Ist eines Standardkatalogs vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Ausnahmen mit Besitzer und Ablauf verwalten.
  * Nach Abschluss dieses Moduls kann der Lernende Reviews und Berichte planen.
* **Voraussetzungen:** Modul 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | CA-Governance-Modell: Rollen, Verantwortlichkeiten und Genehmigungen definieren; Policy Owner und technischer Betreiber trennen | 1 |
| 10.2 | Policy-Standardkatalog: Baseline-, Admin-, Gast-, Risiko- und App-Policies standardisieren; Pflichtfelder für Dokumentation festlegen | 1 |
| 10.3 | Exception Management: Ausnahmen mit Grund, Ablaufdatum und Risiko erfassen; Regelmäßige Rezertifizierung etablieren | 1 |
| 10.4 | Compliance Mapping: CA Controls mit internen Standards verbinden; Nachweise für Audits vorbereiten | 1 |
| 10.5 | Change Management: Pilot, CAB, Kommunikationsplan und Rollback definieren; Aenderungen versionieren | 1 |
| 10.6 | Policy Reviews: Quartalsweise Wirksamkeit und Nutzung prüfen; Veraltete Policies und Dopplungen entfernen | 1 |
| 10.7 | Least Privilege für CA-Administration: Rollen für Policy-Verwaltung begrenzen; Admin-Aktivitäten überwachen | 1 |
| 10.8 | Reporting für Management: Risiken, Ausnahmen und Fortschritt kompakt darstellen; Entscheidungen mit Kennzahlen unterstützen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Rollen und Standardkatalog (Einheiten 10.1 und 10.2):** Führe `bash governance.sh` aus. Lies Schritt 1 und 2 und erkläre die Rollenverteilung. Nenne die fehlenden Richtlinien und die Abdeckung des Katalogs.
2. **Ausnahmen und Compliance (Einheiten 10.3 und 10.4):** Lies Schritt 3 und 4. Nenne die Befunde im Register und die Lücke bei der Zuordnung. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Änderung und Review (Einheiten 10.5 und 10.6):** Lies Schritt 5 und 6. Beschreibe die fehlende Angabe und das Vier-Augen-Prinzip. Erkläre, warum CA070 zu prüfen ist.
4. **Rechte und Bericht (Einheiten 10.7 und 10.8):** Lies Schritt 7 und 8. Begründe die Prüfung der Rolle von `ben` und schreibe den Managementbericht in eigenen Worten.

#### Kontrollfragen

1. Was bedeutet die Abdeckung des Katalogs?
2. Wann ist eine Ausnahme ein Befund?
3. Was verlangt das Vier-Augen-Prinzip?
4. Warum ist die Rolle Globaler Administrator zu prüfen?

### Modul 11: Automation, Microsoft Graph und Infrastructure as Code

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Richtlinien als versionierbare Daten behandeln.
  * Nach Abschluss dieses Moduls kann der Lernende Soll und Ist vergleichen und Drift erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende Änderungen vor dem Einspielen auf Aussperrung prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Berechtigungen der Automatisierung begrenzen.
* **Voraussetzungen:** Modul 10.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Graph-Modell für CA: Policy-Objekte, Bedingungen und Controls im API-Modell verstehen; JSON-Strukturen für Export und Review lesen | 1,25 |
| 11.2 | PowerShell-Grundlagen: CA-Policies auslesen und dokumentieren; Authentifizierung und Berechtigungen sicher planen | 1,25 |
| 11.3 | Export und Backup: Regelmäßige Exporte versionieren; Wiederherstellbarkeit und Vergleichbarkeit sicherstellen | 1 |
| 11.4 | Policy-as-Code: Desired State für CA definieren; Pull Request und Vier-Augen-Prinzip nutzen | 1,25 |
| 11.5 | Terraform und IaC-Konzepte: IaC-Pipeline für Entra-Konfiguration einordnen; State, Drift und Provider-Grenzen verstehen | 1 |
| 11.6 | Change-Validierung: JSON-Diff, What-if und Pilotgruppen kombinieren; Automatisierte Tests vor Enforcement planen | 1,25 |
| 11.7 | Secret- und Permission-Management: App-Registrierungen minimal berechtigen; Zertifikate, Managed Identity und Ablaufzeiten beachten | 1 |
| 11.8 | Rollback und Drift Detection: Ungeplante Aenderungen erkennen; Rückkehr zu letzter stabiler Version vorbereiten | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Richtlinien als Daten (Einheiten 11.1 und 11.2):** Führe `bash automation.sh` aus. Lies Schritt 1 und 2 und beschreibe die Struktur der JSON-Datei. Erkläre den Zweck der Prüfsumme.
2. **Prüfung und Drift (Einheiten 11.3 und 11.4):** Lies Schritt 3 und 4. Nenne die Befunde der Schema-Prüfung und die Abweichungen zwischen Soll und Ist. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Plan und Änderungsprüfung (Einheiten 11.5 und 11.6):** Lies Schritt 5 und 6. Erkläre den Plan vor der Anwendung und beschreibe, warum die neue Richtlinie nicht eingespielt werden darf.
4. **Berechtigungen und Zurückrollen (Einheiten 11.7 und 11.8):** Lies Schritt 7 und 8. Nenne den Punkt, der zu prüfen ist, und beschreibe die Wiederherstellung aus dem Export.

#### Kontrollfragen

1. Wozu Richtlinien als Code?
2. Was ist Drift?
3. Warum die Änderungsprüfung?
4. Wie sichert man den Zugriff der Automatisierung?

### Modul 12: Migration, Kosten, Resilienz und BCDR

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Bestand und Migrationspfad erfassen.
  * Nach Abschluss dieses Moduls kann der Lernende Kosten verschiedener Szenarien rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Einführung in Wellen planen.
  * Nach Abschluss dieses Moduls kann der Lernende Notfallzugang und Wiederherstellung üben.
* **Voraussetzungen:** Module 1 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Ist-Analyse und Migrationspfad: Bestehende MFA-, Netzwerk- und App-Regeln aufnehmen; Zielzustand und Ablösungsreihenfolge definieren | 1 |
| 12.2 | Lizenz- und Kostenbetrachtung: P1/P2-Funktionen gegen Anforderungen mappen; Kostenwirkung von Risiko- und Governance-Funktionen bewerten | 1 |
| 12.3 | Ablösung alter MFA-Modelle: Per-user MFA und Security Defaults einordnen; Uebergang zu CA-basierten Policies planen | 1 |
| 12.4 | Rollout- und Kommunikationsplan: Pilot, Wellen, Supportfenster und Benutzerkommunikation planen; Helpdesk und FAQ vorbereiten | 1 |
| 12.5 | Resilienz und Break-Glass-Test: Notfallzugriff regelmäßig testen; Monitoring für Break-Glass-Anmeldungen einrichten | 1 |
| 12.6 | BCDR für CA-Konfiguration: Backup, Export, Dokumentation und Wiederherstellung planen; Abhängigkeiten zu Entra, Intune und Netzwerk erfassen | 1 |
| 12.7 | Kontinuierliche Verbesserung: Metriken in Verbesserungsplan überführen; Policy-Set gegen neue Anforderungen aktualisieren | 1 |
| 12.8 | Abschlussarchitektur und Roadmap: Reifegrad bewerten; 30-60-90-Tage-Roadmap für CA erstellen | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Bestand und Kosten (Einheiten 12.1 und 12.2):** Führe `bash migration.sh` aus. Lies Schritt 1 und 2 und nenne die Befunde im Bestand. Rechne die Kosten nach und ändere Preis und Zahl.
2. **Ablösung und Wellen (Einheiten 12.3 und 12.4):** Lies Schritt 3 und 4. Beschreibe den Weg zur Richtlinie „MFA für alle“ und rechne die Summe der Wellen nach. Optional (nicht ausgeführt): Wiederhole das in einem Entra-Testtenant im Bericht-Modus und vergleiche.
3. **Notfallkonto und Wiederanlauf (Einheiten 12.5 und 12.6):** Lies Schritt 5 und 6. Erkläre, warum der Test überfällig ist, und beschreibe den nächsten Schritt der Wiederherstellung.
4. **Verbesserung und Zielbild (Einheiten 12.7 und 12.8):** Lies Schritt 7 und 8. Beschreibe den Verlauf der Abdeckung und erweitere den Fahrplan um eine eigene Zeile.

#### Kontrollfragen

1. Was ist der erste Schritt der Migration?
2. Warum Wellen?
3. Wie oft ist das Notfallkonto zu testen?
4. Was fehlt bei der Wiederherstellung?
