# Lehrplan: Betriebssysteme

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren bzw. Systemtechniker (Raum Österreich/EU) |
| **Vorkenntnisse** | Grundkenntnisse im Umgang mit Windows oder Linux (Dateien, Programme, Befehlszeile); keine Administrationserfahrung nötig |
| **Gesamtumfang** | 12 Module, 106 UE (zu 45 Minuten; 79,5 Stunden) |
| **Fokus-Technologien** | Aufbau und Aufgaben eines Betriebssystems, Start von Firmware bis Anmeldung, Installation, Partitionen und Dateisysteme, Prozesse und CPU-Scheduling, Speicherverwaltung und I/O, Benutzer und Zugriffskontrolle, Dienste und Pakete, Netzwerk im Betriebssystem, Monitoring und Fehlersuche, Härtung und Compliance, Automatisierung und Konfigurationsmanagement, Backup, Migration und Lifecycle |
| **Thematische Abgrenzung (Out of Scope)** | Der Kurs ersetzt weder die Herstellerdokumentation noch eine Windows-Umgebung. **Es lief kein Windows:** Die Übungsskripte zeigen die Konzepte an Linux (Ubuntu 24.04.5) und an Python-Modellen; Windows-Werkzeuge (NTFS-ACLs, ReFS, UAC, Ereignisanzeige, perfmon, PowerShell, winget, WSUS, BitLocker, AppLocker, DSC) sind als Text beschrieben und als „nicht ausgeführt“ gekennzeichnet. Ein Linux-Befehl ist keine Aussage über das Verhalten unter Windows. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2) | Stunden (UE) |
|---|---|---|---|
| 1 | Einordnung und Architektur von Betriebssystemen | 1 | 8 |
| 2 | Hardwarebezug, Bootprozess und Startumgebung | 1 | 8 |
| 3 | Installation, Partitionierung und Dateisysteme | 1 | 10 |
| 4 | Prozesse, Threads und CPU-Scheduling | 1 | 8 |
| 5 | Speicherverwaltung und I/O | 1 | 8 |
| 6 | Benutzer, Gruppen und Zugriffskontrolle | 1 | 8 |
| 7 | Dienste, Pakete und Software-Lifecycle | 2 | 8 |
| 8 | Netzwerkgrundlagen im Betriebssystem | 2 | 8 |
| 9 | Monitoring, Logging und Troubleshooting | 1 | 10 |
| 10 | Security, Hardening und Compliance | 1 | 10 |
| 11 | Automation, Scripting und Konfigurationsmanagement | 2 | 10 |
| 12 | Backup, Migration, Recovery und Lifecycle | 1 | 10 |
| **Gesamt** | 12 Module | 9 × Priorität 1, 3 × Priorität 2 | **106** |

**Priorität 1** (Pflicht) sind die Module 1, 2, 3, 4, 5, 6, 9, 10 und 12 (80 UE). **Priorität 2** (Vertiefung, kann bei Zeitmangel entfallen) sind die Module 7, 8 und 11 (26 UE). Die Prioritäten stammen unverändert aus dem Excel-Lehrplan.

### 2. Quellen

**Gelesen:** Der Excel-Lehrplan „Betriebssysteme“ (Kopie; Original unverändert) mit 12 Modulen, 96 Lerneinheiten und 106 UE. Es wurde **keine externe Quelle** (Herstellerdokumentation, Normen, Lifecycle-Seiten) gelesen. Alle Aussagen zu Windows und alle Herstellerangaben sind Fachwissen und **nicht bestätigt**; Befehle sind im Befehls-Prüfstand (`befehle-nicht-bestaetigt.md`) einzeln als echt, Modell oder nicht ausgeführt markiert. Support-Enden und andere Fristen von Herstellern werden **bewusst nicht genannt**, weil sie sich ändern; Modul 12 zeigt stattdessen die Methode, sie aus der Herstellerseite mit Datum zu entnehmen.

**Abweichung vom Excel-Lehrplan:** Keine inhaltliche. Die Lerneinheiten, Module, Reihenfolge, Prioritäten und UE-Summen je Modul sind übernommen; die Einheitenstunden der Module 3, 9, 10, 11 und 12 (Excel: 1,2 h je Einheit, Summe 9,6) sind auf 1,25 UE angehoben, damit die Einheiten die Modulsumme von 10 UE ergeben (siehe `lehrplan-korrekturen.md`).

### 3. Labor-Setup & Rahmenbedingungen

**Labor laut Lehrplan:** eine Windows-11-Client-VM und eine Windows-Server-VM auf einem privaten Hyper-V-Switch ohne Verbindung zum Heimnetz; Snapshots vor jeder Übung. Das Hyper-V-Labor wurde **nicht** aufgebaut, und es lief **kein Windows**.

**Skripte:** Alle Übungsskripte laufen unter Linux als root im Sandkasten `/tmp/os01` (Netzwerk-Namensräume mit Präfix `os`, Ports über 1024), starten Hintergrunddienste und räumen am Ende auf. Modul 2 startet mit QEMU (ohne KVM, nur Softwareemulation) und OVMF eine Mini-Linux-Umgebung per UEFI und GRUB und braucht daher einige Minuten.

**Nicht ausgeführt, weil im Container nicht möglich:** alle Windows-Werkzeuge, LVM und mdadm (kein Device-Mapper/md im Kernel), VFAT/NTFS-Kerneltreiber (NTFS über ntfs-3g, FAT über mtools), IPv6 (nur Rechnung), `tc netem` (Paketverlust per nftables), PowerShell, ReFS, systemd als Init-System, Zuordnung von LUKS-Geräten (nur Header-Operationen).

## B. Detaillierter Modulaufbau

### Modul 1: Einordnung und Architektur von Betriebssystemen

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende die Aufgaben eines Betriebssystems und die Trennung von Kernel und User-Space erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Systemaufrufe mit `strace` sichtbar machen und ihre Kosten gegenüber Funktionsaufrufen einordnen.
  * Nach Abschluss dieses Moduls kann der Lernende Betriebssystemfamilien und Architekturmodelle (monolithisch, Microkernel) vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Container und virtuelle Maschinen am Beispiel von Namensräumen abgrenzen.
