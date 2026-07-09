# 📋 Changelog

Versionshistorie und Update-Informationen.

---

## 📌 Version 1.7 (Release) – 2026-07-10

**✨ 13 neue System- & Sicherheitschecks**

### ✨ Änderungen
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

### 📚 Technisch
- Version auf 1.7 aktualisiert (Synopsis, GUI, Konsole)
- 15 neue Funktionen implementiert (Nr. 43–57)
- CHANGELOG.md, Readme.md und Wiki aktualisiert

---

## 📌 Version 1.6 (Release) – 2026-07-10

**✨ 7 neue Dokumentationsbereiche**

### ✨ Änderungen
- **Message Queue Analyse** – Warteschlangen, Status, Nachrichtenanzahl pro Server
- **Calendar & Resource Mailbox** – Raum-/Ressourcenpostfächer, AutomateProcessing, BookingWindow, AllowConflicts
- **Exchange Archive** – Archivpostfächer, ArchiveQuota, ArchiveWarningQuota, Auto-Expanding Archive
- **Exchange Message Size Limits** – Limits auf Org-, Connector-, Remote-Domain- und Benutzer-Ebene
- **Partner Applications** – OAuth-App-Registrierungen (SharePoint, Skype, CRM)
- **Federated Sharing** – Federation Trust, Organization Relationships, Federated Domains
- **OAuth / Certificate Based Auth** – Auth Server, Auth Config, OAuth-Zertifikate, CBA

### 📚 Technisch
- Version auf 1.6 aktualisiert (Synopsis, GUI, Konsole)
- CHANGELOG.md und Readme.md aktualisiert
- GUI Version-Badge auf schwarze Schrift umgestellt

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
- **v2.0 (2027):** Exchange Online Support, Hybrid-Mode, Web-Dashboard, Trend-Analyse, Predictive Maintenance Alerts.

---

### 📝 Version Numbering

Das Projekt folgt **Semantic Versioning** (`v[MAJOR].[MINOR].[PATCH]`).

### 🔄 Update-Prozess

- **Prüfen:** `git fetch origin` & `git log --oneline -n 5`
- **Update:** `git fetch origin` gefolgt von `git checkout [Version]` oder `git checkout main`.

### 📅 Unterstützungszeitraum

| Version | Release | Support bis | Status |
| :--- | :--- | :--- | :--- |
| v1.4 | 2026-06-29 | 2027-06-29 | 🟢 Active |
| v1.3 | 2026-06-10 | 2027-06-10 | 🟡 Legacy |
| v1.1 | 2026-06-04 | 2027-06-04 | 🟡 Legacy |
| v1.0 | 2026-06-03 | 2027-06-03 | 🟡 Legacy |
| v2.0 | 2027 | TBD | 🔵 Future |