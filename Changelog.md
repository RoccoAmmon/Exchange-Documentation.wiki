# 📋 Changelog / Versionshistorie

**DE:** Versionshistorie und Update-Informationen.
**EN:** Version history and update information.

---

## 📌 Version 2.2 (Release) – 2026-11-09

**DE:** 📄 PDF-Export im A4-Querformat & saubere Tabellenumbrüche
**EN:** 📄 A4 landscape PDF export & clean table page breaks

### ✨ Änderungen / Changes
**DE**
- **A4-Querformat als Standard** – `-PdfOrientation Landscape|Portrait` und GUI-Umschalter
- **Lange Tabellen** – brechen sauber über Seiten um, der Tabellenkopf wird wiederholt
- **Breite Spalten/URLs** – werden umbrochen statt abgeschnitten
- **Word-COM-Export** – Papierformat, Ausrichtung und Ränder explizit; Tabellen werden auf Seitenbreite eingepasst

**EN**
- **A4 landscape by default** – `-PdfOrientation Landscape|Portrait` and GUI toggle
- **Long tables** – break across pages cleanly, the header row repeats
- **Wide columns/URLs** – wrap instead of being cut off
- **Word COM export** – explicit paper size, orientation and margins; tables fitted to page width

### 📚 Technisch / Technical
- Version updated to 2.2 (Synopsis, GUI, Console, Report-Meta)
- CHANGELOG.md, Readme.md and Wiki updated
- GitLab and GitHub Release v2.2 created

---

## 📌 Version 2.1 (Release) – 2026-11-01

**DE:** 🔄 Self-Update, paralleler Erreichbarkeits-Check & Vollständige DE/EN-Lokalisierung
**EN:** 🔄 Self-Update, parallel reachability check & complete DE/EN localization

### ✨ Änderungen / Changes
**DE**
- **Automatisches Self-Update** – Versionsprüfung gegen GitLab Releases (asynchron, blockiert den Start nicht)
- **Update-Badge in der GUI** – Klick = Update installieren, Rechtsklick = Release-Seite
- **Konsolen-Update** – `j`-Bestätigung vor dem Datenabgleich
- **Sicherheitsverifikation** – SHA256, Dateigröße, PowerShell-Syntax, Versionsnummer
- **Backup & Rollback** – Automatische Sicherung + Rollback-Hilfsprozess bei Fehlern
- **Neue Parameter** – `-NoUpdateCheck` und `-NoSelfUpdate`
- **Erreichbarkeits-Check** – Parallel (Jobs) mit TCP-Fallback (135/443) und 15s-Timeout
- **DE/EN vollständig** – 957 Übersetzungspaare, 0 Rest-Lücken (356 Log + 314 DOC)
- **Build-Katalog** – SE/2019/2016 bis Oct26SU, korrekte KB-Download-Links (114 Einträge)
- **MS-Learn-Parser** – Neu: abschnittsweise über h2-IDs, sprachunabhängig, mit Regressionsschutz

**EN**
- **Automatic Self-Update** – Version check against GitLab Releases (async, non-blocking)
- **GUI Update Badge** – Click = install update, right-click = release page
- **Console Update** – `j` confirmation before data collection
- **Package Verification** – SHA256, file size, PowerShell syntax, version number
- **Backup & Rollback** – Automatic backup + rollback helper process on failure
- **New Parameters** – `-NoUpdateCheck` and `-NoSelfUpdate`
- **Reachability Check** – Parallel (jobs) with TCP fallback (135/443) and 15s timeout
- **DE/EN complete** – 957 translation pairs, zero gaps (356 log + 314 doc)
- **Build Catalog** – SE/2019/2016 up to Oct26SU, correct KB download links (114 entries)
- **MS Learn Parser** – New: section-based via h2 IDs, language independent, regression guard

### 🐛 Fixes
- `PSRemotingJob.Remove()`-Fehler beim Erreichbarkeits-Check / during reachability check
- ADSI-Admin-Gruppen-Lookup über SID mit Fallbacks / admin group lookup via SID with fallbacks
- PDF-Export mit Edge/Chrome-Headless-Fallback / PDF export with Edge/Chrome headless fallback

### 📚 Technisch / Technical
- Version updated to 2.1 (Synopsis, GUI, Console, Report-Meta)
- CHANGELOG.md, Readme.md and Wiki updated
- GitLab Release v2.1 created

---

