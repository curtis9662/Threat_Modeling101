# Windows Event Log Triage Script (Last 24 Hours)

## Overview
This PowerShell script queries the Windows `System` and `Application` event logs for the past 24 hours. It extracts events, categorizes them into standard security finding severities (Critical, High, Medium, Low) based on their native Windows Event Level, and appends a generic incident response resolution for quick triage.

## Line-by-Line Breakdown

*   **Line 1: Filter Configuration**
    ```powershell
    $Filter = @{LogName = @('System','Application'); StartTime = (Get-Date).AddDays(-1); Level = 1,2,3,4}
    ```
    Creates a hashtable to efficiently filter `Get-WinEvent`. It targets the System and Application logs, restricts the timeframe to the last 24 hours, and filters for Levels 1 (Critical), 2 (Error/High), 3 (Warning/Medium), and 4 (Information/Low).

*   **Line 2: Severity and Resolution Mapping**
    ```powershell
    $Res = @{1=@('Critical','Isolate host...'); 2=@('High','Investigate immediately...'); 3=@('Medium','Review warning logs...'); 4=@('Low','Routine informational event...')}
    ```
    Establishes a lookup table (`$Res`). The keys correspond to the Windows Event Level. The values are arrays containing the human-readable severity label (e.g., "Critical") and a recommended, inline resolution step.

*   **Line 3: Event Retrieval**
    ```powershell
    $Events = Get-WinEvent -FilterHashtable$Filter -ErrorAction SilentlyContinue
    ```
    Executes the query against the Windows Event Logs. The `-ErrorAction SilentlyContinue` flag ensures the script doesn't throw red text if a specific log is inaccessible or empty.

*   **Line 4: Output Formatting**
    ```powershell
    $Events \vert{} Select-Object TimeCreated, LogName, Id, @{N='Severity';E={$Res[$_.Level][0]}}, @{N='Finding';E={$_.Message.Split("`r`n")[0]}}, @{N='Resolution';E={$Res[$_.Level][1]}}
    ```
    Pipes the retrieved events into a formatted table. It selects native properties (`TimeCreated`, `LogName`, `Id`) and uses calculated properties to dynamically append the `Severity`, a truncated `Finding` (grabbing only the first line of the often-verbose event message to keep output clean), and the `Resolution`.

## Output Properties

When executed, the script outputs a structured object with the following columns:

| Property | Description |
| :--- | :--- |
| **TimeCreated** | Timestamp of when the event occurred. |
| **LogName** | The source log (`System` or `Application`). |
| **Id** | The specific Windows Event ID. |
| **Severity** | Mapped severity level (Critical, High, Medium, Low). |
| **Finding** | The first line of the Event Log message payload. |
| **Resolution** | Actionable next steps based on the severity level. |

## Prerequisites
*   **Execution Policy:** Must allow the execution of local scripts.
*   **Permissions:** Must be run in an **Administrator** PowerShell session to access certain system-level event logs.



## RAW .ps Script
```
$Filter = @{LogName = @('System','Application'); StartTime = (Get-Date).AddDays(-1); Level = 1,2,3,4}
$Res = @{1=@('Critical','Isolate host and inspect for hardware or kernel failures.'); 2=@('High','Investigate immediately; check dependent service statuses and error codes.'); 3=@('Medium','Review warning logs, verify configurations, and monitor for baseline drifts.'); 4=@('Low','Routine informational event; no immediate action required.')}
$Events = Get-WinEvent -FilterHashtable $Filter -ErrorAction SilentlyContinue
$Events | Select-Object TimeCreated, LogName, Id, @{N='Severity';E={$Res[$_.Level][0]}}, @{N='Finding';E={$_.Message.Split("`r`n")[0]}}, @{N='Resolution';E={$Res[$_.Level][1]}}
```
