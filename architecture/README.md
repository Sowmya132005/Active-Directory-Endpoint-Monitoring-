# Lab Architecture

## Overview

The lab demonstrates Windows endpoint monitoring and security event investigation using Windows Server, Sysmon, and Splunk Enterprise.

## Components

1. **Windows Server 2022:** Windows lab environment and Active Directory Domain Services exploration.
2. **Sysmon:** Captures endpoint activity, including process creation events.
3. **Windows Event Viewer:** Used to inspect Sysmon and Windows Security logs.
4. **Splunk Enterprise:** Used to search and investigate available Sysmon event data.
5. **Kali Linux:** Additional testing environment; integration with the monitoring workflow is not yet verified.

## Event Investigation Flow

Windows endpoint activity → Sysmon → Windows Event Logs → Splunk search and investigation.
