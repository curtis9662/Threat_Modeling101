# Advanced Hunting KQL Scripts: NGINX & OS Inventory

| Objective | Description | Advanced Hunting Query (KQL) |
| :--- | :--- | :--- |
| **View NGINX Instances (Devices)** | Identifies devices that have NGINX installed by querying the Threat and Vulnerability Management (TVM) software inventory. | `DeviceTvmSoftwareInventory`<br>`\| where SoftwareName contains "nginx"`<br>`\| distinct DeviceName, OSPlatform, SoftwareName, SoftwareVersion`<br>`\| order by DeviceName asc` |
| **Log Analytics for NGINX** | Retrieves process execution logs, account context, and command lines for NGINX executables to monitor behavior and activity. | `DeviceProcessEvents`<br>`\| where FileName in~ ("nginx", "nginx.exe")`<br>`\| project Timestamp, DeviceName, AccountName, ActionType, FileName, ProcessCommandLine, FolderPath`<br>`\| order by Timestamp desc `<br>`\| take 100` |
| **NGINX Network Connections** | Views active network connections initiated by NGINX processes (useful for checking bind ports or external communications). | `DeviceNetworkEvents`<br>`\| where InitiatingProcessFileName in~ ("nginx", "nginx.exe")`<br>`\| project Timestamp, DeviceName, LocalIP, LocalPort, RemoteIP, RemotePort, ActionType`<br>`\| order by Timestamp desc `<br>`\| take 100` |
| **All OS in Environment** | Summarizes the entire device inventory by Operating System platform and counts the number of unique devices per OS. | `DeviceInfo`<br>`\| summarize DeviceCount = dcount(DeviceId) by OSPlatform, OSVersion, OSBuild`<br>`\| order by DeviceCount desc` |

> **Note on formatting:** The `\|` character is escaped in the table so it renders properly on GitHub without breaking the Markdown table structure. When copying the code directly into the Advanced Hunting portal, remove the `\` before the pipes or simply copy the text from the rendered GitHub page.
>
```
Curtis, Sr Sec Arch 2026
```
# Microsoft Defender XDR - Advanced Hunting Scripts

## Infrastructure & OS Discovery Analytics

The following table contains out-of-the-box (OOTB) Kusto Query Language (KQL) scripts designed for `security.microsoft.com`. These scripts will help you discover active instances, analyze log generation for existing infrastructure, and map all Operating Systems in your environment.

| Query Purpose | Description | KQL Script |
| ------------- | ----------- | ---------- |
| **1. Complete Device & OS Inventory** | Discovers all distinct instances (devices) in the environment, returning the most recent state, OS, and onboarding status. | `DeviceInfo`<br>`\| summarize arg_max(Timestamp, *) by DeviceId`<br>`\| project DeviceName, OSPlatform, OSVersion, MachineGroup, OnboardingStatus`<br>`\| order by OSPlatform asc` |
| **2. Log Analytics (Existing Infrastructure)** | Evaluates telemetry volume across all `Device*` tables to understand log analytics generation per device and OS over the last 24 hours. Useful for health checks and ingestion mapping. | `union withsource=TableName Device*`<br>`\| where Timestamp > ago(1d)`<br>`\| summarize LogCount = count() by TableName, DeviceId`<br>`\| join kind=inner (`<br>&nbsp;&nbsp;&nbsp;&nbsp;`DeviceInfo `<br>&nbsp;&nbsp;&nbsp;&nbsp;`\| summarize arg_max(Timestamp, *) by DeviceId `<br>&nbsp;&nbsp;&nbsp;&nbsp;`\| project DeviceId, DeviceName, OSPlatform`<br>`) on DeviceId`<br>`\| summarize TotalLogs = sum(LogCount) by DeviceName, OSPlatform, TableName`<br>`\| order by TotalLogs desc` |
| **3. OS Distribution Summary** | Aggregates all discovered devices to provide a high-level summary count of all Operating Systems and architectures currently running. | `DeviceInfo`<br>`\| where isnotempty(OSPlatform)`<br>`\| summarize arg_max(Timestamp, *) by DeviceId`<br>`\| summarize InstanceCount = count() by OSPlatform, OSArchitecture, OSVersion`<br>`\| order by InstanceCount desc` |
| **4. Network Infrastructure Mapping** | Discovers active network configurations (IPs, MACs, Adapters) tied to discovered devices to map the local infrastructure. | `DeviceNetworkInfo`<br>`\| summarize arg_max(Timestamp, *) by DeviceId`<br>`\| mv-expand IPAddresses`<br>`\| extend IPAddress = tostring(IPAddresses.IPAddress)`<br>`\| project DeviceName, OSPlatform, NetworkAdapterType, MacAddress, IPAddress`<br>`\| where isnotempty(IPAddress)` |

> **Note on Markdown Formatting:** The pipes (`|`) inside the KQL scripts are escaped (`\|`) and line breaks are handled via `<br>` tags to ensure the table renders flawlessly in GitHub Flavored Markdown (GFM). When copying the code directly into the Advanced Hunting portal, remove the backslashes before the pipes.
