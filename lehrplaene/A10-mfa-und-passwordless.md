# Lehrplan: MFA und Passwordless: Support-Sicht

| | |
|---|---|
| **Zielgruppe** | IT-Support im 1st und 2nd Level (Österreich/EU) |
| **Vorkenntnisse** | Konten und Anmeldung in Microsoft 365 (P75 Modul 2 empfohlen) |
| **Gesamtumfang** | 8 Module, 33 UE zu 45 Minuten (24,75 Stunden) |
| **Fokus-Technologien** | Microsoft Entra ID, Microsoft Authenticator, Temporary Access Pass, Passkeys/FIDO2, Windows Hello for Business |
| **Thematische Abgrenzung (Out of Scope)** | Zertifikatsanmeldung, Smartcards, Automatisierung mit Graph/IaC, Kosten, Governance, BCDR; Conditional Access und Rollout-Planung nur am Rand (P28) |

> Stand 03.12.2026: Entwurf, von AnsibleArtisan4711 noch nicht geprüft.

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Faktoren und Methoden | 1 | 4 |
| 2 | Richtlinie und registrierte Methoden lesen | 1 | 4 |
| 3 | Microsoft Authenticator und neues Handy | 1 | 4 |
| 4 | Verlorener Faktor: Identität prüfen und wiederherstellen | 1 | 5 |
| 5 | Gesperrtes Konto und Anmeldeprotokolle | 1 | 4 |
| 6 | Passkeys und FIDO2 | 1 | 4 |
| 7 | Windows Hello for Business | 1 | 4 |
| 8 | Umstellung weg von SMS und Anruf, Abschlussfälle | 1 | 4 |
| **Gesamt** | | Priorität 1: 8, Priorität 2: 0 | **33** |

Priorität 1 ist Pflicht, Priorität 2 Vertiefung. Kein Pflichtmodul setzt ein Modul mit Priorität 2 voraus.

### 2. Quellen

- Microsoft, „Passkeys by default and retirement of Microsoft-provided SMS and voice authentication“, gelesen 03.12.2026, <https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement>
- Microsoft, „Configure Temporary Access Pass“, <https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass>
- Microsoft, „Manage user authentication methods“, <https://learn.microsoft.com/entra/identity/authentication/howto-mfa-userdevicesettings>
- Microsoft, „Authentication methods policy overview“, <https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods-manage>
- Microsoft, „Transfer Microsoft Authenticator account entries to a new phone“, <https://learn.microsoft.com/entra/identity/authentication/how-to-transfer-authenticator-new-phone>
- Microsoft, „How to enable passkeys (FIDO2)“, <https://learn.microsoft.com/entra/identity/authentication/how-to-authentication-passkeys-fido2>
- Microsoft, „PIN reset“ (Windows Hello for Business), <https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/pin-reset>

### 3. Labor-Setup & Rahmenbedingungen

- **erforderlich ab Modul 1:** Microsoft-Entra-Testtenant mit Testkonten (anna.test, bernd.test, support1) und mindestens zwei Administratorkonten, damit du dich nicht aussperrst. Lizenzbedarf für einzelne Funktionen vorab prüfen.
- **erforderlich ab Modul 3:** ein Smartphone, auf dem du Testkonten in Microsoft Authenticator einrichten darfst.
- **erforderlich in Modul 7:** Windows-11-VM, die mit dem Testtenant verbunden ist; für Windows Hello gegebenenfalls virtuelles TPM.
- Keinen produktiven Tenant und kein produktives Konto verwenden.

## B. Detaillierter Modulaufbau

### Modul 1: Faktoren und Methoden

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Faktoren und gängige Methoden unterscheiden
    * erklären, was phishing-resistent bedeutet
    * einem Anwender eine passende Methode erklären
