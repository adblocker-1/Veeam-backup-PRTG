# Veeam-backup-prtg-tape

PRTG Advanced Sensor für **Veeam Backup & Replication**. Das Skript
`PRTG-VeeamBRStats-v3.ps1` sammelt in einem Durchlauf Statistiken über die Jobs der letzten
24 Stunden (bzw. eines frei konfigurierbaren Zeitraums) sowie die aktuelle Auslastung der
Repositories und gibt sie als PRTG-XML mit mehreren Kanälen aus.

Diese Variante erweitert das ursprüngliche Skript um die Überwachung von **Tape-Jobs**
(Backup to Tape und File to Tape) – zusätzlich zu Backup-, Backup-Copy-, Replication- und
Endpoint/Agent-Jobs.

## Funktionsübersicht

- Auswertung mehrerer Veeam-Job-Typen in einem Sensor (per `-selChann` wählbar)
- Zählung der Sessions je Ergebnis: erfolgreich, Warnung, fehlgeschlagen, laufend
- Repository-Auslastung (freier Speicher in %) inkl. Warn-/Fehler-Schwellwerten
- Unterstützung für **Scale-out Backup Repositories** (Auswertung der Extents)
- Unterstützung für **Cloud-Repositories** (Veeam Cloud Connect)
- Übertragene und gelesene Datenmenge bei Backup-Jobs (GB)
- Zwei Ausführungsmodi: direkter Sensor-Aufruf (Standard-Ausgabe) oder **HTTP Push**
- Automatischer Wechsel in den 64-Bit-PowerShell-Prozess auf 64-Bit-Systemen
- Robuste Fehlerbehandlung: unerwartete Fehler werden als PRTG-Fehlertext ausgegeben und
  die Veeam-Session sauber getrennt

## Voraussetzungen

- Windows mit **PowerShell 3** oder höher
- **Veeam Backup & Replication Console** auf dem ausführenden Host, inkl. PowerShell-Modul
  `Veeam.Backup.PowerShell` (v11 / v12) oder – als Fallback – dem `VeeamPSSnapIn`
- Ein Windows-Konto mit (lesendem) Zugriff auf den Veeam Backup & Replication Server
- PRTG (für den Sensortyp *EXE/Script Advanced* oder *HTTP Push Data Advanced*)

## Job-Typen (`-selChann`)

Über den Parameter `-selChann` wird ausgewählt, welche Job-Typen ausgewertet werden. Die
Buchstaben sind beliebig kombinierbar (Default: `BCRET`):

| Buchstabe | Job-Typ |
|-----------|---------|
| `B` | Backup Jobs |
| `C` | Backup Copy Jobs |
| `R` | Replication Jobs |
| `E` | Endpoint / Agent Jobs |
| `T` | Tape Jobs (Backup to Tape und File to Tape) |

Beispiel: `-selChann "BR"` wertet nur Backup- und Replication-Jobs aus.

## Ausgabekanäle

Alle Kanäle beziehen sich – sofern nicht anders angegeben – auf die Sessions innerhalb des
gewählten Zeitraums (`-reportMode`).

### Backup Jobs (`B`)

| Kanal | Bedeutung |
|-------|-----------|
| `Successful-Backups` | erfolgreiche Sessions |
| `Warning-Backups` | Sessions mit Warnung (Fehler-Limit ab 1) |
| `Failes-Backups` | fehlgeschlagene Sessions (inkl. solcher, die erneut versucht werden) |
| `Failed-Backups` | endgültig fehlgeschlagene Sessions (kein Retry mehr) |
| `Running-Backups` | aktuell laufende Sessions |
| `TotalBackupRead` | insgesamt gelesene Datenmenge (GB) |
| `TotalBackupTransfer` | insgesamt übertragene Datenmenge (GB) |

### Backup Copy Jobs (`C`)

| Kanal | Bedeutung |
|-------|-----------|
| `Successful-BackupCopys` | erfolgreiche Sessions |
| `Warning-BackupCopys` | Sessions mit Warnung |
| `Failes-BackupCopys` | fehlgeschlagene Sessions |
| `Failed-BackupCopys` | endgültig fehlgeschlagene Sessions |
| `Running-BackupCopys` | laufende Sessions |
| `Idle-BackupCopys` | im Leerlauf befindliche Copy-Jobs (Continuous-Modus) |

### Replication Jobs (`R`)