* **Voraussetzungen:** Grundkenntnisse in Windows oder Linux.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 1.1 | Rolle des Betriebssystems: Ressourcen zwischen Anwendungen und Hardware vermitteln; Isolierung, Stabilität und Benutzerkomfort erklären | 1 |
| 1.2 | Betriebssystemfamilien: Windows, Linux, macOS, Unix und RTOS unterscheiden; Typische Einsatzfelder ableiten | 1 |
| 1.3 | Kernel und User-Space: Schutztrennung und Verantwortlichkeiten verstehen; Grenzen von Systemaufrufen benennen | 1 |
| 1.4 | Systemaufrufe und APIs: Aufrufpfad von Anwendung zu Kernel nachverfolgen; Praxisbezug zu POSIX und Win32 herstellen | 1 |
| 1.5 | Monolithisch vs. Microkernel: Architekturmodelle vergleichen; Auswirkungen auf Performance und Wartbarkeit bewerten | 1 |
| 1.6 | Shell, GUI und Dienste: Bedien- und Hintergrundkomponenten abgrenzen; Interaktive und nicht interaktive Nutzung verstehen | 1 |
| 1.7 | Mehrbenutzer- und Mehrtaskingkonzepte: Parallelbetrieb von Benutzern und Prozessen erklären; Ressourcenkonflikte erkennen | 1 |
| 1.8 | Virtualisierung auf OS-Ebene: Abgrenzung zwischen Host, Gast und Container vorbereiten; Grundlegende Betriebsmodelle einordnen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Rolle und Familien (Einheiten 1.1 und 1.2):** Führe `bash architektur.sh` aus. Lies Schritt 1 (Kernel, Distribution, CPUs, RAM) und nenne drei Aufgaben, die das Betriebssystem zwischen Anwendung und Hardware übernimmt. Ordne Windows, Linux, macOS, Unix und ein RTOS je einem typischen Einsatzfeld zu und begründe die Wahl für einen Server, einen Büro-Client und ein Steuergerät.
2. **Kernel, User-Space, Systemaufrufe (Einheiten 1.3 und 1.4):** Lies Schritt 2 (Zugriff auf eine Kerneladresse endet mit Signal 11, Exit-Status 139) und Schritt 3 und 4 (`strace` von `cat` und `ls`). Erkläre, warum das Programm nicht selbst auf den Kernelspeicher zugreifen darf und welche Aufrufe `cat` stattdessen nutzt. Ordne in Schritt 5 `read`, `write`, `open` und `fork` den Windows-Aufrufen `ReadFile`, `WriteFile`, `CreateFile` und `CreateProcess` zu.
3. **Architekturmodelle und Bedienung (Einheiten 1.5 und 1.6):** Lies in Schritt 6 die drei Zeiten (Funktionsaufruf, Systemaufruf, Pipe) und das Verhältnis. Leite daraus ab, warum ein Microkernel mit Treibern als eigene Prozesse mehr Nachrichten austauscht als ein monolithischer Kernel Funktionsaufrufe. Lies in Schritt 7 die Flags interaktiver und nicht interaktiver Shells und erkläre, woran ein Dienst ohne Terminal zu erkennen ist.
4. **Mehrbenutzer und Virtualisierung (Einheiten 1.7 und 1.8):** Lies in Schritt 8, warum Benutzer 2002 den Prozess von Benutzer 2001 nicht beenden darf, root aber schon. Lies in Schritt 9 den Vergleich von Host und Namensraum (Hostname, sichtbare Prozesse, Kernel) und erkläre den Unterschied zwischen Container, VM und Host.

#### Kontrollfragen

1. Warum endet der Zugriff auf eine Kerneladresse aus einem Benutzerprogramm mit Exit-Status 139?
2. Wie viel teurer ist ein Systemaufruf als ein Funktionsaufruf, und was folgt daraus für Microkernel?
3. Was teilen sich Host und Container, was nicht?
4. Woran erkennt man einen Hintergrunddienst ohne Terminal in `ps`?

### Modul 2: Hardwarebezug, Bootprozess und Startumgebung

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den Startweg von der Firmware über den Bootloader und den Kernel bis zur Anmeldung nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende BIOS- und UEFI-Start an einem eigenen Bootsektor und an einer GPT-Platte mit EFI-Systempartition vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende Secure Boot und Messwertketten (Measured Boot) erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Startparameter, Rettungsmodus und Startfehler lesen und dokumentieren.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 2.1 | Hardwaregrundlagen für OS: CPU, RAM, Storage, Busse und Geräteklassen für den OS-Betrieb einordnen; Schnittstellen wie SATA, NVMe und USB benennen | 1 |
| 2.2 | BIOS und UEFI: Alte und moderne Firmwarekonzepte vergleichen; Firmwarefunktionen für den Systemstart verstehen | 1 |
| 2.3 | Secure Boot und Trust Chain: Vertrauenskette beim Start erklären; Einfluss auf signierte Bootloader und Kernel markieren | 1 |
| 2.4 | Bootloader: GRUB, Windows Boot Manager und deren Aufgaben vergleichen; Konfigurationsorte und typische Fehlerbilder kennen | 1 |
| 2.5 | Kernel-Initialisierung: Treiber, Root-Dateisystem und Startparameter nachvollziehen; Startmeldungen lesen | 1 |
| 2.6 | Init-Systeme: systemd, SysV-Init und Windows-Service-Start einordnen; Targets, Runlevel und Autostart verstehen | 1 |
| 2.7 | Anmeldephase und Profilumgebung: Lokale und zentrale Login-Komponenten benennen; Shell- und Benutzerprofilpfad nachvollziehen | 1 |
| 2.8 | Boot-Troubleshooting: Recovery-Optionen, Safe Mode und Rettungsmedien anwenden; Typische Startfehler strukturiert dokumentieren | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Hardware und Firmware (Einheiten 2.1 und 2.2):** Führe `bash boot.sh` aus (einige Minuten, die Emulation ist langsam). Lies Schritt 1 (CPU, Datenträger, Busse) und nenne je ein Beispiel für CPU, RAM, Speicher, Bus und Schnittstelle. Lies Schritt 2: Warum startet der Bootsektor mit der Signatur `55 AA`, und was meldet die BIOS-Firmware bei der leeren Platte?
2. **Sicherer Start und Bootloader (Einheiten 2.3 und 2.4):** Lies Schritt 6 und erkläre, warum dieselbe Platte mit Secure-Boot-Firmware mit „Access Denied“ scheitert. Lies in Schritt 4 die EFI-Systempartition (`EFI/BOOT/BOOTX64.EFI`) und die `grub.cfg` und beschreibe, welche Aufgabe `search`, `linux` und `initrd` haben. Vergleiche GRUB mit dem Windows Boot Manager (Fachwissen).
3. **Kernel, Init und Targets (Einheiten 2.5 und 2.6):** Lies in Schritt 5 die Startkette von der Firmware bis zur Anmeldung und ordne den Zeilen `BdsDxe`, `GNU GRUB`, `Command line`, `Run /init as init process`, `[rcS]` und `[anmeldung]` je eine Phase zu. Erkläre, welche Rolle `lab.mode=rescue` spielt (Schritt 8) und wie systemd-Targets oder SysV-Runlevel dasselbe leisten.
4. **Anmeldung und Fehlersuche (Einheiten 2.7 und 2.8):** Lies in Schritt 5 die Anmeldephase (`/etc/profile`, `~/.profile`) und beschreibe, in welcher Reihenfolge ein Profil geladen wird. Starte nach Schritt 8 den fehlerhaften Fall (`rdinit=/gibtsnicht`) und schreibe das Fehlerbild nach dem Muster Symptom, Ursache, Behebung auf. Nenne für Windows Safe Mode und Windows RE als Gegenstücke (nicht ausgeführt).

#### Kontrollfragen