* **Voraussetzungen:** keine Vormodule

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Faktoren und MFA | 2 |
| 1.2 | Methoden und ihre Stärke | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Einordnen:** Ordne ein: Kennwort, SMS-Code, Authenticator-Bestätigung, TOTP-Code, Passkey, Windows Hello, Temporary Access Pass. Welchen Faktor nutzt die Methode, und wofür ist sie gedacht?
2. **Erklären in 90 Sekunden:** Schreibe eine verständliche Erklärung für eine Kollegin: „Warum reicht mein Kennwort nicht?“

#### Kontrollfragen

1. Nenne die drei Faktorarten.
2. Warum ist ein SMS-Code schwächer als ein Passkey?
3. Was tut ein Anwender bei unerwarteter Anfrage?

### Modul 2: Richtlinie und registrierte Methoden lesen

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * die Authentication-Methods-Richtlinie lesen
    * die Methoden eines Benutzers prüfen
    * die für den Support nötige Rolle benennen
* **Voraussetzungen:** Modul 1

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Richtlinie: wer darf welche Methode | 1 |
| 2.2 | Security Info und Methoden eines Benutzers | 2 |
| 2.3 | Rollen im Support | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Richtlinie lesen:** Notiere für den Testtenant je Methode: aktiv?, für wen? Ändere nichts.
2. **Zwei Sichten:** Registriere für anna.test zwei Methoden unter https://aka.ms/mysecurityinfo und vergleiche mit der Ansicht „Authentication methods“ des Benutzers im Admin Center.
3. **Rollenblatt:** Wer darf: Methoden normaler Benutzer zurücksetzen, TAP für Administratoren erstellen, die TAP-Richtlinie ändern?

#### Kontrollfragen

1. Wo verwalten Anwender ihre Methoden selbst?
2. Welche Rolle ändert die Richtlinie?
3. Warum zwei Methoden?

### Modul 3: Microsoft Authenticator und neues Handy

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Authenticator einrichten
    * einen geplanten Gerätewechsel anleiten
    * erklären, was eine Sicherung nicht leistet
* **Voraussetzungen:** Modul 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Einrichten und Zahlenabgleich | 2 |
| 3.2 | Gerätewechsel mit und ohne altes Handy | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Einrichten:** Richte Authenticator für anna.test ein und melde dich an. Schreibe eine Anleitung mit höchstens acht Schritten.
2. **Anleitung Handywechsel:** Schreibe ein Merkblatt „Neues Diensthandy“ und den Ablauf für den Fall, dass das alte schon gelöscht ist.

#### Kontrollfragen

1. Überträgt die Sicherung die Anmeldung eines Geschäftskontos?
2. Wann darf das alte Handy weg?
3. Was ist mit Passkeys, die nur am alten Gerät liegen?

### Modul 4: Verlorener Faktor: Identität prüfen und wiederherstellen

* **Priorität:** 1
* **Zeitaufwand:** 5 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * eine Identitätsprüfung vor jeder Wiederherstellung durchführen
    * einen Temporary Access Pass sicher einsetzen
    * zwischen TAP, Neuregistrierung und Sitzungswiderruf wählen
* **Voraussetzungen:** Module 2 und 3

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Identitätsprüfung und Social Engineering | 1 |
| 4.2 | Temporary Access Pass | 2 |
| 4.3 | Neuregistrierung und Sitzungswiderruf | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Verfahren festlegen:** Entwirf eine Identitätsprüfung für Anrufe. Warum genügen Name, Personalnummer und Absenderadresse nicht?
2. **TAP ausstellen:** Falls im Testtenant aktiviert: Erstelle für bernd.test einen einmaligen TAP mit kurzer Laufzeit, richte damit eine Methode ein. Dokumentiere ohne den Code.
3. **Welche Maßnahme?:** Entscheide: (a) Handy defekt, zweite Methode vorhanden; (b) Handy gestohlen; (c) alle Methoden weg.

#### Kontrollfragen

1. Wofür dient ein TAP?
2. Was löscht „Require re-register MFA“?
3. Warum vorher die Identität prüfen?

### Modul 5: Gesperrtes Konto und Anmeldeprotokolle

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * Sperrursachen unterscheiden
    * Anmeldeprotokolle auswerten
    * einen Verdachtsfall eskalieren
