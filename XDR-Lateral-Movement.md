# Defending Azure: XDR: Lateral Movement

### Task 1 - Introduction

This room introduces lateral movement and related activity through a multi-stage incident in Microsoft Defender XDR.

### Task 2 - What is Lateral Movement?

**Lateral movement** is a tactic attackers use after gaining an initial foothold (via phishing, malware, or exploits) to stealthily navigate a compromised network in search of sensitive data, high-value assets, or greater privileges. Rather than immediately stealing data or deploying ransomware, they mimic legitimate user behavior to explore the network undetected—a hallmark of advanced persistent threats (APTs). They typically move between systems and escalate access by using techniques like credential dumping, pass-the-hash, remote execution tools (such as PsExec and RDP), exploiting poorly secured network shares, and abusing misconfigured Active Directory permissions or built-in administrative tools while evading defenses like EDR.

**Answer the questions below**

> Can attackers move laterally by exploiting misconfigured Active Directory permissions?
> 

Yea

### Task 3 - WinLNK malware

**WinLNK malware** uses malicious Windows shortcut (`.LNK`) files to disguise harmful commands or scripts as legitimate shortcuts, typically delivered via USB drives, email attachments, or network shares. When clicked, the file silently executes hidden actions such as running PowerShell scripts, downloading payloads, or launching malicious binaries making it an effective initial infection vector. For lateral movement, attackers place these compromised `.LNK` files in shared folders or external drives so they spread when other users interact with them. They can also drop secondary malware (like RATs or credential stealers) and execute remote commands to harvest logins, expand access, and escalate privileges across a network.

![Defender alert page for WinLnk malware detected during lateral movement, with the process tree on the left and alert details on the right](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/5efbaebdaaea011c857b438d-1741187484508.png)

To defend against **WinLNK-based lateral movement**, organizations should disable the execution of unknown shortcut files, monitor network shares for suspicious file creation, and enforce strict endpoint protection policies. Implementing **User Access Control (UAC), restricting PowerShell execution, and using behavioral-based detection** can help identify abnormal file activity. Regular security awareness training also plays a crucial role in preventing users from inadvertently opening suspicious shortcut files. By taking these proactive measures, businesses can significantly reduce the risk posed by WinLNK malware and prevent attackers from moving laterally within their networks.

**Answer the questions below**

> What file extension is a WinLNK malware shortcut file using?
> 

.lnk

> When a victim clicks on a compromised file, what can be triggered?
> 

hidden command

> What can WinLNK files act as for other malware?
> 

droppers

### Task 4 - Mimikatz credential theft tool

**Mimikatz** is an open-source tool originally built for research and penetration testing, now widely used by attackers and APT groups to extract Windows authentication data including plaintext passwords, hashes, and Kerberos tickets directly from memory via the Local Security Authority Subsystem Service (LSASS). Because it pulls credentials straight from memory, it can bypass traditional security controls and allow attackers to impersonate legitimate users or escalate privileges. Attackers typically use it for lateral movement without triggering brute-force alerts by performing **Pass-the-Hash (PtH)** with NTLM hashes, **Pass-the-Ticket (PtT)** with stolen Kerberos tickets, or **overpass-the-hash** to generate Kerberos tickets from NTLM hashes for persistent access.

![Defender alert page for the Mimikatz credential theft tool, with the process tree on the left and the alert description on the right](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/5efbaebdaaea011c857b438d-1741189030365.png)

**Mitigating Mimikatz-based Attacks**

To defend against Mimikatz and credential theft, organizations should **enforce least privilege access**, ensuring that users and applications only have the minimum required permissions. Disabling **WDigest authentication** (which stores plaintext passwords in memory), enforcing **LSASS protection**, and using **Credential Guard** can prevent Mimikatz from accessing sensitive authentication data. Implementing **multi-factor authentication (MFA)** limits the usefulness of stolen credentials, while **monitoring for unusual authentication patterns** can help detect lateral movement attempts. Regularly updating systems and using endpoint detection and response (EDR) solutions can further reduce the risk of Mimikatz-based attacks.

- **Restrict administrative privileges**: Limit admin access to only those users who absolutely need it to reduce potential attack vectors.
- **Disable password caching**: Windows stores recently used password hashes in the system registry, which Mimikatz can exploit. To prevent this, configure Windows to cache zero recent passwords by navigating to `Windows Settings > Local Policy > Security Options > Interactive Logon`.
- **Disable debug privileges**: By default, Windows allows local administrators to debug the system, a feature Mimikatz can leverage. Disabling debug privileges is a best practice to enhance security.

**Answer the questions below**

> What is Mimikatz designed to extract?
> 

authentication credentials

> What does Mimikatz directly interact with?
> 

Local Security Authority Subsystem Service

> What should organizations enforce to defend against Mimikatz and credential theft?
> 

least privilege access

### Task 5 - Lab Instructions

Joined the Lab

### Task 6 - Lab: Detect and Investigate

