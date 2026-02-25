# **OSEE-Level TTX Execution Framework**
Executing a Tabletop Exercise (TTX) within a strict 30-minute window requires aggressive timeboxing, particularly when addressing advanced Offensive Security Exploitation Expert (OSEE) attack vectors. To maximize operational efficacy and ensure actionable takeaways, enforce the following structured flow for every session:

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

## **Scenario 1: Win32 Memory Corruption & ROP Chains**

* **Technical Example:** A malicious Word document triggers a Use-After-Free (UAF). (A Use-After-Free (UAF) vulnerability is a critical memory safety issue that occurs when an application continues to use a pointer (a reference to a memory location) after that memory has been freed or deallocated. This is a form of dangling pointer bug, often found in languages with manual memory management like C or C++, which can be exploited to corrupt data, crash programs, or execute arbitrary malicious code) The attacker uses a Return-Oriented Programming (ROP) chain to call `VirtualAlloc` and execute shellcode.

* **Step-by-Step GUI Navigation:**
    1. Go to **Incidents & alerts** > **Alerts**.
    2. Search for the alert: *Suspicious memory allocation* or *Exploit mitigation bypassed*.
    3. Click the alert to open the details pane, then click **View in timeline** to locate the exact offset where `winword.exe` exhibited anomalous behavior.
    4. Click the ellipsis (**...**) next to the device name and select **Initiate Live Response session**.
    5. **L5/L6 Action:** Run `getfile` on the suspicious document or dump the process memory for analysis.
* **Security Outcomes:**
    * **L1:** Successfully isolate the compromised endpoint.
    * **L3:** Update Attack Surface Reduction (ASR) rules to explicitly block Office applications from creating child processes.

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