1. Wodurch erkennt das BIOS einen bootfähigen Datenträger?
2. Warum startet die Platte mit Secure-Boot-Firmware nicht?
3. Welche Vertrauenskette entsteht beim Measured Boot?
4. Welche Meldung zeigt, dass der Kernel sein erstes Programm nicht findet?

### Modul 3: Installation, Partitionierung und Dateisysteme

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Installationswege (interaktiv, unbeaufsichtigt, Image, PXE) unterscheiden und Konfigurationsdateien auf Schema und Syntax prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende MBR und GPT sowie Grenzen und Bootfähigkeit vergleichen und ein Partitionslayout begründen.
  * Nach Abschluss dieses Moduls kann der Lernende ext4, XFS, Btrfs und NTFS an echten Dateisystemen vergleichen.
  * Nach Abschluss dieses Moduls kann der Lernende fstab prüfen und ein beschädigtes Dateisystem reparieren.
* **Voraussetzungen:** Modul 1 und 2.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 3.1 | Installationswege: Interaktive, unbeaufsichtigte und imagebasierte Installation vergleichen; Netzwerk- und PXE-basierte Verfahren einordnen | 1,25 |
| 3.2 | Partitionstabellen: MBR und GPT technisch unterscheiden; Einfluss auf Bootfähigkeit und Datenträgergrenzen verstehen | 1,25 |
| 3.3 | Partitionierungsstrategien: System-, Daten-, EFI- und Recovery-Partitionen planen; Trennung von OS und Nutzdaten begründen | 1,25 |
| 3.4 | Volumes und RAID-Grundlagen: Basiswissen zu LVM, Storage Spaces und Software-RAID erwerben; Flexibilität und Redundanz gegeneinander abwägen | 1,25 |
| 3.5 | Dateisysteme unter Linux: ext4, XFS, Btrfs nach Stärken und Grenzen vergleichen; Journaling und Snapshots erklären | 1,25 |
| 3.6 | Dateisysteme unter Windows: NTFS, ReFS und FAT-Varianten fachlich einordnen; Berechtigungen, Streams und Quotas benennen | 1,25 |
| 3.7 | Mounting und Laufwerksintegration: Mountpoints, Laufwerksbuchstaben und fstab-Konfiguration verstehen; Automount und Wechselmedien sicher handhaben | 1,25 |
| 3.8 | Prüfung und Reparatur: fsck, chkdsk und SMART-Diagnose einsetzen; Beschädigungen und Inkonsistenzen erkennen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Installationswege und Partitionstabellen (Einheiten 3.1 und 3.2):** Führe `bash dateisysteme.sh` aus. Lies Schritt 1 (cloud-init-Schema, dnsmasq-Syntaxprüfung, `unattend.xml`) und ordne die drei Dateien den Installationswegen zu. Lies Schritt 2 und beschreibe vier Unterschiede zwischen MBR und GPT (Grenze, Anzahl der Partitionen, Schutz, Sicherungs-Header).
2. **Layout, Volumes und RAID (Einheiten 3.3 und 3.4):** Lies in Schritt 3 das Layout für 256 GB und begründe die Trennung von System und Daten. Lies in Schritt 4 den Ausfall eines Geräts im Btrfs-RAID1 (Prüfsumme gleich) und die XOR-Parität. Nenne, warum LVM und mdadm hier nicht ausgeführt wurden, und beschreibe Storage Spaces als Windows-Gegenstück (nicht ausgeführt).
3. **Dateisysteme Linux und Windows (Einheiten 3.5 und 3.6):** Lies in Schritt 5 `dumpe2fs`, `xfs_info` und den Btrfs-Snapshot und nenne zu jedem Dateisystem eine Stärke. Lies Schritt 6 (NTFS-Datenstrom, FAT32-Grenze) und erkläre, warum die Dateigröße laut `ls` 12 Byte beträgt, obwohl ein versteckter Inhalt existiert.
4. **Mounting, Prüfung, Reparatur (Einheiten 3.7 und 3.8):** Lies in Schritt 7 die Prüfung der `fstab` (`findmnt --verify`) und die Folgen von `ro`. Lies in Schritt 8 die Reparatur mit dem Sicherungs-Superblock und schreibe die Reihenfolge Prüfen, Sichern, Reparieren, Verifizieren auf. Ordne `fsck`, `xfs_repair`, `btrfs check` und `chkdsk` einander zu.

#### Kontrollfragen

1. Warum kann eine MBR-Tabelle keine Partition über 2 TiB anlegen?
2. Was zeigt der Ausfall eines Geräts im Btrfs-RAID1?
3. Warum ist ein Btrfs-Snapshot schreibgeschützt nützlich?
4. Was passiert bei einem beschädigten Superblock?
5. Welche Prüfung findet Fehler in der `fstab`, bevor das System neu startet?

### Modul 4: Prozesse, Threads und CPU-Scheduling

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den Lebenszyklus eines Prozesses (fork, exec, wait) und seine Zustände aus `/proc` lesen.
  * Nach Abschluss dieses Moduls kann der Lernende Threads und gemeinsamen Speicher von Prozessen abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende Prioritäten und Kontextwechsel messen und deuten.
  * Nach Abschluss dieses Moduls kann der Lernende Race Condition, Mutex und Deadlock erkennen und Hänger klassifizieren.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 4.1 | Prozessmodell: Prozess als Ausführungskontext mit PID, Adressraum und Ressourcen definieren; Lebenszyklus von Start bis Terminierung beschreiben | 1 |
| 4.2 | Threads und Parallelität: Threads innerhalb eines Prozesses einordnen; Vorteile und Risiken von Nebenläufigkeit erklären | 1 |
| 4.3 | Scheduling-Grundlagen: Zeitscheiben, Prioritäten und Fairnessmodelle verstehen; Interaktivität und Durchsatz unterscheiden | 1 |
| 4.4 | Kontextwechsel: Ablauf und Kosten eines Kontextwechsels skizzieren; Auswirkungen auf Performance erklären | 1 |
| 4.5 | Synchronisation: Mutex, Semaphore und Locks als Grundbegriffe kennen; Race Conditions und Deadlocks identifizieren | 1 |
| 4.6 | Prozesswerkzeuge Linux: ps, top, htop, nice und kill praxisnah nutzen; CPU-Last pro Prozess interpretieren | 1 |
| 4.7 | Prozesswerkzeuge Windows: Task-Manager, Ressourcenmonitor und Process Explorer einordnen; Prioritätsklassen interpretieren | 1 |
| 4.8 | Troubleshooting bei Hangs: Blockierte Prozesse, Zombie-Prozesse und Endlosschleifen unterscheiden; Gezielte Gegenmaßnahmen ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Prozess und Threads (Einheiten 4.1 und 4.2):** Führe `bash prozesse.sh` aus. Lies Schritt 1 (PID, Elternprozess, `exec`, Zustände S, T, Z) und beschreibe fork, exec und wait mit den Prozessnummern der Ausgabe. Lies Schritt 2 und erkläre, warum die Threads eine PID, aber verschiedene TIDs haben.
2. **Scheduling und Kontextwechsel (Einheiten 4.3 und 4.4):** Lies in Schritt 3 die CPU-Verteilung bei nice 0 gegen nice 10 auf einer CPU und in Schritt 4 den Vergleich derselben und zweier CPUs. Erkläre, warum der Austausch auf zwei CPUs hier langsamer ist, und nenne eine Folge für die Wahl von Threads.
3. **Synchronisation und Linux-Werkzeuge (Einheiten 4.5 und 4.6):** Lies in Schritt 5 die Zählung ohne und mit Mutex und den Deadlock-Versuch und formuliere die Regel, die ihn verhindert. Lies in Schritt 6 `ps`, `renice` und `top` und erkläre die Spalten NI, STAT und %CPU.
4. **Windows-Werkzeuge und Hänger (Einheiten 4.7 und 4.8):** Beschreibe zu den vier Fehlerbildern aus Schritt 8 (Busy-Loop, blockiert, angehalten, Zombie) das Merkmal in `ps` und die Gegenmaßnahme. Nenne zu Task-Manager, Ressourcenmonitor und Process Explorer je eine Anwendung (Text, nicht ausgeführt).

