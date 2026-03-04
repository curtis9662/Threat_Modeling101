# **OSEE-Level TTX Execution Framework**
Executing a Tabletop Exercise (TTX) within a strict 30-minute window requires aggressive timeboxing, particularly when addressing advanced Offensive Security Exploitation Expert (OSEE) attack vectors. To maximize operational efficacy and ensure actionable takeaways, enforce the following structured flow for every session:

# 🛡️ 🔵 Team Tabletop Exercises (TTX)

## 💎 Value Add in High-Security Organizations

> **In a progressive, high-security organization, Blue Team Tabletop Exercises (TTX) are critical for validating the effectiveness of incident response playbooks against sophisticated threats in a low-risk environment.** By fostering cross-functional collaboration, these exercises actively expose communication gaps and procedural blind spots *before* a real crisis strikes. Ultimately, this proactive approach transforms security operations from a reactive defense into a resilient, continuously adapting business enabler.

---

## 🚀 TTX Best Practices

- [x] 🎯 **Define measurable objectives:** Establish clear goals aligned with your organization's specific threat landscape to ensure relevant outcomes.
- [x] 🤝 **Engage cross-functional teams:** Involve stakeholders beyond IT, including legal, human resources, public relations, and executive leadership.
- [x] 🎭 **Craft realistic scenarios:** Base the simulation on actual, intelligence-driven threats rather than improbable worst-case scenarios.
- [x] 🎙️ **Utilize an expert facilitator:** Assign a neutral leader to drive the narrative, manage pacing, and inject dynamic variables.
- [x] 🔥 **Prioritize the "hot wash":** Conduct a post-exercise debrief immediately to capture fresh insights and assign clear accountability for remediation.

# **Phase Execution Breakdown**
Phase 1: Theoretical Briefing (5 Minutes)
Senior personnel (L5/L6) dissect the core exploit mechanics, architecture, and threat modeling (e.g., Heap Overflows, Return-Oriented Programming).

# **Phase 2: Active Investigation (15 Minutes)**
Tier 1–3 analysts take point, navigating the Microsoft Defender portal to actively trace attack telemetry, identify Indicators of Compromise (IoCs), and establish the operational blast radius.

# **Phase 3: Tactical Remediation (10 Minutes)**
The joint team synthesizes the findings to establish immediate containment protocols and define long-term preventative security controls.
---

BiWeekly Matrix