## 📌 Version 2.0 (Release) – 2026-07-16

**DE:** 🌐 Sprachumschaltung Deutsch/Englisch (DE/EN)
**EN:** 🌐 German/English language switch (DE/EN)

### ✨ Änderungen / Changes
**DE**
- **`-Language` Parameter** – `[ValidateSet("DE","EN")]`, Standard DE
- **Lokalisierungs-Engine** – `$script:LocUI`, `$script:LocContentPairs` (685 Paare), `Get-LocText`, `ConvertTo-LocalizedText`, `ConvertTo-LocalizedHtml`
- **GUI-Sprachumschalter** – Deutsch/Englisch-Toggle im Startdialog
- **Lokalisierte Reports** – HTML, PDF und Markdown in Deutsch oder Englisch
- **Lokalisierte Dateinamen** – `Exchange_Dokumentation`/`Exchange_Documentation` je nach Sprache

**EN**
- **`-Language` parameter** – `[ValidateSet("DE","EN")]`, default DE
- **Localization engine** – `$script:LocUI`, `$script:LocContentPairs` (685 pairs), `Get-LocText`, `ConvertTo-LocalizedText`, `ConvertTo-LocalizedHtml`
- **GUI language toggle** – German/English toggle in the start dialog
- **Localized reports** – HTML, PDF and Markdown in German or English
- **Localized filenames** – `Exchange_Dokumentation`/`Exchange_Documentation` depending on language

### 📚 Technisch / Technical
- Version updated to 2.0 (Synopsis, GUI, Console)
- CHANGELOG.md, Readme.md and Wiki updated

---

## 📌 Version 1.9 (Release) – 2026-07-15

**DE:** ✨ Exchange Build-Versionskatalog & Online-Abgleich
**EN:** ✨ Exchange Build Version Catalog & Online Sync

### ✨ Änderungen / Changes
**DE**
- **Exchange Build-Versionskatalog** – Umfassende Lookup-Tabelle mit allen Builds
- **Online-Versionsprüfung** – Automatischer Abgleich mit Microsoft Learn
- **Produktname-Anzeige** – Freundlicher Name (z.B. "Exchange Server SE RTM Jul26SU")
- **Update-Warnung** – ⚠️ bei veralteter Version + Link zum aktuellsten Build
- **Support-End-Erkennung** – 🔴 Kritisch bei beendetem Support (2013/2016/2019)
- **Neue Spalten** in Server-Übersicht und Build-Informationen

**EN**
- **Exchange Build Version Catalog** – Comprehensive lookup table with all builds
- **Online Version Check** – Automatic sync with Microsoft Learn build table
- **Product Name Display** – Friendly name (e.g. "Exchange Server SE RTM Jul26SU")
- **Update Warning** – ⚠️ for outdated versions + link to latest build
- **Support End Detection** – 🔴 Critical marking for ended support (2013/2016/2019)
- **New columns** in server overview and build information

### 📚 Technisch / Technical
- Version updated to 1.9 (Synopsis, GUI, Console)
- CHANGELOG.md, Readme.md and Wiki updated

## 📌 Version 1.8 (Release) – 2026-07-10

**DE:** ✨ AutoReseed, BSI CVE-Bugfixes, FIP-FS Fallback, HTML-Links
**EN:** ✨ AutoReseed, BSI CVE fixes, FIP-FS fallback, HTML links

### ✨ Änderungen / Changes
**DE**
- **AutoReseed-Konfiguration** – AutoDagVolumesRootFolderPath, AutoDagDatabasesRootFolderPath, Spare Volumes
- **Security CVE Prüfung** – Live-BSI RSS-Feed für Exchange & Windows
- **FIP-FS Scan Engine** – 4-stufige Fallback-Suche (rekursiv, .ini-Scan, Breitsuche, Registry)
- **ConvertTo-HTMLTable** – Link-Spalte wird korrekt als HTML gerendert
- **Anti-Malware Status** – Nur noch bei vorhandener FIP-FS Engine als aktiv markiert
- **CVE-Filter erweitert** – Jetzt Microsoft-Produkte (Exchange + Windows Server)
- **BSI RSS-Feed** – Korrektes XML-Parsing via Invoke-WebRequest + [xml]

