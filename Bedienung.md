# Bedienung

Parameter (wichtige Beispiele):

- `-ExchangeServers` : Array mit Servernamen, z.B. `@('EX01','EX02')`. Wenn nicht gesetzt, öffnet das Skript eine GUI zur Auswahl.
- `-OutputPath` : Ausgabeordner (Standard: `C:\ExchangeDoku`)
- `-CompanyName` : Firmenname im Bericht
- `-OutputFormats` : `HTML`, `PDF`, `Markdown` (Standard: `HTML`)

Beispiel (GUI unterdrücken):

```powershell
.\Exchange_Dokumentation.ps1 -ExchangeServers @('EX01') -CompanyName 'Meine Firma' -OutputPath 'D:\Doku' -NoGui
```

GUI: Startet eine WPF-Oberfläche zur Auswahl von Servern, Sektionen und Ausgabeformaten.

Hinweis: Das Skript benutzt CIM mit DCOM-Fallback, somit funktioniert es auch ohne funktionierendem WinRM.
