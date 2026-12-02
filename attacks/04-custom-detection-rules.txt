# Stage 04 – Custom Detection Rules

## Objective
Close the detection gaps found in Attack 03, where a fileless download cradle and PowerShell
evasion flags triggered only a generic low-severity alert (rule 92027, level 4).

## Rules written
Added to `/var/ossec/etc/rules/local_rules.xml`:

| Rule ID | Trigger | Level | MITRE |
|---|---|---|---|
| 100100 | PowerShell command line containing download-cradle keywords (DownloadString, Net.WebClient, IEX, Invoke-WebRequest...) | 12 | T1059.001, T1105 |
| 100101 | PowerShell command line containing evasion flags (-WindowStyle Hidden, -ExecutionPolicy Bypass...) | 12 | T1059.001, T1562.001 |

Both build on Sysmon process-creation events (`sysmon_event1`) and match the command line with a
case-insensitive PCRE2 regex.

## Result
The same attacks that previously scored level 4 now raise level 12 alerts with accurate descriptions
and MITRE mappings, so they would reach an analyst instead of being buried.

## Note on validation
The live download cradle was blocked by Windows Defender ("Access is denied") before execution — a
defence-in-depth result. Rule 100100 was therefore validated with a command that logs the same
command-line pattern without performing a real download.

## Evidence
| Screenshot | Shows |
|---|---|
| `screenshots/08-custom-rules-local-xml.png` | The custom rules in local_rules.xml |
| `screenshots/08b-custom-rule-fired.png` | Both rules firing at level 12 |
| `screenshots/08c-custom-rule-detail.png` | Rule 100100 detail |
| `screenshots/08d-custom-rule-detail.png` | Rule 100101 detail |