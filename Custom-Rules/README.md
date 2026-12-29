\# SENTINEL SOC – Custom Wazuh Detection Rules



\## Overview



This folder contains custom Wazuh detection rules developed for the SENTINEL SOC monitoring project.



\## Detection Rules



| Rule ID | Detection | Severity | Validation |

|---|---|---:|---|

| 100100 | Encoded PowerShell execution | 10 | Validated |

| 100101 | Scheduled task creation | 7 | Validated |

| 100102 | Scheduled task modification | 7 | Pending |

| 100103 | Windows service creation | 8 | Pending |



\## MITRE ATT\&CK Mapping



| Rule ID | Technique | MITRE ID |

|---|---|---|

| 100100 | PowerShell | T1059.001 |

| 100100 | Obfuscated Files or Information | T1027 |

| 100101 | Scheduled Task/Job | T1053.005 |

| 100102 | Scheduled Task/Job | T1053.005 |

| 100103 | Windows Service | T1543.003 |



\## Files



\- `SENTINEL\_SOC\_local\_rules.xml` – Exported local Wazuh rules configuration.



\## Validation Notes



Rules 100100 and 100101 were successfully observed generating alerts in the Wazuh environment.



Rules 100102 and 100103 are included in the configuration but have not yet been independently validated.



Rule 100001 is a default Wazuh example rule and is not a custom SENTINEL SOC detection.



\## Disclaimer



These rules were developed and tested in a controlled virtual cybersecurity lab for educational purposes.