| Kanal | Bedeutung |
|-------|-----------|
| `Successful-Replications` | erfolgreiche Sessions |
| `Warning-Replications` | Sessions mit Warnung |
| `Failes-Replications` | fehlgeschlagene Sessions |
| `Failed-Replications` | endgültig fehlgeschlagene Sessions |
| `Running-Replications` | laufende Sessions |

### Endpoint / Agent Jobs (`E`)

| Kanal | Bedeutung |
|-------|-----------|
| `Successful-Endpoints` | erfolgreiche Sessions |
| `Warning-Endpoints` | Sessions mit Warnung |
| `Failes-Endpoints` | fehlgeschlagene Sessions |
| `Running-Endpoints` | laufende Sessions |

### Tape Jobs (`T`)

Tape-Sessions werden separat über `Get-VBRTapeJob` ermittelt (sie sind nicht in
`Get-VBRBackupSession` enthalten) und über die Job-Eigenschaft `.Type` in zwei getrennte
Kanalsätze aufgeteilt. Nutzt eine Umgebung nur einen der beiden Tape-Typen, bleiben die
entsprechenden Kanäle bei `0`.

| Kanal | Bedeutung |
|-------|-----------|
| `Successful-BackupToTape` / `Warning-BackupToTape` / `Failes-BackupToTape` / `Running-BackupToTape` | Backup-to-Tape-Sessions je Ergebnis |
| `Successful-FileToTape` / `Warning-FileToTape` / `Failes-FileToTape` / `Running-FileToTape` | File-to-Tape-Sessions je Ergebnis |

### Repository (immer aktiv)

Für jedes Repository wird ein Kanal `REPO - <Name>` mit dem **freien Speicher in Prozent**
ausgegeben. Ausgewertet werden normale Repositories, die Extents von Scale-out Backup
Repositories sowie Cloud-Repositories.

- `LimitMinWarning` = Wert von `-repoWarn`
- `LimitMinError` = Wert von `-repoCritical`

> **Hinweis zu „Failes" vs. „Failed":** `Failes-*` zählt **alle** fehlgeschlagenen Sessions,
> `Failed-*` nur die **endgültig** fehlgeschlagenen (die nicht erneut versucht werden). So
> lassen sich vorübergehende Fehler von echten Ausfällen unterscheiden.

## Parameter

| Parameter | Beschreibung | Default |
|-----------|--------------|---------|
| `-BRHost` | Veeam Backup & Replication Host | `localhost` |
| `-reportMode` | Zeitraum: `Weekly` (168 h), `Monthly` (720 h) oder Stundenzahl (Integer) | `24` |
| `-repoCritical` | Kritischer Schwellwert für freien Repository-Speicher in % (1–99) | `10` |
| `-repoWarn` | Warn-Schwellwert für freien Repository-Speicher in % (1–99) | `20` |
| `-selChann` | Auswahl der Job-Typen (siehe Tabelle oben) | `BCRET` |
| `-httppush` | Aktiviert HTTP Push (nützlich beim Ausführen direkt auf dem Veeam-Server) | – |
| `-httptoken` | HTTP Push Token | – |
| `-httpserver` | Hostname des PRTG-Servers für HTTP Push | – |
| `-httpport` | HTTP Push Port | `5050` |
| `-HttpPushUseSSL` | HTTPS für HTTP Push verwenden | `$false` |

## Einrichtung in PRTG

### Variante A: EXE/Script Advanced Sensor

1. `PRTG-VeeamBRStats-v3.ps1` nach
   `...\PRTG Network Monitor\Custom Sensors\EXEXML\` auf der PRTG-Probe kopieren.
2. Einen Sensor **EXE/Script Advanced** anlegen und das Skript auswählen.
3. Parameter setzen, z. B.: `-BRHost veeam01.lan.local -reportMode 24`.
4. Der ausführende PRTG-Probe-Dienst benötigt Zugriff auf die Veeam-Konsole und den
   Veeam-Server (ggf. eigenen Windows-Anmeldedaten am Sensor hinterlegen).

### Variante B: HTTP Push (Ausführung auf dem Veeam-Server)

Wird das Skript direkt auf dem Veeam-Server (z. B. per Aufgabenplanung) ausgeführt, kann es
das Ergebnis an einen Sensor **HTTP Push Data Advanced** senden:

```powershell
.\PRTG-VeeamBRStats-v3.ps1 -httppush -httpserver 10.10.10.10 -httptoken <TOKEN> -httpport 5050
```

## Beispiele

```powershell
# Alle Job-Typen inkl. Tape (Default)
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local

