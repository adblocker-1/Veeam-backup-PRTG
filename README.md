# Veeam-backup-prtg-tape

PRTG Advanced Sensor für Veeam Backup & Replication. Das Skript
`PRTG-VeeamBRStats-v3.ps1` meldet Statistiken über die Backups der letzten 24 Stunden
(bzw. eines konfigurierbaren Zeitraums) sowie die aktuelle Repository-Auslastung an PRTG.

Diese Variante erweitert das ursprüngliche Skript um die Überwachung von **Tape-Jobs**
(Backup to Tape und File to Tape) – zusätzlich zu Backup-, Backup-Copy-, Replication-
und Endpoint/Agent-Jobs.

## Überwachte Job-Typen

Die Auswahl erfolgt über den Parameter `-selChann` (Buchstaben kombinierbar, Default: `BCRET`):

| Buchstabe | Job-Typ |
|-----------|---------|
| `B` | Backup Jobs |
| `C` | Backup Copy Jobs |
| `R` | Replication Jobs |
| `E` | Endpoint / Agent Jobs |
| `T` | **Tape Jobs (Backup to Tape und File to Tape)** |

## Tape-Kanäle

Tape-Sessions werden separat über `Get-VBRTapeJob` ermittelt (sie sind nicht in
`Get-VBRBackupSession` enthalten) und über die Job-Eigenschaft `.Type` in zwei getrennte
Kanalsätze aufgeteilt:

- **Backup to Tape:** `Successful-BackupToTape`, `Warning-BackupToTape`,
  `Failes-BackupToTape`, `Running-BackupToTape`
- **File to Tape:** `Successful-FileToTape`, `Warning-FileToTape`,
  `Failes-FileToTape`, `Running-FileToTape`

Warnungs- und Fehler-Kanäle nutzen dieselben Limits (`LimitMaxWarning` / `LimitMaxError` = 0)
wie die übrigen Job-Typen. Nutzt eine Umgebung nur einen der beiden Tape-Typen, bleiben die
entsprechenden Kanäle bei `0`.

## Parameter

| Parameter | Beschreibung | Default |
|-----------|--------------|---------|
| `-BRHost` | Veeam Backup & Replication Host | `localhost` |
| `-reportMode` | Zeitraum: `Weekly`, `Monthly` oder Stundenzahl (Integer) | `24` |
| `-repoCritical` | Kritischer Schwellwert für freien Repository-Speicher in % | `10` |
| `-repoWarn` | Warn-Schwellwert für freien Repository-Speicher in % | `20` |
| `-selChann` | Auswahl der Job-Typen (siehe Tabelle oben) | `BCRET` |
| `-httppush` | Aktiviert HTTP Push (nützlich beim Ausführen direkt auf dem Veeam-Server) | – |
| `-httptoken` | HTTP Push Token | – |
| `-httpserver` | Hostname des PRTG-Servers für HTTP Push | – |
| `-httpport` | HTTP Push Port | `5050` |
| `-HttpPushUseSSL` | HTTPS für HTTP Push verwenden | `$false` |

## Beispiele

```powershell
# Alle Job-Typen inkl. Tape (Default)
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local

# Nur Tape-Jobs, mit Debug-Ausgabe der Session-Zähler
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local -selChann "T" -Debug

# Monatszeitraum, Repository-Schwellwerte angepasst
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local -reportmode "Monthly" -repoCritical 80 -repoWarn 70

# Ausführung auf dem Veeam-Server selbst via HTTP Push
.\PRTG-VeeamBRStats-v3.ps1 -httppush -httpserver 10.10.10.10 -httptoken 24A26A91-D292-4FF7-895D-B5E128A4D6C9 -httpport 5050
```

## Voraussetzungen

- PowerShell 3 oder höher
- Veeam Backup & Replication PowerShell Module bzw. Snapin (v11 / v12), erreichbar über die
  installierte Veeam Console

## Credits

Basierend auf der Arbeit von Shawn Masterson, Bernd Leinfelder (Scale-out Repositories),
Guy Zuercher (Endpoint Backups), Chris Arceneaux (Cloud Repositories) und Jannos-443 (HTTP Push).
