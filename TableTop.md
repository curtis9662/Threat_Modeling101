

# **OSEE-Level TTX Execution Framework**
Executing a Tabletop Exercise (TTX) within a strict 30-minute window requires aggressive timeboxing, particularly when addressing advanced Offensive Security Exploitation Expert (OSEE) attack vectors. To maximize operational efficacy and ensure actionable takeaways, enforce the following structured flow for every session:

# **Phase Execution Breakdown**
Phase 1: Theoretical Briefing (5 Minutes)
Senior personnel (L5/L6) dissect the core exploit mechanics, architecture, and threat modeling (e.g., Heap Overflows, Return-Oriented Programming).

# **Phase 2: Active Investigation (15 Minutes)**
Tier 1–3 analysts take point, navigating the Microsoft Defender portal to actively trace attack telemetry, identify Indicators of Compromise (IoCs), and establish the operational blast radius.

# **Phase 3: Tactical Remediation (10 Minutes)**
The joint team synthesizes the findings to establish immediate containment protocols and define long-term preventative security controls.

# **📝 TTX Teaching Outline & Step-by-Step Scenarios**

Below is the detailed teaching outline for the core Top 10 IR scenarios. Use these to drive the 30-minute meetings, ensuring strict adherence to the theory, investigation, and remediation phases.

---

## **Scenario 1: Win32 Memory Corruption & ROP Chains**

* **Technical Example:** A malicious Word document triggers a Use-After-Free (UAF). The attacker uses a Return-Oriented Programming (ROP) chain to call `VirtualAlloc` and execute shellcode.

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

## **Scenario 5: Bring Your Own Vulnerable Driver (BYOVD)**

* **Technical Example:** A threat actor drops the infamous `capcom.sys` driver to blind EDR sensors in kernel space before deploying ransomware.
* **Step-by-Step GUI Navigation:**
    1. Go to **Hunting** > **Advanced hunting**.
    2. Run the following KQL query to identify anomalous driver loads:
       ```kql
       DeviceImageLoadEvents 
       | where FolderPath has_any ("temp", "downloads", "programdata") 
       | where FileName endswith ".sys"
       ```
    3. Go to **Settings** > **Endpoints** > **Indicators**. 
    4. Add the SHA-256 hash of the vulnerable driver to the block list.
* **Security Outcomes:**
    * Enable and strictly enforce the Microsoft Vulnerable Driver Blocklist via Windows Defender Application Control (WDAC).

## **Scenario 6: Advanced Credential Access (LSASS Memory)**

* **Technical Example:** Bypassing a noisy Mimikatz memory dump, the attacker uses an undocumented API to duplicate the LSASS process handle and read memory stealthily.
* **Step-by-Step GUI Navigation:**
    1. Go to **Alerts** > *Suspicious access to LSASS*.
    2. Click on the alert and view the **Story** tab to identify the initiating process.
    3. Navigate to **Settings** > **Endpoints** > **Advanced features** to verify if Tamper Protection is actively enabled.
* **Security Outcomes:**
    * Verify that Credential Guard is active across the fleet.
    * **L1:** Master the distinction between false positives (e.g., third-party AV scanners) and true positive handle duplications.

## **Scenario 7: Evasion via Direct Syscalls**

* **Technical Example:** The attacker's payload unhooks standard `ntdll.dll` functions and leverages direct syscalls to allocate memory, completely bypassing standard EDR user-mode API hooks.
* **Step-by-Step GUI Navigation:**
    1. Use **Advanced Hunting** to query for anomalies in module loads.
    2. Look for `DeviceProcessEvents` where a process performs network or file actions *without* the expected underlying DLLs loaded (using KQL joins).
    3. Use **Live Response** to pull the suspect executable from the host.
    4. **L6 Action:** Reverse engineer the pulled executable to map the syscall stubs.
* **Security Outcomes:**
    * Train analysts on the concept that an unnatural *lack* of expected telemetry (due to evasion) is a loud signal in itself.

## **Scenario 8: Reflective Injection & Process Hollowing**

* **Technical Example:** A legitimate `svchost.exe` is launched in a suspended state, its memory unmapped, and replaced with a malicious payload (Process Hollowing).

* **Step-by-Step GUI Navigation:**
    1. Go to **Alerts** > *Process hollowing detected*.
    2. In the Incident view, expand the **Process Tree**. Note the suspicious lack of command-line arguments for the hollowed `svchost.exe`.
    3. Click the device and select **Restrict app execution** to lock down the endpoint while maintaining SOC accessibility.
* **Security Outcomes:**
    * **L1:** Learn to spot anomalous parent-child process relationships (e.g., `winword.exe` spawning `svchost.exe`).
    * **L3:** Extract and push relevant IOCs to the SIEM.

