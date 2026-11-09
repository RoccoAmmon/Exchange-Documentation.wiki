# 📖 Welcome to Exchange-Documentation Wiki

**DE:** Willkommen im offiziellen Wiki des **Exchange Server Dokumentations-Tools**! Dieses Wiki enthält ausführliche Dokumentation, Beispiele, Troubleshooting-Guides und Best Practices.
**EN:** Welcome to the official wiki of the **Exchange Server Documentation Tool**! This wiki contains detailed documentation, examples, troubleshooting guides, and best practices.

---

## 🚀 Schnellstart / Quick Start

**DE:** Neu hier? Beginnen Sie hier:
**EN:** New here? Start here:

1. **[Installation Guide](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/wikis/Installation)** – Schritt-für-Schritt Setup / Step-by-step setup
2. **[Erste Schritte / Getting Started](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/wikis/Bedienung)** – Grundlegende Verwendung / Basic usage
3. **[Beispiele / Examples](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/wikis/Beispiele)** – Praktische Use Cases / Practical use cases

---

## 📚 Dokumentation nach Thema / Documentation by Topic

### Einrichtung & Grundlagen / Setup & Basics
- 📋 [**Installation**](Installation) – Voraussetzungen, Installation, Erste Schritte / Requirements, installation, first steps
- 🎮 [**Bedienung / Usage**](Bedienung) – Parameter, Optionen, GUI-Anleitung / Parameters, options, GUI guide
- ⚙️ [**Konfiguration / Configuration**](Konfiguration) – Erweiterte Einstellungen, Anpassungen / Advanced settings, customization

### Praktische Anwendung / Practical Application
- 💡 [**Beispiele / Examples**](Beispiele) – 10+ praktische Verwendungsszenarien / Practical usage scenarios
- 📊 [**Output-Struktur / Output Structure**](Output-Struktur) – Aufbau der generierten Dokumente / Structure of generated documents
- 🎯 [**Best Practices**](Best-Practices) – Tipps & Tricks, Optimierungen / Tips, tricks, optimizations

### Hilfe & Support / Help & Support
- ❓ [**FAQ**](FAQ) – Häufig gestellte Fragen / Frequently asked questions
- 🐛 [**Troubleshooting**](Troubleshooting) – Probleme & Lösungen / Problems & solutions
- 📋 [**Changelog**](Changelog) – Versionshistorie & Updates / Version history & updates

---

## 🎯 Was macht dieses Tool? / What Does This Tool Do?

**DE:** Das **Exchange Dokumentations-Tool** erstellt automatisch eine umfassende **HTML-Dokumentation** von Exchange On-Premises Umgebungen. Es erfasst:
**EN:** The **Exchange Documentation Tool** automatically creates comprehensive **HTML documentation** of Exchange On-Premises environments. It captures:

✅ Hardware & system information  
✅ Exchange configuration & URLs  
✅ Databases & high availability (DAG)  
✅ Certificates & security  
✅ Transport rules & policies  
✅ Compliance & DLP  
✅ Active Directory integration  
✅ Event logs & status  
✅ Message Queue analysis (v1.6)  
✅ Calendar & Resource Mailboxes (v1.6)  
✅ Exchange Archive (v1.6)  
✅ Message Size Limits (v1.6)  
✅ Partner Applications (v1.6)  
✅ Federated Sharing (v1.6)  
✅ OAuth / Certificate Based Auth (v1.6)  
✅ Windows Features & Roles (v1.7)  
✅ .NET Framework Version & DLLs (v1.7)  
✅ Pending reboots (v1.7)  
✅ CPU Throttling analysis (v1.7)  
✅ Visual C++ Redistributable (v1.7)  
✅ Credential Guard status (v1.7)  
✅ Local administrators (v1.7)  
✅ Domain Trusts & encryption (v1.7)  
✅ FIP-FS Scan Engine version (v1.7)  
✅ Exchange Setting Overrides (v1.7)  
✅ Server Component State (v1.7)  
✅ Security CVE check (v1.7)  
✅ HTTP Proxy configuration (v1.7)  
✅ Installed antivirus (v1.7)  
✅ NIC Receive Buffer analysis (v1.7)  
✅ Automatic Database Reseed (AutoReseed) (v1.8)  
✅ Security CVE via BSI RSS-Feed (v1.8)  
✅ FIP-FS Scan Engine fallback search (v1.8)  
✅ Exchange Build catalog & online sync (v1.9)  
✅ Product name display & update warning (v1.9)  
✅ Support end detection & critical marking (v1.9)  
✅ DE/EN language switch & localized reports (v2.0)  
✅ A4 landscape PDF export & clean table page breaks (v2.2)  
✅ `-PdfOrientation Landscape|Portrait` & GUI toggle (v2.2)  
✅ Automatic self-update via GitLab Releases (v2.1)  
✅ GUI update badge & `-NoUpdateCheck`/`-NoSelfUpdate` (v2.1)  
✅ Parallel reachability check with TCP fallback (v2.1)  

---

## 🔧 Systemanforderungen / System Requirements

| Komponente / Component | Anforderung / Requirement |
|---|---|
| **PowerShell** | 5.1 or higher |
| **Exchange** | 2019 or Subscription Edition (SE) |
| **AD Module** | Required for AD queries |
| **Netzwerk / Network** | CIM/RPC or WinRM to servers |
| **Rechte / Permissions** | Administrator on target servers |

---

## 💡 Häufige Fragen / Frequently Asked Questions (Quick Links)

- ❓ [Muss ich auf einem Exchange-Server arbeiten? / Do I need to run on an Exchange server?](FAQ#muss-ich-auf-einem-exchange-server-arbeiten)
- ❓ [Wie lange dauert die Dokumentation? / How long does documentation take?](FAQ#wie-lange-dauert-die-dokumentation)
- ❓ [Können mehrere Server gleichzeitig dokumentiert werden? / Can multiple servers be documented at once?](FAQ#können-mehrere-server-gleichzeitig-dokumentiert-werden)
- ❓ [Was passiert mit meinen Daten? / What happens to my data?](FAQ#was-passiert-mit-meinen-daten)

→ [Alle FAQ anschauen / View all FAQs](FAQ)

---

## 🐛 Problem?

- 📖 Schaue in [Troubleshooting](Troubleshooting)
- 💬 Öffne ein [GitLab Issue](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/issues)
- 📞 Siehe [Support-Seite](Troubleshooting#support)

---

## 📖 Weitere Ressourcen

- 🔗 [GitLab Repository](https://gitlab.com/RoccoAmmon/Exchange-Documentation)
- 📝 [README](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/blob/main/README.md)
- 📋 [Changelog](Changelog)
- 🐛 [Issues & Bugs](https://gitlab.com/RoccoAmmon/Exchange-Documentation/-/issues)

---

**Version:** 2.2 | **Letztes Update:** 2026-11-09 | **Autor:** Rocco Ammon