**EN**
- **AutoReseed Configuration** – AutoDagVolumesRootFolderPath, AutoDagDatabasesRootFolderPath, Spare Volumes
- **Security CVE Check** – Live BSI RSS feed for Exchange & Windows
- **FIP-FS Scan Engine** – 4-stage fallback search (recursive, .ini scan, broad search, registry)
- **ConvertTo-HTMLTable** – Link column now correctly rendered as HTML
- **Anti-Malware Status** – Only marked active when FIP-FS engine is present
- **CVE filter expanded** – Now covers Microsoft products (Exchange + Windows Server)
- **BSI RSS Feed** – Correct XML parsing via Invoke-WebRequest + [xml]

### 📚 Technisch / Technical
- Version updated to 1.8 (Synopsis, GUI, Console)
- CHANGELOG.md, Readme.md and Wiki updated
- GitLab Release v1.8 created

## 📌 Version 1.7 (Release) – 2026-07-10

**DE:** ✨ 15 neue System- & Sicherheitschecks
**EN:** ✨ 15 new system & security checks

### ✨ Änderungen / Changes
**DE**
- **Windows Features & Rollen** – Installierte Server Rollen per CIM/DISM
- **.NET Framework Version & DLLs** – Release-Key, Assembly-Versionen
- **Ausstehende Neustarts** – 6 Prüfmethoden (PendingFileRename, WU, CBS, ServerMgr, CIM, SCCM)
- **CPU Throttling Analyse** – CurrentClockSpeed vs MaxClockSpeed
- **Visual C++ Redistributable** – 32/64-Bit Versionen via Registry
- **Credential Guard Status** – LsaCfgFlags, Virtualization Based Security
- **Lokale Administratoren** – Mitglieder via CIM/ADSI
- **Domain Trusts & Verschlüsselung** – Trust-Typen, SupportedEncryptionTypes
- **FIP-FS Scan Engine Version** – Anti-Malware Engine, Pattern-Update
- **Exchange Setting Overrides** – Alle aktiven Overrides dokumentieren
- **Exchange Server Component State** – Maintenance Mode Erkennung
- **Security CVE Prüfung** – CVE-2021-34470, CVE-2022-21978
- **HTTP Proxy Konfiguration** – WinHTTP, Registry, netsh
- **Installierte Antivirenlösung** – SecurityCenter WMI, Registry, Microsoft Defender Status
- **NIC Receive Buffer Analyse** – 10/25/40 Gbit/s Check, Intel/Microsoft-Empfehlung

**EN**
- **Windows Features & Roles** – Installed server roles via CIM/DISM
- **.NET Framework Version & DLLs** – Release key, assembly versions
- **Pending Reboots** – 6 check methods (PendingFileRename, WU, CBS, ServerMgr, CIM, SCCM)
- **CPU Throttling Analysis** – CurrentClockSpeed vs MaxClockSpeed
- **Visual C++ Redistributable** – 32/64-bit versions via Registry
- **Credential Guard Status** – LsaCfgFlags, Virtualization Based Security
- **Local Administrators** – Members via CIM/ADSI
- **Domain Trusts & Encryption** – Trust types, SupportedEncryptionTypes
- **FIP-FS Scan Engine Version** – Anti-Malware Engine, Pattern-Update
- **Exchange Setting Overrides** – Document all active overrides
- **Exchange Server Component State** – Maintenance Mode detection
- **Security CVE Check** – CVE-2021-34470, CVE-2022-21978
- **HTTP Proxy Configuration** – WinHTTP, Registry, netsh
- **Installed Antivirus** – SecurityCenter WMI, Registry, Microsoft Defender status
- **NIC Receive Buffer Analysis** – 10/25/40 Gbit/s check, Intel/Microsoft recommendation

### 📚 Technisch / Technical
- Version updated to 1.7 (Synopsis, GUI, Console)
- 15 new functions implemented (No. 43–57)
- CHANGELOG.md, Readme.md and Wiki updated

---

## 📌 Version 1.6 (Release) – 2026-07-10

**DE:** ✨ 7 neue Dokumentationsbereiche
**EN:** ✨ 7 new documentation areas

### ✨ Änderungen / Changes
**DE**
- **Message Queue Analyse** – Warteschlangen, Status, Nachrichtenanzahl pro Server
- **Calendar & Resource Mailbox** – Raum-/Ressourcenpostfächer, AutomateProcessing, BookingWindow, AllowConflicts
- **Exchange Archive** – Archivpostfächer, ArchiveQuota, ArchiveWarningQuota, Auto-Expanding Archive
- **Exchange Message Size Limits** – Limits auf Org-, Connector-, Remote-Domain- und Benutzer-Ebene
- **Partner Applications** – OAuth-App-Registrierungen (SharePoint, Skype, CRM)
- **Federated Sharing** – Federation Trust, Organization Relationships, Federated Domains
- **OAuth / Certificate Based Auth** – Auth Server, Auth Config, OAuth-Zertifikate, CBA

