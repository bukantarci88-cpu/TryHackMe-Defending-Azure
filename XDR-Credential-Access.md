# Defending Azure: XDR: Credential Access

### Task 1 - Introduction

Threat actors need credentials to gain unauthorised access to systems, elevate privileges, and move laterally within the environment while appearing as legitimate users.

### Task 2 - What is Credential Access

Credential access is a critical tactic in the attack kill chain, where threat actors can steal legitimate credentials such as usernames, passwords, tokens, or cryptographic keys to gain unauthorised access to systems, networks, or applications. This technique allows attackers to impersonate users, escalate privileges, move laterally, and maintain persistence across the network. Common methods include brute-force attacks, keylogging, credential dumping from memory, or exploiting a misconfigured authentication service. Because attackers appear as legitimate users, credential access is highly effective and dangerous.

These are possible outcomes. The sequence depends on the permissions and systems the account can reach.

- **Privilege escalation.** An account with broader permissions can give an intruder access to administrative functions.
- **Lateral movement.** An account that works on more than one system can expose other devices or services.
- **Persistence.** Unauthorised accounts or changes to existing access can let an intruder return later.

Common credential access techniques:

- **Brute force**: This is when an attacker systematically tries different password combinations to guess valid credentials, trying thousands of possible passwords on a login form until one works to gain unauthorised access.
- **Credential dumping**: This is the process of extracting credentials (usernames, hashes, passwords) from system memory, databases, or files, using tools like Mimikatz or ProcDump to read password hashes from LSASS on a Windows system to gain unauthorised access to the system.
- **Man-in-the-middle (MitM)**: This is when a threat actor intercepts and potentially alters communications between two parties, such as intercepting traffic on an unsecured Wi-Fi network, capturing login credentials.
- **Stealing web session cookies**: This is when an attacker captures authentication cookies that keep a user logged in to web applications. A threat actor can steal a session cookie from the browser and use it to impersonate the user without needing a password.
- **Input capture**: This is when attackers capture user input such as keystrokes, screen content, or clipboard data. For example, keyloggers record everything typed by the user, including passwords and chat messages, stealing login information or sensitive details.
- **Unsecured credentials**: Poorly protected credentials, such as plaintext passwords, weak encryption, or credentials stored in insecure locations, are easy targets for malicious actors to retrieve either through direct theft or malware exploitation.

**Answer the questions below**

> After a successful credential access tactic, can attackers blend in with legitimate users?
> 

Yea

> What is the process of extracting credentials from system memory called?
> 

Credential Dumping

> Credential access can lead to privilege escalation, lateral movement, and?
> 

Persistence

### Task 3 - Technique - Brute Force

A brute force attack is a technique in which attackers use automated tools to systematically guess passwords, encryption keys, or login credentials through trial and error, trying every possible combination until access is gained. However, as password complexity increases, the time required to crack them increases exponentially, making strong authentication and security controls effective in mitigating brute force attacks.

A brute force attack technique involves the following methods that attackers can use to gain unauthorised access to an organisation's network:

- **Credential stuffing**: This is when attackers use stolen username and password pairs from previous data breaches to fraudulently access user accounts. Exploiting password reuse, attackers automate login attempts across multiple platforms, systematically trying the compromised credentials to find a match. If a match is found, they gain unauthorised access.
- **Password spraying**: This is a type of brute force attack in which attackers attempt to access various accounts using a single common password instead of targeting a single account with various password guesses, potentially helping them evade account lockouts while exploiting weak or default credentials across applications. A threat actor can try simple passwords like “**Password123**” or “**Company@123**” on different usernames to gain unauthorised access without triggering security controls.
- **Password cracking**: This is an attack method where threat actors attempt to retrieve passwords from stored hashes or encrypted data to gain unauthorised access. Using specialised password-cracking tools and automated techniques, attackers may recover passwords in a hashed or encrypted format, exploit vulnerabilities, and leverage AI to accelerate cracking speed.
    
    As a security administrator, here are some indicators of **brute force** attacks to watch out for on Defender XDR:
    
    - Repeated failed login attempts from the same IP or user
    - Multiple account lockouts in a short time frame
    - Logins from unusual locations or devices
    - Unusual authentication traffic patterns
    
    **Answer the questions below**
    
    > What factor increases the time required to crack a password exponentially?
    > 
    
    password complexity
    
    > What should be implemented to mitigate automated multiple login attempts?
    > 
    
    account lockout policies
    

### Task 4 - Technique - Credential Dumping

Credential dumping is a cyber attack technique in which threat actors extract usernames, passwords, hashes, or authentication tokens from system memory, databases, or registry files stored insecurely or temporarily to gain unauthorised access. Unlike brute force attacks, credential dumping retrieves valid credentials directly from compromised systems, allowing attackers to impersonate users, escalate privileges, and move laterally. This method is often a gateway to more advanced attacks, such as Pass-the-Hash (PtH) and Pass-the-Ticket (PtT).