#### Kontrollfragen

1. Woran erkennt man einen Zombie-Prozess, und wie wird er beseitigt?
2. Wie verteilt der Scheduler die CPU bei nice 0 und nice 10 auf einer CPU?
3. Warum verliert ein Zähler ohne Schutz Zählungen?
4. Wie verhindert man einen Deadlock mit zwei Sperren?

### Modul 5: Speicherverwaltung und I/O

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende virtuellen Speicher und Seitentabellen mit gemessenen PFN erklären.
  * Nach Abschluss dieses Moduls kann der Lernende Seitenfehler, Austauschverfahren und die Belady-Anomalie berechnen.
  * Nach Abschluss dieses Moduls kann der Lernende Auslagerung (Swap) und OOM-Kill unter einer Speichergrenze beobachten.
  * Nach Abschluss dieses Moduls kann der Lernende Seitencache, Write-Back, IOPS, Latenz und Durchsatz messen und deuten.
* **Voraussetzungen:** Modul 1 und 4.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 5.1 | Virtueller Speicher: Adressräume und Speicherisolation erklären; Abbildung zwischen virtuellem und physischem Speicher verstehen | 1 |
| 5.2 | Paging und Swapping: Page Faults, Auslagerung und Swap-Dateien beschreiben; Leistungsfolgen bei Speicherknappheit bewerten | 1 |
| 5.3 | Speicherzuteilung: Heap, Stack und Shared Memory voneinander abgrenzen; Grundlagen von Speicherfragmentierung benennen | 1 |
| 5.4 | Caching und Buffering: Seiten-Cache, Write-Back und Read-Ahead nachvollziehen; Einfluss auf Performance und Datenkonsistenz erklären | 1 |
| 5.5 | I/O-Pfade: Datei-, Block- und Netzwerk-I/O unterscheiden; Interrupts und DMA grundlegend einordnen | 1 |
| 5.6 | Performance-Metriken: Durchsatz, IOPS, Latenz und Speicherbelegung interpretieren; Passende Messpunkte wählen | 1 |
| 5.7 | Analysewerkzeuge: vmstat, free, iostat, perfmon oder Ressourcenmonitor einsetzen; Messwerte fachlich auswerten | 1 |
| 5.8 | Troubleshooting: Memory Leaks, OOM-Situationen und I/O-Wartezeiten erkennen; Sofortmaßnahmen und nachhaltige Korrekturen ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Virtueller Speicher und Swap (Einheiten 5.1 und 5.2):** Führe `bash speicher.sh` aus. Lies Schritt 1 (gleiche virtuelle Adresse, verschiedene physische Seitennummern) und Schritt 3 und 4 (Swap, OOM-Kill) und erkläre, warum der Prozess mit Swap endet und ohne Swap mit Status 137 beendet wird.
2. **Zuteilung und Cache (Einheiten 5.3 und 5.4):** Lies in Schritt 5 die Adressbereiche (Code, Heap, mmap, Stack, gemeinsamer Speicher) und die Fragmentierungsrechnung. Lies in Schritt 6 den kalten und warmen Lauf des Seitencaches und den Unterschied zwischen gepuffertem Schreiben und `fsync`.
3. **I/O-Pfade und Metriken (Einheiten 5.5 und 5.6):** Lies in Schritt 7 die Werte für sequenziell und zufällig (MiB/s, IOPS, Latenz) und leite aus Latenz und Blockgröße den Durchsatz ab. Nenne die Messpunkte Datei, Blockgerät, Netzwerk und Interrupts und was jeder zeigt.
4. **Werkzeuge und Fehlersuche (Einheiten 5.7 und 5.8):** Lies in Schritt 8 `vmstat`, `iostat` und `free` und ordne Spalten wie `wa`, `si/so`, `r_await` zu. Erkläre am Wachstum von VmRSS in Schritt 8, woran man ein Speicherleck von Cache unterscheidet. Nenne perfmon-Zähler als Windows-Gegenstück (nicht ausgeführt).

#### Kontrollfragen

1. Warum können zwei Prozesse dieselbe virtuelle Adresse mit verschiedenem Inhalt haben?
2. Was zeigt die Belady-Anomalie?
3. Was geschieht bei 150 MiB Bedarf und 80 MiB Grenze mit und ohne Swap?
4. Wie hängen IOPS, Latenz und Durchsatz zusammen?
5. Woran erkennt man ein Speicherleck?