Use **Show navigation → Investigation & response → Incidents & alerts → Incidents**. Choose the menu text. The pin changes your favourites. Keep the default priority filter and let the graph finish loading if a count briefly reads zero or an entity appears as Unknown.

- Open **Cases** from the sidebar.
- Change the **Last update time** filter to **6 Months**.
- Find and select "**Hands-on keyboard attack was launched from a compromised account (attack disruption)**" (Incident Id: 3). If a side panel opens, select **Open case**.

**Case ID 3** · Use the case with the hands-on keyboard attack title. Match the ID beside the name if the title is shortened. Dates and order can vary.

![Cases list with the Last update time filter set to 6 Months (1) and the case to open (2). Account names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-25ced5d7-4f7b-4476-8ba3-d0bfd28455dd.png)

- On the case page, select **Expand attack graph to full screen**, the icon to the right of **Attack graph**. If a tour appears, select **Next** and then **Done**. If the graph area looks empty, scroll down inside the full-screen view or select any alert in the list on the left: the graph then moves into view. With the incident graph you can see all the entities involved in the incident, such as:
    - The affected host
    - The affected user
    - Processes
    - IP addresses
    - Files
    - URLs

![Case overview in Microsoft Defender: Detection and Categories, the alert list, the incident graph and the priority assessment. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-7b54f61a-aab4-422e-a5a0-ff257c5e66a0.png)

Attack stories enable swift review, investigation, and response to attacks while maintaining full visibility of the attack narrative within a single tab. They also provide access to entity details and remediation actions, such as deleting files or isolating devices, without losing context.

The graph connects alerts with related users, devices and other entities over time. A connection alone does not prove the attacker reached another device.

Using the graph, you can:

- Replay alerts and node activities in chronological order to analyse the attack timeline.
- Open an entity pane to review details. Response actions are disabled for your read-only lab account.
- Highlight alerts based on their associated entities for deeper investigation.

*Before replay. The selected row in this overview is an example of the starting view.*

![Full-screen attack graph of the case: the Alerts list with the play button on the left, the incident graph in the middle and the selected alert on the right. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-976da39d-454f-468e-b795-c666a0d082f9.png)

Before leaving this view, read the final alert title in the replay and count the distinct IP address nodes on the completed graph. Two entries can share a title and minute. Use the full case replay for this step.

**Alerts:** Under **Artifacts**, **Alerts** lists the case's alerts with key details, including:

- Alert severity levels.
- Entities involved in each alert.
- The source of the alerts, such as Microsoft Defender for Identity, Microsoft Defender for Endpoint, Microsoft Defender for Office 365, Defender for Cloud Apps, and the app governance add-on.
- The rationale for linking the alerts together.

Scroll down the list and open "**Compromised account conducting hands-on-keyboard attack**".

*Separate alert investigation. The individual Alert chain can show a later timestamp. Use the Alert timeline tab for the account details in the next step.*

![Alert page for Compromised account conducting hands-on-keyboard attack: the device and user cards, What happened, the alert chain, and the Process tree and Alert timeline tabs. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-b494e0e3-6bad-4eba-9e67-7adb9d513910.png)

On the alert page, switch to the **Alert timeline** tab and select **Expand all**. Find the expanded account entry. It shows both the security identifier (SID) and the logon ID. Other entries show different details.

![Alert timeline tab after Expand all: the account behind the alert, with its security identifier (SID) and logon ID. Account names and the SID are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-306df534-745e-4f0c-ab54-01e5bc9715c2.png)

**Assets:** Go back from the alert page to the case. Under **Artifacts**, select **Assets**, then open the **Devices** tab. The **Device name** column shows the affected device. Use the name in this column even if the graph shows another name for the same device. The **Users** tab lists affected accounts. The graph can also include related accounts, so the totals can differ.

![Case page with Assets selected under Artifacts. Devices (1) lists the device involved in the case, with its name hidden. The read-only banner shows at the top.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-fc2bcf0a-1960-40cc-a927-314daaf79f45.png)

Select the device to open its details pane, then open the **More actions** menu (the three dots). An analyst can respond from here, for example by isolating the device or running an antivirus scan. Your lab account is read-only, so these actions are greyed out. If a device is already isolated, the menu shows **Release from isolation** instead of **Isolate Device**. We cover them in other rooms about responding to alerts and incidents. See [Response actions on a device](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts).

![Device details pane with the More actions menu open. Response actions such as Run Antivirus Scan are greyed out for a read-only account. The device name is hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-9e65f6cb-7d97-407c-a077-ee9ae543cc3d.png)

**Answer the questions below**

> What is the latest alert in the attack story?
> 

Hands-on-keyboard attack involving multiple devices

> In incident ID 3, what is listed in the Device name column under Artifacts > Assets > Devices?
> 

vm-evil-xdr

> How many IP addresses are involved in incident ID 3?
> 

1

### Task 7 - Conclusion

Learned how lateral movement fits into a multi-stage incident and practised triaging a case in Microsoft Defender XDR.