Here are some common credential dumping techniques threat actors often use:

- **LSASS memory dumping**: Involves attackers extracting credentials from the Local Security Authority Subsystem Service (LSASS) using tools like Mimikatz or ProcDump.
- **NTDS dumping**: This is when threat actors compromise the Active Directory domain controllers by extracting credentials from the NTDS.dit database.
- **LSA secrets dumping**: This involves extracting service account passwords and auto-login credentials using Mimikatz or secretsdump.py.
- **DCSync attack**: Simulating a replication request to extract user password hashes from a Domain Controller using Mimikatz (lsadump::dcsync).

**Mitigating Credential Dumping Techniques**

Mitigating credential dumping requires a multi-layered approach to prevent attackers from extracting authentication credentials and escalating their access. Microsoft Defender XDR mitigates credential dumping by detecting, preventing, and responding to suspicious activities that target stored credentials.

- **Protect LSASS memory**: Ensure Credential Guard is implemented to protect LSASS memory from unauthorised access using Microsoft Defender XDR and EDR tools.
- **Implement least privileges**: Apply least privilege policies to limit administrative privileges and reduce the exposure of sensitive accounts.
- **Harden active directory authentication**: Restrict NTLM and limit access to NTDS.dit and LSA secrets.
- **Logging & monitoring**: Ensure audit authentication events are logged and monitored, PowerShell usage is tracked, and suspicious privilege escalation is investigated.
- **Implement multi-factor authentication (MFA)**: To prevent the use of dumped credentials.

**Answer the questions below**

> As security admins, what control can be implemented to prevent the use of dumped credentials?
> 

Multi-Factor Authentication

> What database do attackers target during NTDS dumping?
> 

NTDS.dit

### Task 5 - Lab Instructions

Joined the Lab

### Task 6 - Lab - Detect and Investigate Using Defender XDR

Used **Show navigation → Investigation & response → Incidents & alerts → Incidents**. Choose the menu text. The pin changes your favourites. Keep the default priority filter and let the graph finish loading if a count briefly reads zero or an entity appears as Unknown.

1. Select **Cases** and change the **Last update time** filter to **6 Months**.
2. Open the case **Multi-stage incident involving Privilege escalation & Credential access on one endpoint** (Case ID 5).
3. On the attack graph, select **Expand attack graph to full screen**. If Defender shows a short tour, select **Next** through the tour, then select **Done**.

![Cases list in Microsoft Defender with the Last update time filter set to 6 Months and the three lab cases. Account names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-8bf9151b-24a4-4636-ab96-8124dd4ccc58.png)

The graph shows the device, the user accounts, the IP address and the processes involved. The list of alerts shows what Defender detected and when. This case tells a longer story. The attacker first gained higher privileges on the device, and then went after credentials. You will focus on the credential access step.

**Open the alert**

1. Scroll towards the bottom of the alert list. Select **An active 'DumpLsass' hacktool in a command line was prevented from executing**.
2. Wait for the alert details to load. If the right pane is closed, select **Expand the side pane view** using the arrow at the top right. Then select **Open alert page**.

*After selection, compare the category on the left with the loaded details on the right.*

![The list of alerts next to the process tree of the DumpLsass alert, with its category, technique and Blocked status. Names and key commands are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-e7fad0c2-10fa-41a6-a3bf-99b746da23bc.png)

- **Process tree:** which process started which, and the exact commands they ran
- **Alert timeline:** the key events in time order
- **Alert details:** the category, the MITRE ATT&CK technique and the detection status
- **Evidence:** each item Defender examined, and its verdict

![Alert page for the DumpLsass alert: Process tree and Alert timeline tabs on the left, alert details on the right. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-b3619ccc-6a2a-4c10-b359-9668c0d579d7.png)

**Follow the attacker's steps**

In the **Process tree**, select **Expand all** and read the commands from top to bottom. If you see **Collapse all**, the tree is already expanded. The attacker worked from a Command Prompt window. Look for two steps:

1. A command that searches for the LSASS process. The attacker needs its process ID (PID) to target it. For the first question, enter the command name without its arguments.
2. A command that uses `rundll32.exe`, a legitimate Windows program, to load a Windows DLL and copy the memory of that process into a dump file.

**Earlier search.** Scroll down the expanded tree to the search process. Read its **Command line**. Use only the command name for the first question.

![Earlier search row with its Command line field. The command, identifiers and other values are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-3d925379-e52f-42d7-992a-dfa6de16b452.jpg)

**Prevention event.** Continue down to the event where Defender intervened. Read **Process command line** for the two filenames. The attacker attempted to use a built-in Windows tool, and Defender stopped the command. The alert does not establish that a dump file was created.

