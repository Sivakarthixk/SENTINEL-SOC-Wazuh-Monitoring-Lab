\# SENTINEL SOC â€“ Mini Enterprise SOC Monitoring Lab Using Wazuh



\## Project Overview



SENTINEL SOC is a hands-on Security Operations Center (SOC) monitoring project built using Wazuh SIEM. It demonstrates centralized security monitoring, log analysis, threat detection, alert investigation, and security visualization across Windows and Linux environments.



\## Objectives



\- Build a mini enterprise SOC environment.

\- Monitor Windows and Linux security events.

\- Detect suspicious authentication activity.

\- Identify encoded PowerShell execution.

\- Monitor scheduled task creation.

\- Detect Windows audit policy changes.

\- Analyze security alerts using Wazuh.

\- Develop practical SOC Analyst L1 investigation skills.



\## Lab Environment



| Component | Configuration |

|---|---|

| SIEM Platform | Wazuh 4.14.11 |

| SOC Server | Ubuntu 24.04.5 LTS |

| Endpoint | Windows 10 VM |

| Windows Agent ID | 003 |

| Dashboard | Wazuh Dashboard |

| Virtualization | Oracle VirtualBox |

| Custom Rules | Wazuh local rules |



\## Key Detection Capabilities



\- Windows authentication monitoring

\- Linux SSH authentication monitoring

\- Encoded PowerShell detection

\- Scheduled task creation detection

\- Windows audit policy change detection

\- Security alert severity analysis

\- Windows/Linux authentication event comparison



\## SENTINEL SOC Dashboard



The customized dashboard includes nine visualizations:



1\. Total Security Alerts

2\. Alert Severity Distribution

3\. Critical Alerts (Level 12â€“15)

4\. Linux SSH Failed Logins

5\. Linux SSH Successful Logins

6\. Windows Security Alerts

7\. Encoded PowerShell Detection

8\. Scheduled Task Creation

9\. Windows Audit Policy Changed



Features include a 24-hour time filter, 30-second automatic refresh, and endpoint-specific filtering.



\## Project Architecture



See [SENTINEL_SOC_Architecture.md](Architecture/SENTINEL_SOC_Architecture.md) for the architecture diagram.


\## Documentation and Evidence



This repository contains:



\- Lab-wise documentation and reports

\- Detection validation evidence

\- Custom Wazuh detection rules

\- Dashboard screenshots

\- Architecture documentation

\- Investigation findings



\## Learning Outcomes



\- SIEM deployment and configuration

\- Windows and Linux log analysis

\- Security event investigation

\- Detection rule development

\- MITRE ATT\&CK mapping

\- SOC alert triage and analysis

\- Security monitoring and reporting



\## Project Status



Core monitoring labs and lab reports completed. Dashboard customization completed. Final documentation, evidence organization, and backup verification are in progress.



\## Disclaimer



This project was developed in a controlled virtual lab for educational and cybersecurity training purposes.



\---



\*\*Project:\*\* SENTINEL SOC  

\*\*Platform:\*\* Wazuh SIEM  

\*\*Focus:\*\* Security Operations Center Monitoring and Detection