**EN**
- **Message Queue Analysis** – Queues, status, message count per server
- **Calendar & Resource Mailbox** – Room/resource mailboxes, AutomateProcessing, BookingWindow, AllowConflicts
- **Exchange Archive** – Archive mailboxes, ArchiveQuota, ArchiveWarningQuota, Auto-Expanding Archive
- **Exchange Message Size Limits** – Limits at Org, Connector, Remote Domain, and user level
- **Partner Applications** – OAuth app registrations (SharePoint, Skype, CRM)
- **Federated Sharing** – Federation Trust, Organization Relationships, Federated Domains
- **OAuth / Certificate Based Auth** – Auth Server, Auth Config, OAuth certificates, CBA

### 📚 Technisch / Technical
- Version updated to 1.6 (Synopsis, GUI, Console)
- CHANGELOG.md and Readme.md updated
- GUI Version-Badge changed to black font

---

## 📌 Version 1.5 (Release) – 2026-06-30

**🎨 Modernes GUI-Redesign & Bugfixes**

### ✨ Änderungen
- **Komplett überarbeitete WPF-Oberfläche** mit modernem Design
- **Farbverlauf-Header** mit Version-Badge
- **Moderne Karten (Cards)** mit Schatteneffekten für alle Bereiche
- **Kategorisierte Server-Auswahl** mit Icons und Farbcodierung
- **Neue Status-Anzeige** mit farbigen Hinweisen (Error/Success/Info)
- **Elegante Toggle-Buttons** für Ausgabeformat-Auswahl
- **Custom ScrollViewer, CheckBox, TextBox und Button-Styles**

### 🐛 Bugfixes
- `[System.Windows.GridLength]::Star` → korrekte `::new(1, Star)` Syntax
- `[System.Windows.Media.Brushes]::FromArgb` → `SolidColorBrush::new(Color::FromArgb)` (8 Stellen)
- Doppelte `Thumb`-Zuweisung im ScrollBar-Template entfernt
- `LetterSpacing` aus XAML entfernt (nicht in WPF unterstützt)
- **Verbesserte Fehlerbehandlung** und Logging-Mechanismen
- **Automatische Erstellung** des Ausgabeverzeichnisses
- Fallback-Verzeichniserstellung in `Write-Log` Funktion

---

## 📌 Version 1.4 (Release) – 2026-06-29

**🔧 IIS AppPool XML-Parsing Fixes, HealthChecker Integration & PDF-Optimierung**

### ✨ Änderungen
- **Integriert:** 17 HealthChecker-Diagnose-Checks für detaillierte Exchange-Umgebung-Analyse
  - Server-Überblick, Speichernutzung, CPU-Auslastung
  - DAG-Status und Datenbank-Copies
  - Transporteinstellungen und Rollen
  - Zertifikate und Ablauf-Benachrichtigungen
- **IIS AppPool Recycling:** XML-Struktur korrigiert (ApplicationHost.config Parsing)
  - Korrekte Element-Pfade für Recycling-Konfiguration
  - Detaillierte Recycling-Zeit Erfassung (4h, 14h, Event-basiert)
  - Verbesserte Assessment-Logik für Exchange vs. Non-Exchange Pools
- **PDF-Export optimiert:** Page-Break-Handling für besseres Drucklayout
  - Entfernte aggressive "page-break-before: always" auf Server-Header
  - Verbesserte Tabellenumbruch-Handhabung
  - Orphans/Widows-Control für bessere Textumbrüche

### 📚 Technisch
- Raffinierte XML-Namespace-Behandlung für ApplicationHost.config
- Erweiterte CSS @media print Regeln
- Robustere CIM Session-Fehlerbehandlung

### 🔄 Kompatibilität
- ✅ Exchange 2019, Exchange Server Subscription Edition (SE)
- ✅ PowerShell 5.0+
- ✅ Remote & Local Execution

---

## 📌 Version 1.3 (Release) – 2026-06-10

**🐛 Verbesserte Exchange-Edition-Erkennung**

