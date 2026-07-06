# Sicherheitsrichtlinie

## Unterstützte Versionen

Sicherheitsupdates werden für die jeweils aktuelle Version des Skripts
`PRTG-VeeamBRStats-v3.ps1` bereitgestellt.

| Version | Unterstützt |
|---------|-------------|
| 3.1.x   | :white_check_mark: |
| < 3.1   | :x: |

## Sicherheitslücke melden

Bitte melde Sicherheitslücken **nicht** über öffentliche GitHub-Issues.

Nutze stattdessen einen der folgenden Wege:

- **GitHub Security Advisories:** Über den Reiter *Security* → *Report a vulnerability*
  (bevorzugt, private Meldung).
- **E-Mail:** an den Repository-Eigentümer.

Bitte gib in deiner Meldung möglichst folgende Informationen an:

- Betroffene Datei bzw. Codestelle
- Beschreibung der Schwachstelle und mögliche Auswirkungen
- Schritte zur Reproduktion (falls vorhanden)
- Vorschlag zur Behebung (optional)

Du erhältst in der Regel innerhalb von **7 Tagen** eine erste Rückmeldung.
Nach Bestätigung der Lücke stimmen wir das weitere Vorgehen und einen Zeitplan
für die Behebung mit dir ab.

## Hinweise zum sicheren Betrieb

Dieses Skript liest Daten aus Veeam Backup & Replication und meldet sie an PRTG.
Beim Einsatz sollte Folgendes beachtet werden:

- **Zugangsdaten / Tokens** (z. B. der HTTP-Push-Token) nicht im Klartext in
  Skripten, Sensor-Parametern oder Logs hinterlegen, wenn vermeidbar. In PRTG
  sollten sensible Parameter als „geschützte" Felder gespeichert werden.
- **HTTP Push** überträgt die Daten standardmäßig unverschlüsselt. Für den Versand
  über nicht vertrauenswürdige Netze `-HttpPushUseSSL $true` verwenden.
- Das Skript mit einem **Dienstkonto mit minimalen Rechten** ausführen, das nur
  lesenden Zugriff auf Veeam benötigt.
