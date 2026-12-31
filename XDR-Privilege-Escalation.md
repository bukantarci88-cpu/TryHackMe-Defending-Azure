# Defending Azure: XDR: Privilege Escalation

### Task 1 - Introduction

This room will discuss a privilege escalation technique from the perspective of a multi-stage incident in Microsoft Defender XDR.

- Firstly, we will look at the **privilege escalation** concept.
- Then, we will see a sample technique for it, namely **UAC bypass**.
- Finally, we will investigate the multi-stage incident in **Microsoft Defender XDR**. While doing so, we will focus on the following parts of this incident, as each of them will help us to understand and build the attack narrative from a 360-degree view:
    - Attack story
    - Alerts
    - Assets
    - Evidence

### Task 2 - What is Privilege Escalation?

Privilege escalation is a security exploit where an attacker gains unauthorized access to higher or different permissions within a system, network, or application. It comes in two forms: vertical (moving from a lower privilege level, like a standard user, to a higher one, like an administrator) and horizontal (accessing another user's account at the same privilege tier). Attackers typically achieve this by gaining initial access through malware, social engineering, or bugs, and then exploiting misconfigured permissions, weak passwords, unpatched vulnerabilities, or software flaws like buffer overflows. Because it can lead to full system takeover, data breaches, theft of intellectual property, and operational disruption, preventing it relies on enforcing the principle of least privilege, regular audits, timely patching, access control lists, multifactor authentication, and user behavior monitoring.

**Answer the questions below**

> A normal user gaining administrator or root privileges is known as what type of Privilege escalation?
> 

Vertical privilege escalation

> Can enforcing the principle of least privilege help prevent privilege escalation?
> 

Yea

### Task 3 - Technique - Bypass User Account Control

**User Account Control (UAC) bypass** is a Windows privilege escalation technique that allows an attacker to run processes with administrator rights without triggering the UAC confirmation prompt. While UAC is designed to prevent unauthorized system changes by asking for user permission, attackers can circumvent it by exploiting misconfigurations or flaws in how specific Windows components and applications handle those prompts. By manipulating files, registry keys, or system settings, they can silently elevate their privileges to install malware, alter system configurations, or access sensitive data.

![Historical Defender incident illustrating privilege escalation in a different environment.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/5efbaebdaaea011c857b438d-1743597931526.png)

A common method of **UAC bypass** is exploiting trusted, elevated applications—either by planting malicious files or scripts where the app will run them automatically, or by leveraging flaws in how those trusted system files behave. Attackers can also modify Windows registry values to suppress or disable UAC prompts entirely. When investigating an alert, compare the reported technique name against the process tree behavior using the specific technique details in your alert to pinpoint the matching entry. Because a successful bypass enables silent, full system compromise including installing persistent malware or rootkits, prevention depends on regular OS and application patching, strict access controls, and hardened security settings.

![Historical Defender process tree showing a UAC bypass detection and a related privilege escalation alert.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/5efbaebdaaea011c857b438d-1743599551807.png)

**Answer the questions below**

> What kind of permissions does UAC bypass exploit in trusted applications?
> 

elevated privileges

> What is the aim of altering registry values in privilege escalation activity?
> 

suppress or disable prompts

### Task 4 - Lab Instructions

Joined the Lab

### Task 5 - Lab: Detect and Investigate

Use **Show navigation → Investigation & response → Incidents & alerts → Incidents**. Choose the menu text. The pin changes your favourites. Keep the default priority filter and let the graph finish loading if a count briefly reads zero or an entity appears as Unknown.

1. Select **Cases** and change the **Last update time** filter to **6 Months**.
2. Open the case **Multi-stage incident involving Privilege escalation & Credential access on one endpoint** (Case ID 5).
3. On the attack graph, select **Expand attack graph to full screen**. If Defender shows a short tour, select **Next** through the tour, then select **Done**.

**Case ID 5** · Privilege Escalation and Credential Access share this case. Match the ID beside the name if the title is shortened. Dates and order can vary.

![Cases list in Microsoft Defender with the Last update time filter set to 6 Months and the three lab cases. Account names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-b574015c-1faa-47ce-8734-065787ffdcac.png)

The case covers a longer attack. In this room, you will focus on the privilege escalation step.

**Open the alert**

1. In the list of alerts, find **UAC bypass was detected**. Three alerts have this name. Select the earliest exact match by time. It appears first in the default list.
2. Wait for the alert details to load. If the right pane is closed, select **Expand the side pane view** using the arrow at the top right. Then select **Open alert page**.

![Full-screen attack graph: the alert "UAC bypass was detected" is selected and the panel on the right shows Open alert page. Names are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-77e3f584-7612-44e9-992b-c66fe7bdcad4.png)

On the right, find **MITRE ATT&CK Techniques** and select **View all techniques**. Defender lists two:

- **Modify Registry:** the attacker changed a Windows setting to prepare the bypass
- **Bypass User Account Control:** the technique from Task 3

![The MITRE ATT&CK Techniques panel lists Modify Registry and Bypass User Account Control. The ID of the second technique is hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-bdcf657c-5617-4684-81a2-c0bc771c288b.png)

**Review the evidence:** Scroll down to **Evidence**. Check that the alert contains two programs and the file `uac-check.txt`. If you see only one program, return to the graph and check the alert time. Scroll right in the table if the **Verdict** column is out of view. One is a command prompt. The other is a trusted Windows program that the attacker abused to get past UAC. The number after **PID** is the process ID, which identifies one running copy of a program.

![Evidence table showing the gear icons beside program rows and the full Verdict heading. The entity names and identifiers are hidden.](https://cdn-images.tryhackme.com/user-uploads/6ae8594e46b6f2efabeb04f7/room-content/6ae8594e46b6f2efabeb04f7-70f874fb-976c-4b6d-a9dc-edfd644abc70.jpg)

Answer the questions below

> What is the MITRE ATT&CK ID for the UAC bypass technique?
> 

T1548.002

> What is the PID of the trusted Windows program that the attacker abused?
> 

5940

### Task 6 - Conclusion

In this room, we learnt a specific privilege escalation technique from the perspective of a multi-stage incident in Microsoft Defender XDR.
