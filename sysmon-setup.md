# Windows Endpoint Monitoring Using Sysmon

## Objective
Monitor Windows endpoint activity and investigate process creation events using Microsoft Sysmon.

## Tools Used
- Windows Server 2022
- Microsoft Sysmon
- Windows Event Viewer
- Oracle VirtualBox

## Implementation Steps
1. Downloaded and extracted Sysmon.
2. Installed Sysmon on the Windows lab system.
3. Started and verified the Sysmon service.
4. Opened Event Viewer.
5. Navigated to:

   Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

6. Inspected Event ID 1 (Process Creation).
7. Investigated PowerShell-related process activity.

## Important Event ID

| Event ID | Description |
| 1 | Process Creation |

## Investigation
Sysmon Operational logs were inspected to identify process execution activity.
A PowerShell process creation event was observed, including its executable path and process details.

## Learning Outcomes
- Understanding endpoint telemetry.
- Monitoring process execution.
- Using Windows Event Viewer.
- Identifying PowerShell process activity.
- Understanding the importance of endpoint visibility.
