# Installation

Voraussetzungen:
- PowerShell 5.1 oder PowerShell 7.x
- Exchange Management Shell (oder Exchange SE Modul)
- Active Directory PowerShell-Modul (wenn AD-Abfragen nötig)
- Administrative Rechte auf den zu dokumentierenden Exchange-Servern

Schritte:
1. Repository klonen:

```powershell
git clone https://github.com/RoccoAmmon/Exchange-Documentation.git
cd Exchange-Documentation
```

2. Skript ausführen (Beispiel):

```powershell
.\Exchange_Dokumentation.ps1 -ExchangeServers @('EX01','EX02') -CompanyName 'Contoso GmbH' -OutputPath 'C:\Temp\ExchangeDoku'
```

3. Ergebnis: HTML-Datei im `OutputPath` mit vollständiger Dokumentation.
