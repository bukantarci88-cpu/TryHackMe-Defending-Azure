# XDR: Defense Evasion

### Task 1 - Introduction

Threat actors can’t orchestrate data breaches without evading security controls. Executing large-scale and impactful cyberattacks while facing strong security measures is almost unfeasible. Techniques for evading defenses ensure that each phase of an attack sequence is undetected and uncomplicated.

### Task 2 - What is Defense Evasion?

Defense evasion is a tactic malicious actors use to avoid detection and maintain persistence within compromised systems. It involves various techniques such as disabling or uninstalling security tools, obfuscating or encrypting malicious code and scripts, modifying event and security logs, and leveraging trusted processes to hide malware. Attackers may also manipulate access tokens to impersonate other users, escalate privileges, disable antivirus, inject processes, or delete forensic evidence. These methods enable threat actors to bypass security defenses, extend their presence, and achieve their objectives without triggering alerts.

Common defense evasion techniques include:

- **Obfuscated Files**: This involves encrypting or encoding scripts and payloads to evade security tools.
- **Impair Defense**: This involves disabling security tools such as antivirus or any Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) to evade detection.
- **Masquerading**: This is when threat actors pretend to be a legitimate user or system to gain unauthorized access in order to mimic legitimate applications.
- **Dynamic Link Library (DLL) Side-loading**: This involves loading malicious code through legitimate DLLs, tricking legitimate programs into executing malicious DLLs placed in the same directory while remaining undetected.
- **Timestomping**: This is when threat actors modify the timestamps of files and directories to avoid detection.
- **Signed Binary Proxy Execution**: This involves using signed or trusted binaries to execute malicious code or files, therefore evading security controls.

**Answer the questions below**

> When a threat actor tries to disable security tools, what is it referred to?
> 

Impair Defense

> When threat actors modify the timestamps of files and directories to avoid detection,  what is it referred to?
> 

Timestomping

### Task 3 - Technique: Impair Defenses

The Impair Defense technique is part of the Defense Evasion tactic in the MITRE ATT&CK framework and is used by threat actors to disable or bypass security controls. By disabling security tools like antivirus software, firewalls, host-based detection systems, or network monitoring tools, it then becomes easier for attackers to move around the network undetected, making it more challenging for security teams to prevent further malicious activities.

Impair defenses involve the following methods attackers can use to evade an organization's defense:

**Disabling security tools**: Attackers will attempt to disable or uninstall security tools, such as antivirus or endpoint detection and response (EDR) solutions, to make it easier for them to carry out their attack without being detected. A typical example is using the command prompt to stop or disable antivirus services on a machine.

**Disabling or evading logging**: Another common method attackers use is to try to target logging tools to impede the ability to monitor their actions. This could involve disabling event logging, modifying log files, or turning off logging features entirely. A typical example is disabling the Windows Event Log service or using tools to erase the log files.

**Manipulating security policies**: Attackers can modify security policies or rules, such as group policies or system configurations, to bypass defenses. For example, Windows Group Policy settings can be modified to disable security alerts or enable auto-run and autoplay features on Windows machines.

**Mitigating Impair Defense**

- **Least Privilege Permissions**: Implementing the least privilege principle ensures that only authorized personnel can modify or disable security tools.
- **Configure Monitoring**: Set up alert notifications for unusual machine and user behaviors, such as disabling security services or modifying critical files.
- **Maintain Regular Updates**: Regularly update and patch your machines and security solutions to mitigate known vulnerabilities that could be exploited to impair defences.
- **Enable Tamper Protection**: Using security solutions with anti-tampering features can prevent attackers from disabling antivirus and security controls. Always ensure tamper protection is turned on for all machines.

**Answer the questions below**

> What should be enabled to prevent attackers from disabling antivirus and security controls?
> 

Tamper Protection

> Regular system updates and security solutions can mitigate known vulnerabilities that could be exploited to impair defenses. Yea
> 

### Task 4 - Technique: Masquerading

Masquerading is a technique used by attackers to disguise malicious files, processes, or activities as legitimate ones in order to evade detection. It is one of the common Defense Evasion tactics in the MITRE ATT&CK framework. The goal is to blend malicious activity into normal system behavior, making it harder for users and security tools to identify threats.

Threat actors may manipulate file names, locations, code signatures, metadata, or process names to make them appear familiar. This could also involve altering file metadata, tricking users into misidentifying file types, using legitimate-looking service or task names, or placing files in trusted directories. By presenting malicious items as trustworthy, attackers can bypass security controls, avoid detection, and maintain unauthorized access.

Here are some common Masquerading techniques security teams need to watch out for:

