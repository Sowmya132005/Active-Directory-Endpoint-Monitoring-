# SIEM Monitoring and Investigation Using Splunk

## Objective
Explore Splunk Enterprise for searching and investigating Windows Sysmon event data.

## Tools Used
- Splunk Enterprise
- Windows Sysmon
- Windows Event Logs
- Kali Linux (additional lab environment)

## Implementation Steps
1. Started Splunk Enterprise.
2. Accessed the Splunk Web interface.
3. Logged into the Splunk dashboard.
4. Opened the Search & Reporting application.
5. Searched available Windows Sysmon event data.
6. Investigated PowerShell-related process records.

## Log Investigation

The following search was used to inspect Sysmon events:

```spl
index=* source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
```

A search using the Sysmon sourcetype was also performed:

```spl
index=* sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| head 20
```

More than 10,000 matching Sysmon events were observed in one search.

## Investigation Focus
- Windows Sysmon event records.
- Process execution activity.
- PowerShell-related records.
- Searching and filtering security telemetry.

## Learning Outcomes
- Understanding SIEM fundamentals.
- Navigating Splunk Search & Reporting.
- Searching Windows event data.
- Investigating endpoint telemetry.
- Understanding log-based security monitoring.