### Modul 6: Benutzer, Gruppen und Zugriffskontrolle

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Konten, Gruppen und Dienstkonten in einer Sandbox anlegen und ihren Lebenszyklus beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Rechtebits, setgid, Sticky-Bit, umask und ACLs mit Maske und Vererbung anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende sudo, setuid und `no_new_privs` erklären und sudoers-Dateien prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Rechte prüfen (Audit) und typische Fehlkonfigurationen korrigieren.
* **Voraussetzungen:** Modul 1.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 6.1 | Konten und Identitäten: Lokale Benutzer, Systemkonten und Dienstkonten unterscheiden; Lebenszyklus von Konten planen | 1 |
| 6.2 | Gruppen und Rollen: Gruppenzugehörigkeit als Berechtigungsmechanismus verstehen; Rollenorientierte Vergabe strukturieren | 1 |
| 6.3 | Datei- und Verzeichnisrechte: Linux-Rechtebits und Windows ACLs vergleichen; Vererbung und effektive Rechte einordnen | 1 |
| 6.4 | Privilegieneskalation kontrollieren: sudo, runas und UAC fachlich einsetzen; Administrative Aufgaben sicher separieren | 1 |
| 6.5 | Authentisierung lokal und zentral: Passwort, Schlüssel, Smartcard und Verzeichnisdienste einordnen; Offline- und Online-Anmeldepfade verstehen | 1 |
| 6.6 | Passwort- und Kontorichtlinien: Komplexität, Sperrung und Rotation kritisch bewerten; Praxisnähe und Sicherheit ausbalancieren | 1 |
| 6.7 | Auditing von Zugriffsrechten: Berechtigungsprüfung und Rezertifizierung vorbereiten; Änderungen nachvollziehbar dokumentieren | 1 |
| 6.8 | Fehlerbilder und Missbrauch: Zu breite Rechte, verwaiste Konten und falsch geerbte ACLs erkennen; Korrekturmaßnahmen ableiten | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Konten und Gruppen (Einheiten 6.1 und 6.2):** Führe `bash zugriff.sh` aus. Lies Schritt 1 (Konten mit UID, Dienstkonto mit `nologin`, sperren, Ablaufdatum) und Schritt 2 (setgid-Ordner, Gruppe wird vererbt, Fremder bekommt `Permission denied`). Erkläre, warum ein Dienstkonto keine Anmeldeshell hat.
2. **Rechte und Privilegien (Einheiten 6.3 und 6.4):** Lies in Schritt 3 Sticky-Bit, umask und die ACL mit Maske (`#effective`) und beschreibe, was `chmod g-w` mit der Maske macht. Lies in Schritt 4 setuid gegen `no_new_privs` und die beiden sudoers-Dateien. Vergleiche mit `icacls` und UAC (Text, nicht ausgeführt).
3. **Anmeldung und Kontorichtlinien (Einheiten 6.5 und 6.6):** Lies in Schritt 5 die Passwort-Hashes mit verschiedenen Salts, die Dateirechte des Schlüssels und die TOTP-Testvektoren. Lies in Schritt 6 die Bewertung der drei Passwörter und die Alterungseinstellungen (`chage`). Bewerte die Wechselpflicht alle 90 Tage kritisch (Fachwissen, Quelle vor Veröffentlichung prüfen).
4. **Audit und Fehlerbilder (Einheiten 6.7 und 6.8):** Lies in Schritt 7 die Funde (weltbeschreibbar, setuid, Waisen) und den Basislinien-Vergleich der Gruppen. Lies in Schritt 8 die Korrektur zu breiter Rechte, die Waise und die falsch geerbte ACL und formuliere für jeden Fund eine Maßnahme.

#### Kontrollfragen

1. Was bewirkt das setgid-Bit auf einem Ordner?
2. Was bedeutet `#effective:r--` bei einem ACL-Eintrag?
3. Warum bleibt die effektive UID bei `no_new_privs` die des Aufrufers?
4. Warum liefern gleiche Passwörter verschiedene Hashes?
5. Was ist eine Waise in einer Rechteprüfung?

### Modul 7: Dienste, Pakete und Software-Lifecycle

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Paketabfragen mit dpkg und apt lesen und ein eigenes signiertes Archiv aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende Abhängigkeitskonflikte erkennen und die Vertrauenskette (Signatur, Hash) bei Manipulation beobachten.
  * Nach Abschluss dieses Moduls kann der Lernende Unit-Dateien prüfen und Signale an einen Daemon deuten.
  * Nach Abschluss dieses Moduls kann der Lernende Konfigurationsvorrang und Bibliotheksversionen (soname) erklären.
* **Voraussetzungen:** Modul 1 und 6.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 7.1 | Paketmanagement Linux: apt, dnf oder zypper als Grundmuster verstehen; Repository-Quellen und Signaturen absichern | 1 |
| 7.2 | Softwareverteilung Windows: MSI, Winget, WSUS und zentrale Verteilung einordnen; Installationsparameter und Silent-Setups anwenden | 1 |
| 7.3 | Dienste und Daemons: Service-Lebenszyklus, Abhängigkeiten und Starttypen verwalten; Hintergrundprozesse sicher betreiben | 1 |
| 7.4 | Konfigurationsdateien: Standorte, Syntax und Änderungsmanagement von Service-Konfigurationen verstehen; Defaults und Overrides vergleichen | 1 |
| 7.5 | Updates und Patching: Sicherheitsupdates gegen Funktionsupdates abgrenzen; Patchfenster, Tests und Rollback planen | 1 |
| 7.6 | Paketquellen und Vertrauenskette: Signaturen und Hashes zur Integritätsprüfung anwenden; Ungeprüfte Quellen vermeiden | 1 |
| 7.7 | Versions- und Abhängigkeitskonflikte: Dependency Hell, DLL-Konflikte und Seiteneffekte erkennen; Stabilisierungsstrategien ableiten | 1 |
| 7.8 | Softwareinventar und Compliance: Installierte Pakete erfassen und baseline-fähig dokumentieren; Lizenz- und Freigabeaspekte berücksichtigen | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Paketsysteme und Verteilung (Einheiten 7.1 und 7.2):** Führe `bash pakete.sh` aus. Lies Schritt 1 (dpkg-Abfragen, `apt-cache policy`) und Schritt 2 (eigenes Archiv mit zwei Bibliotheksversionen). Nenne die Entsprechungen `apt`, `dnf`, `zypper` und für Windows MSI, winget und WSUS (Text, nicht ausgeführt).
2. **Dienste und Konfiguration (Einheiten 7.3 und 7.4):** Lies Schritt 5 (`systemd-analyze verify`, Startreihenfolge, SIGHUP und SIGTERM) und Schritt 6 (`sshd -T`: erster gesetzter Wert gewinnt). Erkläre, warum `Include` vor den Standardzeilen stehen muss, und was `Restart=on-failure` bewirkt.
3. **Updates und Vertrauenskette (Einheiten 7.5 und 7.6):** Lies Schritt 4 (Installation, Update und Rollback mit `dpkg --root`) und Schritt 3 (BADSIG, Hash Sum mismatch, nicht signiert). Beschreibe in drei Sätzen, welche Prüfung welche Manipulation findet, und nenne die Fingerabdrücke der Ubuntu-Archivschlüssel als Vergleichswert.
4. **Konflikte und Inventar (Einheiten 7.7 und 7.8):** Lies Schritt 2 (Auflösungskonflikt `lab-altapp`) und Schritt 7 (soname `libver.so.1` fehlt, zwei Versionen nebeneinander). Lies Schritt 8 (Inventar, Lizenzzeilen) und erkläre, warum die Lizenzzeile nur ein Hinweis ist.

#### Kontrollfragen

1. Wie erkennt apt ein manipuliertes Paketverzeichnis?
2. Warum scheitert die Installation von `lab-altapp` neben `lab-app`?
3. Was bewirkt SIGHUP an einem Daemon?
4. Warum können zwei Bibliotheksversionen nebeneinander liegen?

### Modul 8: Netzwerkgrundlagen im Betriebssystem

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende den Weg von der Anwendung über Socket, TCP/IP und Treiber nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende IP-Konfiguration (DHCP, statisch), Routen, DNS-Reihenfolge und Host-Firewall in Namensräumen anwenden.
  * Nach Abschluss dieses Moduls kann der Lernende Verbindungen mit ping, traceroute, ss, nc, tshark und curl diagnostizieren.
  * Nach Abschluss dieses Moduls kann der Lernende Störungsbilder (DNS, MTU, TLS-Zertifikat, Paketverlust) unterscheiden und eingrenzen.