![Process command line in the prevention event. All values are covered.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-4b1ea989-30a6-460f-abc1-79466a84bd5f.jpg)

**Decide on a response**

A blocked command still matters. Someone was already on the device with enough access to try it. From the device's menu, a security team could:

- Isolate the device from the network
- Run an antivirus scan
- Collect an investigation package
- Restrict app execution
- Select **Initiate Live Response Session**

**Answer the questions below**

> Which Windows command did the attacker run to search for the LSASS process?
> 

tasklist

> Which Windows DLL was abused in the blocked command? Include the file extension.
> 

comsvcs.dll

> What is the name of the dump file the attacker tried to create? Include the file extension.
> 

wermgr-report.dmp

### Task 7 - XDR: Prevent, Detect, and Mitigate Credential Access Attacks

Microsoft Defender XDR uses a multi-layered defence approach against credential access attacks. It prevents credential theft, detects malicious activity, and enables swift, automated response across every stage of the attack chain by correlating attack signals across Defender for Endpoint, Identity, Office 365, and Cloud Apps to effectively mitigate malicious activities through features like automated investigation and response, and automatic attack disruption.

**Detection**

Go to **Setup & configuration > Settings > Microsoft Defender > Email notifications** and select **Cases**.

If you see **No case notification rules found**, you are in the right place. This lab can have an empty list. In a configured tenant, a rule might notify the team about high and medium severity cases. You can continue without creating a rule.

- Use Advanced hunting to detect attacks and malicious events across your environment.
    - Navigate to `Investigation & response > Hunting > Advanced hunting`
    - If a welcome prompt appears, select **Not now**. Open the **Schema** menu and select **Queries**. If you already see **Queries**, continue there.
    - Expand **Community queries** if needed, then open the **Microsoft 365 Defender** folder.
    - Click the **Credential Access** dropdown to see the different query templates available to find credential access tactics-related activities

*This earlier view shows a selected template. The number of templates and the time range can vary. The four examples below are separate exercises. Start each in a new query tab.*