# Nur Tape-Jobs, mit Debug-Ausgabe der Session-Zähler und Repository-Tabelle
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local -selChann "T" -Debug

# Nur Backup- und Replication-Jobs
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local -selChann "BR"

# Monatszeitraum, Repository-Schwellwerte angepasst
.\PRTG-VeeamBRStats-v3.ps1 -BRHost veeam01.lan.local -reportmode "Monthly" -repoCritical 80 -repoWarn 70

# Ausführung auf dem Veeam-Server selbst via HTTP Push
.\PRTG-VeeamBRStats-v3.ps1 -httppush -httpserver 10.10.10.10 -httptoken 24A26A91-D292-4FF7-895D-B5E128A4D6C9 -httpport 5050
```

## So sieht es im PRTG-Dashboard aus

PRTG stellt jeden `<result>`-Kanal als eigenen Sensor-Kanal dar. Ein Sensor bündelt also
alle Job-Typen und Repositories. Beispielhafte Kanalübersicht (Werte nur zur
Veranschaulichung):

| Kanal | Wert | Status |
|-------|------|--------|
| Successful-Backups | 12 | 🟢 Up |
| Warning-Backups | 1 | 🟡 Warning |
| Failes-Backups | 0 | 🟢 Up |
| Failed-Backups | 0 | 🟢 Up |
| Running-Backups | 2 | 🟢 Up |
| TotalBackupRead | 1.480 GB | 🟢 Up |
| TotalBackupTransfer | 620 GB | 🟢 Up |
| Successful-BackupCopys | 4 | 🟢 Up |
| Idle-BackupCopys | 1 | 🟢 Up |
| Successful-Replications | 3 | 🟢 Up |
| Successful-BackupToTape | 2 | 🟢 Up |
| Failes-BackupToTape | 0 | 🟢 Up |
| Successful-FileToTape | 1 | 🟢 Up |
| REPO - Main Backup Repo | 42 % | 🟢 Up |
| REPO - Tape Staging | 18 % | 🟡 Warning |
| REPO - Cloud Connect | 8 % | 🔴 Down |

- Der **Sensor-Status** richtet sich nach dem „schlechtesten" Kanal: sobald ein
  Warnungs-/Fehler-Kanal seinen Grenzwert überschreitet bzw. ein Repository unter
  `-repoWarn` / `-repoCritical` fällt, geht der Sensor auf **Warning** bzw. **Down**.
- In den **Kanaleinstellungen** lässt sich jeder Kanal einzeln als „Primärkanal" festlegen
  (für die grafische Vorschau) oder in Karten/Diagramme des Dashboards übernehmen.

```text
Veeam BR Stats  ●  Warning
├─ Successful-Backups .......... 12
├─ Warning-Backups .............  1   ⚠ über Limit (Max 0)
├─ Failed-Backups ..............  0
├─ Successful-BackupToTape .....  2
├─ Successful-FileToTape .......  1
├─ REPO - Main Backup Repo ..... 42 %
└─ REPO - Cloud Connect ........  8 %  ⛔ unter Critical (10 %)
```

> Möchtest du einen echten Screenshot einbinden, lege ihn z. B. unter `docs/prtg-dashboard.png`
> ab und verlinke ihn hier: `![PRTG Dashboard](docs/prtg-dashboard.png)`.

## Fehlerbehandlung & Debugging

- Tritt ein unerwarteter Fehler auf, gibt das Skript ein PRTG-XML mit `<error>1</error>` und
  einer Fehlermeldung aus und trennt die Veeam-Session sauber.
- Mit `-Debug` werden zusätzlich eine Tabelle der Repository-Auslastung sowie die ermittelten
  Session-Zähler je Job-Typ auf der Konsole ausgegeben – hilfreich zum Testen der Parameter.

## Sicherheit

Hinweise zum sicheren Betrieb (Schutz von Tokens, SSL für HTTP Push, Dienstkonto mit
minimalen Rechten) sowie zum Melden von Sicherheitslücken stehen in [`SECURITY.md`](SECURITY.md).

## Credits

Basierend auf der Arbeit von:

- **Shawn Masterson** – ursprüngliches Reporting-Skript
- **Bernd Leinfelder** – Scale-out Repository-Auswertung
- **Guy Zuercher** – Endpoint-Backup-Teil und weitere Verbesserungen
- **Chris Arceneaux** – Cloud-Repository-Auswertung
- **Jannos-443** – HTTP-Push-Funktionalität