* **Voraussetzungen:** Modul 1 und 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 8.1 | Netzwerkstack im OS: Bezug zwischen TCP/IP-Schichten und OS-Komponenten herstellen; Socket-Prinzip und Netzwerkpfad verstehen | 1 |
| 8.2 | IP-Konfiguration: IPv4, IPv6, DHCP und statische Adressen einrichten; Mehrere Interfaces und Profile sauber verwalten | 1 |
| 8.3 | Routing und Gateways: Default Route, Host Route und Metriken erklären; Erreichbarkeitsprobleme analysieren | 1 |
| 8.4 | DNS und Namensauflösung: Resolver, Hosts-Datei und Caching einordnen; Split-DNS- und Suchsuffix-Probleme erkennen | 1 |
| 8.5 | Host-Firewall: Eingehende und ausgehende Regeln technisch verstehen; Ports, Protokolle und Profile korrekt zuordnen | 1 |
| 8.6 | Netzwerkdienste: SSH, RDP, SMB, HTTP/S und NTP als typische Systemdienste benennen; Sicherheitsrelevanz offener Ports bewerten | 1 |
| 8.7 | Diagnosewerkzeuge: ping, traceroute, ipconfig/ifconfig, ss/netstat, nslookup und tcpdump/Wireshark einordnen; Messwerte richtig interpretieren | 1 |
| 8.8 | Störungsbilder: DNS-Fehler, MTU-Probleme, TLS-/Zertifikatsfehler und Paketverlust differenzieren; Schrittweise Eingrenzung anwenden | 1 |

#### Praxisaufgaben (Hands-on Lab)

1. **Netzwerkstack und IP-Konfiguration (Einheiten 8.1 und 8.2):** Führe `bash netzwerk.sh` aus. Lies Schritt 1 (die Systemaufrufe `socket`, `bind`, `listen`, `accept`) und Schritt 2 (DHCP-Lease von dnsmasq: DISCOVER, OFFER, REQUEST, ACK). Nenne aus `lease.txt` Adresse, Maske, Router, DNS und Leasezeit und erkläre die zweite Adresse auf derselben Schnittstelle.
2. **Routing und Namensauflösung (Einheiten 8.3 und 8.4):** Lies in Schritt 3 die Routen und `ip route get` und erkläre, warum die Host-Route (`/32`) vor der Standardroute gewinnt. Lies Schritt 4: Warum liefern `getent` und `dig` nach dem Eintrag in der hosts-Datei verschiedene Antworten? Nenne die Reihenfolge aus `nsswitch.conf` und das Verhalten bei REFUSED und bei Zeitüberschreitung.
3. **Firewall, Dienste, Diagnose (Einheiten 8.5 und 8.6):** Lies in Schritt 5 `reject` gegen `drop` (Verbindung abgelehnt gegen Zeitüberschreitung) und die offenen Ports. Lies Schritt 6 (ping, Mitschnitt von DNS, SYN und HTTP) und beschreibe, welcher Port zu SSH, RDP, SMB, HTTPS und NTP gehört (Text für Windows nicht ausgeführt).
4. **Störungsbilder (Einheiten 8.7 und 8.8):** Lies Schritt 7 (MTU-Blackhole: ohne ICMP „Fragmentation needed“ kommt nichts, mit ICMP die ganze Datei) und Schritt 8 (Zertifikat selbstsigniert, Name passt nicht, abgelaufen, Paketverlust in beide Richtungen). Schreibe die Eingrenzungsreihenfolge Verbindung, Namensauflösung, Port, Anwendung auf.

#### Kontrollfragen

1. Welche Systemaufrufe bilden die Serverseite eines TCP-Dienstes?
2. Warum gewinnt bei einer Route die Host-Route vor der Standardroute?
3. Wie unterscheidet sich das Verhalten von REJECT und DROP für den Client?
4. Warum bricht eine große Datei bei gefiltertem ICMP „Fragmentation needed“ ab?
5. Welche zwei Zertifikatsfehler zeigt Schritt 8 zuerst?

### Modul 9: Monitoring, Logging und Troubleshooting

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Logs mit Facility, Severity, Filter und Zieldatei konfigurieren und rotieren.
  * Nach Abschluss dieses Moduls kann der Lernende Messwerte aus `/proc` erheben, eine Basislinie bilden und Schwellwerte mit Dauerbedingung formulieren.
  * Nach Abschluss dieses Moduls kann der Lernende Logdateien auswerten (Häufigkeiten, Verdachtsmuster, Zeitachse).
  * Nach Abschluss dieses Moduls kann der Lernende nach einer festen Methode einen Fehler eingrenzen und dokumentieren.
* **Voraussetzungen:** Modul 1, 4 und 5.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 9.1 | Logquellen: Syslog, journald, Windows Event Log und Anwendungslogs unterscheiden; Wichtige Logpfade und Ereigniskanäle benennen | 1,25 |
| 9.2 | Metriken und Baselines: CPU, RAM, Disk, Netzwerk und Prozessmetriken als Basis definieren; Normalverhalten von Ausnahmesituationen abgrenzen | 1,25 |
| 9.3 | Alerting-Grundlagen: Schwellwerte, Ausreißer und Korrelationen praktisch einordnen; Alarmmüdigkeit vermeiden | 1,25 |
| 9.4 | Werkzeuge lokal: journalctl, Event Viewer, perfmon und top/htop gezielt nutzen; Zeitfilter und Ereignis-IDs anwenden | 1,25 |
| 9.5 | Werkzeuge zentral: SIEM, Log-Aggregation und zentrale Monitoring-Systeme fachlich einordnen; Mehrwert für Audit und Betrieb erklären | 1,25 |
| 9.6 | Troubleshooting-Methodik: Hypothese, Reproduktion, Eingrenzung und Verifikation als Standardprozess anwenden; Änderungsbezug prüfen | 1,25 |
| 9.7 | Dokumentation von Incidents: Zeitleisten, Symptome, Ursache und Maßnahmen nachvollziehbar festhalten; Wissensbasis für Wiederholungsfälle aufbauen | 1,25 |
| 9.8 | Problem- und Fehlerbilder: Leistungsabfall, Instabilität, Startfehler und Intermittenz sauber unterscheiden; Passende Erstmaßnahmen definieren | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Logquellen und Metriken (Einheiten 9.1 und 9.2):** Führe `bash monitoring.sh` aus. Lies Schritt 1 (rsyslog: alle Meldungen, nur Fehler, nur `webapp`) und berechne die Priorität `auth.warning` selbst. Lies Schritt 3 die Basislinie aus fünf Messungen für CPU, RAM und Platte.
2. **Alarme, Werkzeuge, Rotation (Einheiten 9.3 und 9.4):** Lies in Schritt 3 den Alarm unter Last (CPU 100 %) und formuliere eine Regel mit Dauerbedingung gegen Alarmmüdigkeit. Lies Schritt 2 (logrotate nach 100 kB, komprimierte Kopie) und nenne die Folgen eines Logs ohne Rotation. Ordne `journalctl`, Ereignisanzeige und perfmon zu (Windows nicht ausgeführt).
3. **Zentrale Auswertung und Methode (Einheiten 9.5 und 9.6):** Lies Schritt 4 (Statuscodes, Verdacht auf wiederholte Anmeldefehler von 203.0.113.9, Fehler je Minute). Erkläre, wie ein zentrales System (SIEM, Log-Aggregation) diese Auswertung ersetzen oder ergänzen würde. Lies Schritt 5 und ordne die sieben Schritte der Methode den drei Fehlern zu.
4. **Incident-Dokumentation und Fehlerbilder (Einheiten 9.7 und 9.8):** Schreibe zum Dienstfehler aus Schritt 5 eine Zeitleiste mit Symptom, Ursache, Maßnahme und Prüfung (fünf Zeilen). Ordne Leistungsabfall, Instabilität, Startfehler und Intermittenz je einer Erstmaßnahme zu.