| Session | EXP-401 IR Theme                              | Defender (https://security.microsoft.com) Focus | Target Audience Focus         |
|---------|-----------------------------------------------|----------------------------------------------------------------------------------------|-------------------------------|
| Week 1  | Intro to Exploit Telemetry & Platform Setup   | Incident Graph, Timelines, & KQL Basics                                                | All: Baseline setting         |
| Week 3  | Win32 Memory Corruption & ROP Chains          | Memory allocation alerts, Live Response                                                | L1-L2: Triage & Isolation     |
| Week 5  | Exploit Mitigation Bypasses (CFG/ASLR)        | Exploit Guard alerts, ASR Rules                                                        | L3-L4: Rule tuning            |
| Week 7  | Sandbox & Browser Escapes                     | Child process anomalies, Integrity levels                                              | L2-L4: Timeline correlation   |
| Week 9  | Windows Kernel Exploitation (Pool UAF)        | Privilege escalation alerts, Token theft                                               | L5-L6: Deep telemetry         |
| Week 11 | Weaponizing Logic Flaws (ALPC/RPC)            | Network/RPC telemetry, Advanced Hunting                                                | L4-L6: KQL threat hunting     |
| Week 13 | Bring Your Own Vulnerable Driver (BYOVD)      | Driver loads, WDAC, Indicator blocking                                                 | L3-L5: Remediation/Blocking   |
| Week 15 | Advanced Credential Access (Memory Tampering) | LSASS access alerts, Credential Guard                                                  | L1-L3: Fast containment       |
| Week 17 | Evasion via Direct Syscalls                   | API hooking bypasses, Unbacked memory                                                  | L5-L6: Reverse engineering    |
| Week 19 | Reflective Injection & Process Hollowing      | Memory modification alerts, Process Trees                                              | L2-L4: Payload discovery      |
| Week 21 | Advanced Persistence (Bootkits/Rootkits)      | UEFI/Boot sector alerts, Host re-imaging                                               | L3-L5: Eradication strategies |
| Week 23 | Capstone: Full Exploit Chain to Ring 0        | End-to-end Incident Management                                                         | All: Full incident lifecycle  |


# **📝 TTX Teaching Outline & Step-by-Step Scenarios**

Below is the detailed teaching outline for the core Top 10 IR scenarios. Use these to drive the 30-minute meetings, ensuring strict adherence to the theory, investigation, and remediation phases.

---

## **Scenario 1: BEC PDF Phishing & O365 Credential Extraction**

* **Technical Example:** A socially engineered email from a compromised business associate (Business Email Compromise) contains a malicious PDF attachment. The user opens the PDF and clicks an embedded `HTTPS://` link. (Embedded malicious links in PDFs are frequently used to bypass initial Secure Email Gateway (SEG) filters, as the payload is not attached directly to the email but hosted externally). The link redirects the user through a traffic distribution system to a `.ru` Command and Control (C2C) server, dropping a payload that installs a keylogger and a credential extractor. (An infostealer/credential extractor uses techniques like API hooking, token theft, or reading process memory to scrape authentication tokens and plaintext passwords directly from desktop applications like Microsoft Outlook and other O365 apps). 


* **Step-by-Step GUI Navigation:**
    1. Go to **Email & collaboration** > **Explorer** (Threat Explorer).
    2. Search for the compromised sender's email address or the malicious PDF hash to trace the delivery blast radius across the tenant.
    3. Navigate to **Incidents & alerts** > **Alerts**. Search for the alert: *Suspicious connection to known malicious IP/Domain* or *Credential theft activity*.
    4. Click the alert to open the details pane, then click **View in timeline** to trace the exact offset where the PDF reader or browser process made an outbound connection to the `.ru` domain and dropped an unrecognized executable.
    5. Click the ellipsis (**...**) next to the device name and select **Initiate Live Response session**.

* **L5/L6 Action:** Run `getfile` on the dropped infostealer binary for static/dynamic analysis to extract additional C2C network indicators.

* **Security Outcomes:**
    * **L1:** Successfully isolate the compromised endpoint. Immediately trigger a password reset and revoke all active O365 session tokens in Microsoft Entra ID (Azure AD).
    * **L3:** Update Tenant Allow/Block Lists (TABL) to explicitly block the `.ru` domain/IPs and tune Microsoft Defender for Office 365 *Safe Links* policies to enforce stricter time-of-click verification.

### **Hunt: Proactive Sweep for Malicious .ru C2C Connections**

* **The Goal:** Identify any endpoint across the tenant that successfully resolved or initiated a TCP/UDP connection to the threat actor's `.ru` infrastructure, indicating a user clicked the PDF link and the payload executed.


```kql
// Define the specific malicious domain or TLD identified in your L5/L6 analysis
let MaliciousDomain = ".ru"; // Replace with the specific IOC, e.g., "evil-c2c-auth.ru"

// 1. Hunt for successful network connections to the domain
let NetworkConnections = DeviceNetworkEvents
| where RemoteUrl endswith MaliciousDomain or RemoteUrl contains MaliciousDomain
| where ActionType == "ConnectionSuccess"
| project ConnectionTime = Timestamp, DeviceId, DeviceName, InitiatingProcessAccountName, InitiatingProcessFileName, RemoteUrl, RemoteIP, RemotePort;

// 2. Cross-reference with processes making the connection to spot the dropped infostealer
let DroppedPayloads = DeviceProcessEvents
| project ProcessTime = Timestamp, DeviceId, FileName, FolderPath, ProcessCommandLine, SHA256;

// Join the tables to tie the network connection directly to the executing process
NetworkConnections
| join kind=inner (DroppedPayloads) on DeviceId
// Ensure the process execution happened around the same time as the network connection (within a 5-minute window)
| where ProcessTime between ((ConnectionTime - 5m) .. (ConnectionTime + 5m))
| project ConnectionTime, DeviceName, InitiatingProcessAccountName, RemoteUrl, RemoteIP, RemotePort, InitiatingProcessFileName, FolderPath, SHA256
| sort by ConnectionTime desc
```

---
## **Scenario 2: Exploit Mitigation Bypasses (CFG/ASLR)**

* **Technical Example:** A zero-day exploit bypasses Control Flow Guard (CFG) by overwriting an unguarded function pointer within a vulnerable third-party application.
* **Step-by-Step GUI Navigation:**
    1. Go to **Hunting** > **Advanced hunting**.
    2. Query `DeviceEvents` where `ActionType` contains "ExploitGuard".
    3. Identify the targeted executable in the results.
    4. Navigate to **Settings** > **Endpoints** > **Rules** > **Attack surface reduction rules**.
    5. Audit the current exploit protection configurations applied to the vulnerable binary.
* **Security Outcomes:**
    * Apply strict Application Security (AppSec) profiles to the vulnerable software.
    * **L6:** Document the specific bypass technique for internal threat intel integration.

## **Scenario 3: Sandbox & Browser Escapes**

* **Technical Example:** An attacker exploits a renderer bug in Microsoft Edge (AppContainer) and chains it with an ALPC bug to spawn a high-integrity `cmd.exe` outside the browser sandbox.
* **Step-by-Step GUI Navigation:**
    1. Navigate to **Incidents & alerts** > **Incidents**.
    2. Open the **Incident graph** and click the specific `cmd.exe` node.
    3. Review the **Process Details** pane on the right. Compare the Integrity Level of the parent (Low/AppContainer) to the child process (Medium/High).
    4. Go to the **Action center** to review any automated remediation steps executed by Defender.
* **Security Outcomes:**
    * Reinforce the importance of identifying Integrity Level shifts to L1/L2 analysts.
    * Trigger emergency browser patching workflows across the fleet.

## **Scenario 4: Windows Kernel Exploitation**

* **Technical Example:** An attacker exploits a vulnerable IOCTL in a legitimate software driver to trigger a Non-Paged Pool overflow, ultimately stealing the SYSTEM token.
* **Step-by-Step GUI Navigation:**
    1. Go to **Alerts** and search for *System privileges escalation*.
    2. Open the **Device page** > **Timeline**.
    3. Filter by `DeviceProcessEvents` and search for sudden context shifts from standard user accounts executing `cmd.exe` as `NT AUTHORITY\SYSTEM`.
    4. Navigate to **Vulnerabilities** > **Inventories** to verify if the specific software/driver is flagged in your environment.
* **Security Outcomes:**
    * Execute immediate host isolation.
    * **L4:** Initiate a proactive threat hunt for other endpoints running the identified vulnerable driver versions.

## **5. Bring Your Own Vulnerable Driver (BYOVD)**
* **The Goal:** Catch threat actors dropping and loading kernel drivers (`.sys` files) from user-writable directories to blind EDR or map physical memory.

```kql
// Detect driver loading from suspicious/user-writable paths
DeviceImageLoadEvents
| where FileName endswith ".sys"
| where FolderPath has_any ("\\Temp\\", "\\Users\\", "\\ProgramData\\", "\\Downloads\\")
// Filter out legitimate Microsoft drivers if needed
| where Issuer !has "Microsoft Corporation"
| project Timestamp, DeviceName, FileName, FolderPath, SHA256, Issuer
```

## **6. Advanced Credential Access (LSASS Memory)**
* **The Goal:** Identify non-standard processes obtaining a handle to `lsass.exe`. Advanced attackers avoid Mimikatz and instead use indirect API calls or handle duplication.

```kql
// Hunt for unusual processes accessing LSASS
DeviceEvents
| where ActionType == "OpenProcessApiCall"
| where FileName =~ "lsass.exe"
// Baseline this against your environment's legitimate tools (e.g., AV, management agents)
| where InitiatingProcessFileName !in~ ("svchost.exe", "csrss.exe", "wininit.exe", "msmpeng.exe", "taskmgr.exe")
| project Timestamp, DeviceName, InitiatingProcessFileName, InitiatingProcessCommandLine, FileName, AccessMask
```

## **7. Evasion via Direct Syscalls**
* **The Goal:** Detect processes making network connections without having the standard networking DLLs (`ws2_32.dll`, `wininet.dll`) mapped into their memory, as direct syscalls often bypass user-mode API hooking.

```kql
// Detect network connections lacking underlying networking modules
let NetworkProcs = DeviceNetworkEvents
| where isnotempty(InitiatingProcessId)
| distinct DeviceId, InitiatingProcessId;
DeviceImageLoadEvents
| where DeviceId in (NetworkProcs) and InitiatingProcessId in (NetworkProcs)
| summarize LoadedModules = make_set(FileName) by DeviceId, InitiatingProcessId, InitiatingProcessFileName
| where LoadedModules !has "ws2_32.dll" and LoadedModules !has "wininet.dll"
// Exclude known raw-socket tools or false positives
| where InitiatingProcessFileName !in~ ("ping.exe", "tracert.exe")
```

## **8. Reflective Injection & Process Hollowing**
* **The Goal:** Find hollowed processes that typically launch without command-line arguments (e.g., just `svchost.exe`) from unusual parents, or exhibit cross-process memory allocation.

```kql
// Hunt for suspicious svchost.exe execution (often used for hollowing)
DeviceProcessEvents
| where FileName =~ "svchost.exe"
| where isempty(ProcessCommandLine) or ProcessCommandLine == "svchost.exe"
| where InitiatingProcessFileName !in~ ("services.exe", "rpcnet.exe")
| project Timestamp, DeviceName, InitiatingProcessFileName, FileName, ProcessCommandLine
```

## **9. Weaponizing Logic Flaws (ALPC/RPC)**
* **The Goal:** Detect processes making local RPC connections (often used in coercion or local privilege escalation chains like PetitPotam) that aren't expected to do so.

```kql
// Detect local loopback RPC connections from non-system processes
DeviceNetworkEvents
| where LocalIP == RemoteIP or RemoteIP == "127.0.0.1" or RemoteIP == "::1"
| where RemotePort in (135, 445)
| where InitiatingProcessAccountName != "SYSTEM"
| project Timestamp, DeviceName, InitiatingProcessFileName, InitiatingProcessAccountName, RemoteIP, RemotePort
```

## **10. Advanced Persistence (Bootkits/Rootkits)**
* **The Goal:** Look for tampering with the Boot Configuration Data (BCD) or attempts to modify EFI variables, which are critical precursors to bootkit installation.

```kql
// Hunt for Boot Configuration Data (BCD) tampering
DeviceProcessEvents
| where FileName =~ "bcdedit.exe"
| where ProcessCommandLine has_any ("set", "deletevalue", "import", "/safeboot")
| project Timestamp, DeviceName, InitiatingProcessFileName, FileName, ProcessCommandLine
```