- **Faking/Double file extensions**: Operating systems like Windows detect file types based on their extension. Attackers may use double extensions or change the file extension, e.g., `malware.exe.txt` or `malware.exe.jpg`, to trick the system into executing the file as a seemingly harmless data file; this method can also trick users or evade file-type-based detection.
- **Altering file or processes names**: Threat actors can rename malicious files to look like legitimate system processes or scripts, making them appear safe to open or run. For instance, an attacker may rename a malicious script as `notepad.exe`, `svchost.exe` or `system.dll`, making it appear like a legitimate Windows process.
- **Modifying code signatures**: A more sophisticated attacker can create malware signed with fake digital certificates to bypass digital signature checks, making it appear legitimate to users and security tools.

Microsoft Defender XDR uses threat intelligence and automated detection to correlate data collected from the different Microsoft products to detect and remediate masquerading techniques.

- **Conduct regular user awareness training**: To ensure users recognize suspicious file extensions, double extensions (e.g., payslip.pdf.exe), and misleading file types.
- **Implement endpoint detection and response (EDR)**: To monitor for unusual or unauthorized processes, file names, and locations.
- **Configure security policies**: To validate digital signatures that ensure executables and scripts are signed by trusted publishers.
- **Implement file integrity monitoring**: To detect unauthorized changes to system or application files and monitor for Metadata Manipulation.

**Answer the questions below**

> What should be implemented to detect unauthorized changes to system or application files?
> 

file integrity monitoring

> In a Masquerading technique, do attackers disguise malicious files or processes with legitimate names to appear trustworthy? Yea
> 

### Task 5 - Lab Instructions

Joined Lab

### Task 6 - Lab: Detect and Investigate

**Open the alert**

1. In the list of alerts, select **Attempt to turn off Microsoft Defender Antivirus protection**. Two alerts have this name. They show the same change, so you can use either one.
2. Wait for the alert details to load. If the right pane is closed, select **Expand the side pane view** using the arrow at the top right. Then select **Open alert page**.

![Full-screen attack graph: the alert "Attempt to turn off Microsoft Defender Antivirus protection" is selected and the panel on the right shows Open alert page. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-63b751b9-a8b5-456f-9329-aa0a273fb53e.png)

**Decide on a response**

If you confirm that the activity is malicious, a security team could use the device's menu (**...**) to:

- Isolate the device from the network
- Run an antivirus scan
- Collect an investigation package
- Restrict app execution
- Select **Initiate Live Response Session**

**Answer the questions below**

> Which process tried to turn off the antivirus protection?
> 

powershell_ise.exe

> Which user account ran that process?
> 

wks-fin-03\svc-backup

> What was the modified value of DisableAntiSpyware?
> 

1

### Task 7 - XDR: Prevent, Detect, and Mitigate Defense Evasion Attacks

Microsoft Defender XDR prevents, detects, and mitigates Defense Evasion attacks by leveraging an integrated security stack, including Defender for Endpoint, Identity, Office 365, and Cloud Apps to consolidate security signals across endpoints, identities, email, cloud apps, and networks to mitigate malicious activities using features such as automated investigation and response, advanced hunting, and automatic attack disruption.

In the Microsoft Defender portal, select **Show navigation** if needed. Go to **Setup & configuration > Settings > Microsoft Defender > Email notifications** and select **Cases**.

Microsoft Defender Antivirus policy can be created by navigating to `Endpoint security > Configuration management > Endpoint security policies > Create new Policy > Select Platform > Select Template > Microsoft Defender Antivirus`

**Prevention**

- **Block Office applications from injecting code into other processes**: To prevent common Defense Evasion techniques where malicious Office macros are injected into trusted processes.
- **Block execution of potentially obfuscated scripts**: To prevent execution of highly obfuscated scripts from running.
- **Block untrusted and unsigned processes that run from USB**: To prevent malware execution from removable drives, which is a common way to bypass security tools.
- **Block all Office applications from creating child processes**: This will prevent malware from launching scripts or binaries through Office apps like Word or Excel files.
- **Block executable content from email and webmail**: This will prevent users from running malicious attachments from phishing campaigns that may lead to Defense Evasion.
- Ensure Tamper Protection is enabled to stop threat actors from disabling Defender and modifying the security controls, which is a common **impair defense** technique.
    - To see the Tamper protection setting on your Defender portal
    - Navigate to **Setup & configuration**, then **Settings**, and select **Endpoint security**
    - On **Optional features** (called Advanced features in the screenshot), ensure Tamper protection is turned on

**Answer the questions below**

> Which advanced features allow security teams to have direct access to compromised devices to run commands, collect forensics, or manually remediate evasion techniques?
> 

Live Response

> What do security teams need to enable to prevent the impair defense technique?
> 

Tamper Protection

### Task 8 - Conclusion

In this room, we discussed Defense Evasion attack tactics and how Microsoft Defender XDR can be used to detect, mitigate and respond to related incidents through a layered defense strategy, ensuring malicious activities are remediated.