#### Kontrollfragen

1. Wie berechnet sich die syslog-Priorität?
2. Warum Schwellwert mit Dauerbedingung?
3. Wie erkennt man in der Auswertung einen Anmeldeangriff?
4. Was grenzt der Exit-Code im Beispiel-Dienst ein?

### Modul 10: Security, Hardening und Compliance

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende eine Konfiguration gegen Soll-Werte prüfen (PASS/FAIL) und Abweichungen dokumentieren.
  * Nach Abschluss dieses Moduls kann der Lernende SUID-Dateien und Dateiintegrität mit Basislinie und AIDE überwachen.
  * Nach Abschluss dieses Moduls kann der Lernende LUKS-Header, Schlüsselplätze und Header-Sicherung beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende Allowlist nach Prüfsumme, Regelwerksprüfung und Beweissicherung mit Prüfsummen anwenden.
* **Voraussetzungen:** Modul 6 und 7.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 10.1 | Hardening-Prinzipien: Angriffsoberfläche reduzieren und Default-Einstellungen kritisch prüfen; Least functionality und least privilege anwenden | 1,25 |
| 10.2 | Patch- und Vulnerability-Management: Sicherheitsupdates priorisieren und Schwachstellen bewerten; Exponierte Systeme bevorzugt behandeln | 1,25 |
| 10.3 | Host-Firewall und Schutzagenten: Firewall, Antivirus, EDR und Tamper-Schutz technisch einordnen; Zusammenspiel mit Richtlinien verstehen | 1,25 |
| 10.4 | Datenträgerverschlüsselung: BitLocker, LUKS und Schlüsselmanagement grundlegend einordnen; Recovery-Schlüssel sicher verwalten | 1,25 |
| 10.5 | Sicherheitsrichtlinien: Lokale Policies, Gruppenrichtlinien und Security-Baselines umsetzen; Passwort-, Audit- und Lockdown-Einstellungen anwenden | 1,25 |
| 10.6 | Application Control: Whitelisting, Signaturprüfung und Skriptkontrolle einordnen; Missbrauch von Admin-Tools begrenzen | 1,25 |
| 10.7 | Compliance und Nachweis: Policy-Mapping, Abweichungen und Ausnahmeregeln dokumentieren; Auditfähige Evidenzen erzeugen | 1,25 |
| 10.8 | Incident-Vorbereitung: Artefakte sichern, Erstreaktion koordinieren und Eskalationspfade festlegen; Grundlagen der forensischen Schonung kennen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Prinzipien und Patching (Einheiten 10.1 und 10.2):** Führe `bash haertung.sh` aus. Lies Schritt 1 (sshd: schwache gegen gehärtete Konfiguration, 4 gegen 0 Abweichungen) und Schritt 2 (sysctl-Soll-Ist). Erkläre, warum die wirksame Konfiguration (`sshd -T`) geprüft wird und nicht der Dateitext, und wie du Patches nach Exposition priorisierst (Fachwissen).
2. **Schutzagenten und Verschlüsselung (Einheiten 10.3 und 10.4):** Lies Schritt 7 (nft-Regelwerk vor dem Einspielen prüfen) und Schritt 5 (LUKS: Header, zwei Schlüsselplätze, Header-Sicherung und -Wiederherstellung). Beschreibe, warum die Header-Sicherung getrennt aufbewahrt wird, und nenne BitLocker als Gegenstück (nicht ausgeführt).
3. **Richtlinien und Anwendungssteuerung (Einheiten 10.5 und 10.6):** Lies Schritt 3 (SUID-Inventar und Abweichung) und Schritt 6 (Allowlist: erlaubt, fremd, ein Byte angehängt). Beschreibe, was AppLocker oder WDAC zusätzlich zur Prüfsumme leisten (Fachwissen).
4. **Nachweis und Vorbereitung (Einheiten 10.7 und 10.8):** Lies Schritt 4 (AIDE: Datenbank, neue und geänderte Datei) und Schritt 8 (Prüfsummenliste, manipulierte Kopie). Ordne die Reihenfolge der Flüchtigkeit (Fachwissen) den Befehlen aus `beweis/fluechtig.txt` zu und schreibe eine Abweichungsliste mit Entscheidung für Schritt 2.

#### Kontrollfragen

1. Warum wird `sshd -T` statt der Konfigurationsdatei geprüft?
2. Was findet AIDE im Beispiel?
3. Was passiert mit LUKS-Daten ohne Header?
4. Warum reicht eine Prüfsummen-Allowlist nicht für alles?
5. Warum werden flüchtige Daten zuerst gesichert?

### Modul 11: Automation, Scripting und Konfigurationsmanagement