### ✨ Änderungen
- Erkennung jetzt primär über Versionsnummer (15.0/15.1/15.2) statt nur über Build-Ranges.
- Zusätzliche Unterstützung für **Exchange 2013** (Version 15.0) und **Exchange 2016** (Version 15.1).
- Sauberere Fallback-Logik (kein hartes "2019"-Fallback mehr).
- Konsistente Logik zwischen `Get-ExchangeEdition` und `Get-ExchangeServerOverview`.

### 📚 Sonstige
- Versionsinformationen in Header und NOTES aktualisiert.

> **Hinweis:** Die Version 1.2 (TLS/SSL Konfiguration) wurde übersprungen und nicht als offizielles Release veröffentlicht.

---

## 📌 Version 1.1 (Release) – 2026-06-04

**✨ Neue Funktion: Transportkomponenten – Physische Speicherorte**

### 🆕 Neue Features
- Dokumentation für **Queue-Datenbank/Logs**.
- Dokumentation für **Message-Tracking-Logs** (Pfade und Konfiguration).
- Dokumentation für **SMTP-Protokolllogs** (Sende- und Empfangsverbindungen).
- Dokumentation für **Safety-Net** (Konfiguration und Datenbereiche).
- **Standard-Speicherorte Übersichtstabelle**.

### 🐛 Fixes
- Abschnittsnummern korrigiert und aktualisiert.

### 📚 Sonstige
- Dokumentation und Versionsinformationen aktualisiert.

---

## 📌 Version 1.0 (Release) – 2026-06-03

**🎉 Erste öffentliche Veröffentlichung**

### ✨ Neue Features
- ✅ Vollständige Exchange 2019 & Exchange Subscription Edition (SE) Unterstützung
- ✅ Automatische Edition-Erkennung
- ✅ CIM-Session mit DCOM-Fallback (kein WinRM erforderlich)
- ✅ Remote-Registry-Zugriff (.NET-basiert)
- ✅ Grafische Benutzeroberfläche (WPF)
- ✅ Multi-Format Export (HTML, PDF, Markdown)
- ✅ Detaillierte Erfassung von: Hardware, Exchange-Konfiguration, Zertifikat-Ablauf, Active Directory, FSMO-Rollen, DAG-Status, Transport-Regeln, Compliance-Details und EEMS-Monitoring.

### 🛠️ Technische Details
- **Sprache:** PowerShell 5.1+
- **Abhängigkeiten:** Exchange Management Shell, AD Module
- **Output:** HTML (mit CSS), PDF (optional), Markdown
- **Plattformen:** Windows Server, Client OS (mit Exchange Snap-In)

### 🐛 Bekannte Einschränkungen
- Mailbox-Inhalte werden nicht gelesen (nur Statistiken).
- Keine Passwörter enthalten.
- PDF-Export benötigt zusätzliche Tools.

### 🔜 Geplante Features (Roadmap)
- **v1.1 (Q3 2026):** Verbessertes GUI-Design, Excel-Export (.xlsx), Comparative Reports, automatische Fehlererkennung.
- **v1.2 (Q4 2026):** Multilingual Support, Cloud-Backup Integration, Compliance-Reports, API, Docker-Container.
- **v2.2:** Exchange Online Support, Hybrid-Mode, Web-Dashboard, Trend-Analyse, Predictive Maintenance Alerts.

---

### 📝 Version Numbering

Das Projekt folgt **Semantic Versioning** (`v[MAJOR].[MINOR].[PATCH]`).

### 🔄 Update-Prozess

- **Prüfen:** `git fetch origin` & `git log --oneline -n 5`
- **Update:** `git fetch origin` gefolgt von `git checkout [Version]` oder `git checkout main`.

### 📅 Unterstützungszeitraum

| Version | Release | Support bis | Status |
| :--- | :--- | :--- | :--- |
| v2.1 | 2026-11-01 | 2027-11-01 | 🟢 Active |
| v2.0 | 2026-07-16 | 2027-07-16 | 🟢 Active |
| v1.9 | 2026-07-15 | 2027-07-15 | 🟡 Legacy |
| v1.4 | 2026-06-29 | 2027-06-29 | 🟡 Legacy |
| v1.3 | 2026-06-10 | 2027-06-10 | 🟡 Legacy |
| v1.1 | 2026-06-04 | 2027-06-04 | 🟡 Legacy |
| v1.0 | 2026-06-03 | 2027-06-03 | 🔴 EOL |