## **Scenario 9: Weaponizing Logic Flaws (ALPC/RPC)**

* **Technical Example:** Using an ALPC routing bug (e.g., Print Spooler / PetitPotam style) to coerce authentication or achieve local privilege escalation.
* **Step-by-Step GUI Navigation:**
    1. Go to **Hunting** > **Advanced hunting**.
    2. Use KQL to track `DeviceNetworkEvents` targeting local loopback on RPC ports (135, 445) originating from non-system processes.
    3. Use the **Device Inventory** to identify systems with the vulnerable services actively exposed.
* **Security Outcomes:**
    * Execute targeted service disablement (e.g., disabling the Print Spooler service on Domain Controllers).
    * Update network segmentation rules to restrict RPC traffic.

## **Scenario 10: Advanced Persistence (Bootkits)**

* **Technical Example:** The attacker modifies UEFI variables to load a malicious bootloader, ensuring absolute persistence even after a complete OS reinstall (e.g., BlackLotus).

* **Step-by-Step GUI Navigation:**
    1. Go to **Alerts** and search for *Boot sector modification* or *Suspicious EFI variable modification*.
    2. Check the **Device page** > **Security assessments** to verify if Secure Boot is enabled.
    3. Select **Isolate Device**. *(Note: Bootkits often require physical intervention, so network isolation is critical immediately).*
* **Security Outcomes:**
    * Activate hardware-level incident response protocols.
    * **L5/L6:** Coordinate with IT infrastructure teams to securely flash firmware or replace compromised hardware.

---
---
# **🛡️ Advanced KQL Threat Hunting Cheat Sheet**

This reference guide provides advanced Kusto Query Language (KQL) hunts mapped directly to our core Top 10 IR scenarios. Use these queries in the Microsoft Defender **Advanced Hunting** portal to proactively sweep for indicators of advanced exploitation.

---

## **1. Win32 Memory Corruption & ROP Chains**
* **The Goal:** Detect when a vulnerable application (like an Office product) is exploited to spawn an unexpected shell or script interpreter, a common post-ROP payload behavior.

```kql
// Detect Office applications spawning command shells or script interpreters
DeviceProcessEvents
| where InitiatingProcessFileName in~ ("winword.exe", "excel.exe", "powerpnt.exe", "msaccess.exe")
| where FileName in~ ("cmd.exe", "powershell.exe", "pwsh.exe", "rundll32.exe", "wscript.exe", "cscript.exe")
| project Timestamp, DeviceName, InitiatingProcessFileName, FileName, ProcessCommandLine, InitiatingProcessCommandLine
```

## **2. Exploit Mitigation Bypasses (CFG/ASLR)**
* **The Goal:** Surface events where Windows Exploit Guard successfully caught an attempt, or where an application repeatedly crashed (potentially indicating a failed ASLR bypass or ROP chain).

```kql
// Hunt for Exploit Guard violations and repeated application crashes (WER)
DeviceEvents
| where ActionType startswith "ExploitGuard" or ActionType == "AppCrash"
| summarize CrashCount = count() by DeviceName, FileName, ActionType, Timestamp
| where CrashCount > 2 // Filter out normal single crashes
| sort by CrashCount desc
```

## **3. Sandbox & Browser Escapes**
* **The Goal:** Identify processes that manage to break out of a Low Integrity or AppContainer environment to spawn a Medium, High, or System Integrity process.

```kql
// Detect Integrity Level escalation within a process tree
DeviceProcessEvents
| where InitiatingProcessIntegrityLevel in ("Low", "AppContainer")
| where ProcessIntegrityLevel in ("High", "System")
| project Timestamp, DeviceName, InitiatingProcessFileName, InitiatingProcessIntegrityLevel, FileName, ProcessIntegrityLevel, ProcessCommandLine
```

## **4. Windows Kernel Exploitation (Pool UAF)**
* **The Goal:** Find standard user processes that suddenly execute with `NT AUTHORITY\SYSTEM` privileges without being spawned by a legitimate system service (indicative of token stealing in the kernel).

```kql
// Hunt for anomalous SYSTEM privilege execution
DeviceProcessEvents
| where AccountName == "SYSTEM"
| where InitiatingProcessAccountName != "SYSTEM"
// Exclude normal systemic behavior (adjust based on your environment)
| where InitiatingProcessFileName !in~ ("services.exe", "svchost.exe", "smss.exe", "wininit.exe")
| project Timestamp, DeviceName, InitiatingProcessFileName, InitiatingProcessAccountName, FileName, AccountName, ProcessCommandLine
```

## **5. Bring Your Own Vulnerable Driver (BYOVD)**
* **The Goal:** Catch threat actors dropping and loading kernel drivers (`.