* **Priorität:** 2 (Vertiefung)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende robuste Bash-Skripte mit `set -euo pipefail` und `trap` schreiben und mit shellcheck prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende Idempotenz an einem Skript und an einem Ansible-Playbook (Check-Modus, Diff, Drift) zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende Zeitpläne (cron, systemd-Kalender) und Sperren gegen Parallelläufe einsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende Änderungen mit Git nachvollziehbar machen und Geheimnisse in Skripten finden.
* **Voraussetzungen:** Modul 6, 7 und 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 11.1 | Shell-Grundlagen: Bash und PowerShell als Automationswerkzeuge einordnen; Einfache Pipelines und Variablen nutzen | 1,25 |
| 11.2 | Datei- und Prozessautomation: Dateien, Dienste und Prozesse per Skript verwalten; Exit Codes und Fehlerbehandlung auswerten | 1,25 |
| 11.3 | Konfigurationsparameter erfassen: Systeminformationen strukturiert auslesen; Inventarisierung automatisieren | 1,25 |
| 11.4 | Geplante Aufgaben: Cron, systemd Timer und Aufgabenplanung unter Windows vergleichen; Wartungsjobs kontrolliert ausführen | 1,25 |
| 11.5 | Idempotenz und deklarative Modelle: Wiederholbare Zielzustände von imperativen Schritten unterscheiden; Nebeneffekte vermeiden | 1,25 |
| 11.6 | Konfigurationsmanagement: Grundlagen zu Ansible, DSC oder ähnlichen Werkzeugen in Bezug auf OS-Betrieb verstehen; Playbooks bzw. Konfigurationen logisch strukturieren | 1,25 |
| 11.7 | Versionierung und Freigabe: Skripte in Versionskontrolle ablegen und prüfen; Änderungen review- und rollback-fähig gestalten | 1,25 |
| 11.8 | Sicherheit in der Automation: Geheimnisse, privilegierte Konten und Signaturen absichern; Unsichere Skriptmuster vermeiden | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Shell und Fehlerbehandlung (Einheiten 11.1 und 11.2):** Führe `bash automation.sh` aus. Lies Schritt 1 (fragiles gegen robustes Skript, `pipefail`, `set -u`, shellcheck SC2164) und erkläre, was jeder Schalter verhindert. Nenne PowerShell-Entsprechungen (`$ErrorActionPreference`, `try/catch`; Text, nicht ausgeführt).
2. **Inventar und Zeitplan (Einheiten 11.3 und 11.4):** Lies Schritt 3 (`systemd-analyze calendar` und cron-Zeile) und schreibe den Ausdruck „werktags 02:30“ in beiden Formen. Lies den `flock`-Teil und erkläre, was bei zwei gleichzeitigen Läufen passiert. Nenne Fallen von cron (Umgebung, Fehlermeldungen).
3. **Idempotenz und Ansible (Einheiten 11.5 und 11.6):** Lies Schritt 2 (Zeile genau einmal) und Schritt 4 (Check-Modus mit Diff, erster Lauf `changed=2`, zweiter Lauf `changed=0`, Drift wird erkannt und korrigiert). Erkläre den Unterschied zwischen imperativ und deklarativ.
4. **Versionierung und Geheimnisse (Einheiten 11.7 und 11.8):** Lies Schritt 5 (Git: Verlauf, Revert) und Schritt 6 (Suche nach Geheimnissen mit maskierter Ausgabe). Beschreibe, warum ein bereits eingechecktes Geheimnis rotiert werden muss, und nenne zwei bessere Ablageorte.

#### Kontrollfragen

1. Was verhindert `set -o pipefail`?
2. Was bedeutet `changed=0` im zweiten Ansible-Lauf?
3. Wie verhindert man zwei gleichzeitige Läufe desselben Jobs?
4. Warum `git revert` statt den Verlauf umzuschreiben?

### Modul 12: Backup, Migration, Recovery und Lifecycle

* **Priorität:** 1 (Pflicht)
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende Voll- und inkrementelle Sicherungen erstellen, wiederherstellen und mit Prüfsummen verifizieren.
  * Nach Abschluss dieses Moduls kann der Lernende rsync-Schnappschüsse mit Hardlinks und konsistente Datenbanksicherungen von Dateikopien unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende RPO und RTO anwenden und eine Wiederherstellungszeit messen und hochrechnen.
  * Nach Abschluss dieses Moduls kann der Lernende eine Migration mit Rechten, ACLs und Hardlinks abgleichen und Lifecycle-Entscheidungen methodisch vorbereiten.
* **Voraussetzungen:** Modul 3, 6 und 9.

#### Tabelle „Lerneinheiten laut Lehrplan“

| Einheit | Inhalt | Stunden |
|---|---|---|
| 12.1 | Backup-Arten: Voll-, inkrementelle und differenzielle Sicherungen unterscheiden; System State und Bare-Metal-Ansatz einordnen | 1,25 |
| 12.2 | Restore und Recovery: Wiederherstellung einzelner Dateien, ganzer Volumes und kompletter Systeme planen; RTO und RPO fachlich anwenden | 1,25 |
| 12.3 | Snapshots und Images: Storage-Snapshots, VM-Checkpoints und System-Images abgrenzen; Konsistenzanforderungen verstehen | 1,25 |
| 12.4 | Upgrade-Strategien: In-Place-Upgrade und Neuinstallation vergleichen; Kompatibilitätsprüfungen vorbereiten | 1,25 |
| 12.5 | Migration von Daten und Konfigurationen: Profile, Einstellungen, Dienste und Anwendungen geordnet überführen; Abhängigkeiten dokumentieren | 1,25 |
| 12.6 | Business Continuity und Disaster Recovery: Ausfalltypen, Ersatzverfahren und Wiederanlaufpläne definieren; Regelmäßige Tests einplanen | 1,25 |
| 12.7 | Lifecycle und Support: Release-Kanäle, Support-Enden und technische Schulden bewerten; Standardisierung als Kostenfaktor verstehen | 1,25 |
| 12.8 | Abschluss-Troubleshooting: Fehler nach Migration oder Restore systematisch validieren; Funktionsprüfung mit Checklisten durchführen | 1,25 |

#### Praxisaufgaben (Hands-on Lab)

1. **Sicherungsarten und Restore (Einheiten 12.1 und 12.2):** Führe `bash sicherung.sh` aus. Lies Schritt 1 (Vollsicherung mit 21 Dateien, inkrementell nur d3 und d21, Löschung von d5 beim Restore) und Schritt 4 (Manifest, Restore-Test, defektes Archiv). Erkläre, warum ein Restore-Test zur Sicherung gehört, und nenne System State und Bare-Metal als Windows-Begriffe (Text).
2. **Snapshots, Images, Upgrade (Einheiten 12.3 und 12.4):** Lies Schritt 2 (Hardlinks: gleiche Inode, Linkzähler 2) und Schritt 3 (Dateikopie gegen Online-Backup unter Last). Ordne Storage-Snapshot, VM-Checkpoint und System-Image ein und nenne ihre Konsistenzanforderungen. Vergleiche In-Place-Upgrade und Neuinstallation (Fachwissen).
3. **Migration und Wiederanlauf (Einheiten 12.5 und 12.6):** Lies Schritt 6 (`rsync -aHAX`, ACLs und Hardlinks bleiben, ohne `-A` gehen ACLs verloren) und Schritt 5 (gemessene Rate, Rechenmodell 500 GB). Berechne RPO und RTO für „täglich um 02:30 sichern, Wiederherstellung über 1 Gbit/s“ und nenne einen Test für den Wiederanlaufplan.
4. **Lifecycle und Abnahme (Einheiten 12.7 und 12.8):** Lies Schritt 7 (Version, Paketzahl, ausstehende Updates) und die Lifecycle-Methode. Erstelle eine Tabelle mit Spalten System, Version, Rolle, Support-Ende laut Herstellerseite (mit Abrufdatum), Maßnahme; die Daten trägst du selbst ein. Schreibe die Abnahmeliste nach einer Migration (fünf Punkte).

#### Kontrollfragen

1. Was enthält die inkrementelle Sicherung im Beispiel?
2. Warum belegen mehrere rsync-Schnappschüsse wenig Platz?
3. Warum reicht die Dateikopie einer laufenden Datenbank nicht?
4. Was bedeutet RPO, was RTO?
5. Welche rsync-Schalter bewahren ACLs, erweiterte Attribute und Hardlinks?