* **Voraussetzungen:** Modul 4

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Sperren: Konto deaktiviert, intelligente Sperre, Richtlinie | 2 |
| 5.2 | Anmeldeprotokoll lesen | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Ursachenbaum:** Zeichne für „Ich komme nicht rein“ einen Entscheidungsbaum.
2. **Protokoll lesen:** Erzeuge mit bernd.test einige Fehlversuche und eine erfolgreiche Anmeldung. Notiere Zeit, Anwendung, Status, Fehlercode, Ort. Löse keine Sperre absichtlich auf fremden Konten aus.

#### Kontrollfragen

1. Deaktiviert oder vorübergehend gesperrt, was ist der Unterschied?
2. Was notierst du aus dem Protokoll?
3. Wann eskalierst du?

### Modul 6: Passkeys und FIDO2

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * synchronisierte und gerätegebundene Passkeys unterscheiden
    * eine Registrierung begleiten
    * häufige Hürden prüfen
* **Voraussetzungen:** Module 1 und 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Arten und Voraussetzungen | 2 |
| 6.2 | Registrieren, anmelden, entfernen | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Vergleich:** Vergleiche beide Arten nach: Verlust des Geräts, privates Gerät, Verwaltung durch die Organisation.
2. **Registrieren:** Registriere im Testtenant einen Passkey für anna.test (Authenticator oder Sicherheitsschlüssel), melde dich an, entferne ihn wieder.

#### Kontrollfragen

1. Warum ist ein Passkey phishing-resistent?
2. Was ist vor der Registrierung nötig?
3. Wer legt fest, welche Passkeys erlaubt sind?

### Modul 7: Windows Hello for Business

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * PIN und Biometrie bei Windows Hello erklären
    * das Zurücksetzen der PIN anleiten
    * Voraussetzungen und Risiken eines Zurücksetzens nennen
* **Voraussetzungen:** Module 1 und 2

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Funktionsweise und Einrichtung | 2 |
| 7.2 | PIN vergessen und Biometrie streikt | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Erklären:** Warum ist eine kurze PIN hier nicht so schwach wie ein kurzes Kennwort? Richte Windows Hello in der VM ein, falls möglich.
2. **PIN vergessen:** Führe in der VM „PIN vergessen“ über Einstellungen > Konten > Anmeldeoptionen aus und beschreibe den Weg vom Sperrbildschirm.

#### Kontrollfragen

1. Wird die PIN an Microsoft übertragen?
2. Was passiert beim destruktiven Zurücksetzen?
3. Was prüfst du bei hybriden Geräten?

### Modul 8: Umstellung weg von SMS und Anruf, Abschlussfälle

* **Priorität:** 1
* **Zeitaufwand:** 4 UE
* **Überprüfbare Lernziele:** Nach Abschluss dieses Moduls kann der Lernende …
    * die Termine zur Abschaltung von SMS und Anruf einordnen
    * betroffene Anwender verständlich informieren
    * Anmeldefälle durchgängig bearbeiten
* **Voraussetzungen:** Module 1 bis 7

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | SMS und Anruf: was sich ändert | 1 |
| 8.2 | Anwenderkommunikation | 1 |
| 8.3 | Fallbearbeitung | 2 |

#### Praxisaufgaben (Hands-on Lab)

1. **Termine:** Trage in einen Zeitstrahl ein, was laut Microsoft Learn am 01.09.2026, 01.02.2027 und 01.07.2027 passiert. Wer ist jeweils betroffen?
2. **Rundschreiben:** Schreibe eine Nachricht an betroffene Anwender: was, warum, bis wann, was tun, wo Hilfe.
3. **Drei Fälle:** Bearbeite: (a) neues Handy, altes verkauft; (b) viele unerwartete Anfragen in der Nacht; (c) nach dem 01.02.2027 verlangt die Anmeldung plötzlich einen Passkey.

#### Kontrollfragen

1. Ab wann entfällt SMS für normale Benutzer?
2. Was muss tun, wer dann nur SMS hatte?
3. Welche Gruppen haben den späteren Termin?
