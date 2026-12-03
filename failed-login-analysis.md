# Failed Login Event Investigation

## Objective
Understand and investigate failed Windows authentication attempts using Windows Security Event Logs.

## Tools Used
- Windows Server 2022
- Windows Event Viewer
- Windows Security Logs

## Event Investigated

| Event ID | Description |
| 4625 | An account failed to log on |

## Implementation Steps
1. Opened Windows Event Viewer.
2. Navigated to Windows Logs → Security.
3. Filtered the Security logs using Event ID 4625.
4. Located failed logon event records.
5. Reviewed the available event details.

## Investigation Findings
- Event ID 4625 records failed logon attempts.
- Windows Security logs provide information useful for investigating authentication failures.
- Repeated failed logon events can be investigated as potential indicators of suspicious activity.

## Security Relevance
Monitoring failed authentication attempts helps security analysts identify possible:
- Repeated password failures.
- Unauthorized login attempts.
- Potential brute-force activity.

## Learning Outcomes
- Understanding Windows authentication events.
- Filtering Security logs by Event ID.
- Investigating failed logon records.
- Understanding authentication monitoring.