![Microsoft Defender XDR Advanced hunting query interface](https://cdn-images.tryhackme.com/user-uploads/6601e243753b8d484668851e/room-content/6601e243753b8d484668851e-1749670681223.png)

To try the examples below, select **Create new > Query in editor**. Paste one example at a time, check the time range and select **Run query**. A new tab may start at **Last 24 hours**. An empty result only covers that window. A matching command line shows what a process tried to do. Check the alert for the outcome.

**Detect Credential Dumping via Suspicious Modules**

```
DeviceImageLoadEvents
| where InitiatingProcessFileName in~ ("mimikatz.exe", "procdump.exe")
| where FileName in~ ("dbgcore.dll", "dbghelp.dll")
```

**Look for possible LSASS access in process command lines**

```
DeviceProcessEvents
| where FileName in~ ("procdump.exe", "mimikatz.exe", "taskmgr.exe")
| where ProcessCommandLine contains "lsass"
```

**Copies of SAM/SECURITY/NTDS Files**

```
DeviceFileEvents
| where FileName in~ ("SAM", "SECURITY", "SYSTEM", "ntds.dit")
| where not(FolderPath has_any ("\\Windows\\System32\\config", "\\Windows\\NTDS"))
| where ActionType in ("FileCreated", "FileRenamed")
```

**PowerShell Commands Related to Credential Dumping**

```
DeviceProcessEvents
| where FileName =~ "powershell.exe"
| where ProcessCommandLine has_any ("Get-Credential", "Invoke-Mimikatz", "DumpCreds", "lsass")
| project Timestamp, DeviceName, ProcessCommandLine, InitiatingProcessAccountName
```

- Defender for Identity will automatically trigger alerts for activities such as:
    - Unusual authentication attempts
    - Suspicious Kerberos ticket requests (Golden Ticket)
    - DCSync attempts

**Prevention**

- Ensure the following Microsoft Defender for Endpoint attack surface reduction (ASR) Rules are in block mode to prevent malicious scripts from running.
    - **Block credential stealing from the Windows local security authority subsystem (lsass.exe)**: To prevent untrusted processes from accessing LSASS memory.
    - **Block executable content from email client and webmail**: To prevent delivery of initial payloads that often include credential dumping tools.
    - **Block process creations originating from PSExec and WMI commands**: To disrupt remote execution used in lateral movement with stolen credentials.
    - **Use advanced protection against ransomware**: This will add memory protection and behaviour-based defences that help detect credential abuse techniques.
    - **Block all Office applications from creating child processes**: To prevent attackers from launching credential-stealing tools via Office macros.

An attack surface reduction (ASR) policy can be created by navigating to `Endpoint security > Configuration management > Endpoint security policies > Create new Policy > Windows 10, Windows 11, and Windows Server > Attack Surface Reduction Rules`.

*Earlier administrator example. The Endpoints area shown here corresponds to Endpoint security. No policy change is required in the lab.*

![Create a new policy panel on the Endpoint Security Policies page, with Attack Surface Reduction Rules highlighted in the template list](https://cdn-images.tryhackme.com/user-uploads/6601e243753b8d484668851e/room-content/6601e243753b8d484668851e-1749674775326.png)

- Configure [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure?tabs=intune) to isolate LSASS from attackers and prevent dumping of credentials from memory.
- Ensure Microsoft Entra ID security is configured with the following to prevent suspicious credential access activities.
    - Entra ID already ensures complex passwords; however, in a hybrid environment, ensure you enforce a strong password policy, which increases the time it takes to crack the passwords exponentially.
    - Ensure multi-factor authentication (MFA) is enforced so that all users have to add an additional layer of security and prevent unauthorised sign-ins.
    - Configure Privileged Identity Management (PIM) to manage and control access to privileged accounts and ensure Just-in-Time access to resources.
    - Configure additional [conditional access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policy-common?tabs=secure-foundation) policies to:
        - Block access based on known malicious locations
        - Block risky sign-ins
        - Block risky users
        - Block risky device access
        - Block uncompliant device access
        - Block legacy authentication (e.g., older mail protocols such as IMAP and POP)

Configure [Microsoft Defender for Office 365](https://learn.microsoft.com/en-us/defender-xdr/pilot-deploy-defender-office-365?toc=%2Fdefender-office-365%2FTOC.json&bc=%2Fdefender-office-365%2Fbreadcrumb%2Ftoc.json) to prevent credential access attacks by leveraging advanced protection mechanisms across your email infrastructure. The following Defender for Office 365 features can help prevent credential access tactics:

- Zero-hour auto purge (ZAP) is a security feature within Exchange Online Protection (EOP) that identifies and eliminates harmful phishing, spam, or malware emails that have already been sent to Exchange Online mailboxes. No extra configuration is required.
- **Anti-phishing** policies with impersonation protection configured to help detect and block phishing attempts that may deliver malicious payloads for execution.
- **Safe Attachments** policies will help prevent the execution of harmful scripts or malware embedded in attachments.
- **Safe Links** policies will block access to websites hosting malicious scripts or executables.

Microsoft Defender for Office 365 threat protection policies can be found under `Email & collaboration security > Policies & rules > Threat policies`.

*Earlier administrator view. Email & collaboration is now labelled Email & collaboration security. Use Policies & rules → Threat policies. This is a reference for administrators. No policy change is required.*

![Microsoft Defender XDR Email &Collaboration tab with Policies & rules selected](https://cdn-images.tryhackme.com/user-uploads/6601e243753b8d484668851e/room-content/6601e243753b8d484668851e-1744232885504.png)

**Automated Response Actions**

With all prerequisites configured, Automatic Investigation and Remediation (AIR) and Automatic Attack Disruption in Microsoft Defender XDR will automatically carry out the following remediation actions to mitigate credential access alerts:

- Quarantine malicious files
- Kill suspicious processes
- Block URL
- Contain/Isolate the device
- Disable user
- Contain user

**Manual Response Actions**

Security teams can implement the following to respond and recover from a credential access compromise:

- Isolate infected endpoints to prevent lateral movement and account takeovers.
- Enforce password resets for compromised accounts using Entra ID or from on-premises Active Directory.
- Disable breached credentials using Entra ID or from on-premises Active Directory.
- Review group memberships to detect malicious group memberships.
- Remove tools/scripts and clean the registry using Microsoft Defender Live Response.
- Trace credential theft tools and lateral movement activities using Defender XDR Advanced hunting, reviewing Device Timeline, Entra Logs, and Defender for Identity.
- Create a conditional access policy to block user accounts based on user risk if not already configured.
- Revoke refresh tokens and user sessions, force authentication, and enforce MFA.
- Ensure LSASS protection is enabled, disable legacy authentication, and monitor alerts continuously to detect suspicious credentials access tools.
- Use secure score to regularly review your security posture, and configure custom detections using Defender XDR Advanced hunting post-incident.

**Answer the questions below**

> Which ASR rule will prevent the delivery of initial payloads that often include credential dumping tools?
> 

Block executable content from email client and webmail

> Which defender for Office 365 policy will block access to websites hosting malicious scripts or executables?
> 

Safe Links

> What should be configured to protect the Local Security Authority Subsystem Service from attackers and stop credential dumping memory?
> 

credential guard

### Task 8 - Conclusion

- An overview of credential access attack tactics
- Brute force technique
- Credential dumping technique
- Investigating a credential access incident
- Discussed detection, prevention and mitigation techniques with Microsoft Defender XDR
