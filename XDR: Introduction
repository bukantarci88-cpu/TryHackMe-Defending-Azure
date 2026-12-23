# Defending Azure: XDR: Introduction

### Task 1 - Introduction

Traditional security tools such as antivirus, firewalls, and even Endpoint Detection and Response (EDR) often operate in silos. While EDR focuses only on endpoint data and Network Detection and Response (NDR) focuses on network data, Extended Detection and Response (XDR) enhances this detection and response capabilities by integrating data from various sources and automating the data correlation and analysis process. This significantly improves threat detection accuracy and reduces the time it takes to respond to incidents.

Extended Detection and Response (XDR) is a sophisticated cyber security solution that aggregates, unifies, and analyzes data from an organization's digital landscape into one integrated platform. This may include data from endpoints, networks, email, identities, and cloud environments. In contrast to independent security tools, XDR offers integrated threat detection, investigation, and response, providing a consolidated view of security incidents. XDR implementation enhances threat visibility, reduces incident response times, and enables advanced forensic investigations and threat hunting from a central management console.

Microsoft Defender XDR is a comprehensive enterprise defense solution designed for pre- and post-breach scenarios. It seamlessly integrates detection, prevention, investigation, and response across various areas, including endpoints, identities, email, and applications, to deliver cohesive protection against advanced threats.

### Task 2 - What is Microsoft Defender XDR

**How XDR Is Different From Traditional EDR (Endpoint Detection and Response)**

| **Feature** | **EDR (Endpoint Detection and Response)** | **XDR (Extended Detection and Response)** |
| --- | --- | --- |
| Scope | Focuses only on endpoint devices such as laptops, desktops, and servers. | It extends beyond just endpoints; it includes email, identities, networks, cloud workloads, and more. |
| Data source | Collects data only from endpoints. | Aggregates and correlates data across various security layers and platforms. |
| Visibility | Limited to activities on each individual endpoint. | Provides end-to-end visibility across the entire IT infrastructure. |
| Detection | Limited threat detection based on endpoint behaviours and signatures. | Detects threats using cross-domain analytics and behavioural patterns. |
| Response | Limited responses to endpoint threats (e.g., isolate device, kill process). | Automates and coordinates responses across multiple layers (e.g., block email, isolate device, revoke access). |
| Use cases | Malware detection, ransomware response, insider threats on endpoints. | Advanced threat detection, phishing response, cloud and identity attack correlation, supply chain risk. |
| Management | Mostly requires dedicated endpoint security tools and consoles. | Unified console for threat detection, investigation, and response across domains. |

**Answer the questions below**

> What is EDR (Endpoint Detection and Response) visibility limited to?
> 

Endpoints

> Is Microsoft Defender XDR purpose-built for organizations using Microsoft products?
> 

Yea

### Task 3 - Microsoft Defender XDR Architecture

Microsoft Defender XDR can assess the complete extent and effect of these threats, such as their entry point, what they have impacted, and their ongoing influence on the organization. It’s important to highlight that these signals extend beyond just the products mentioned below.

- Microsoft Defender for Endpoint
- Microsoft Defender for Office 365
- Microsoft Defender for Identity
- Microsoft Defender for Cloud Apps
- Microsoft Defender Vulnerability Management
- Microsoft Defender for Cloud
- Microsoft Entra ID Protection

**Microsoft Defender for Office 365** protects your organization from harmful threats associated with email messages, links (URLs), and collaborative tools. It relays signals from these threats to Microsoft Defender XDR. Exchange Online Protection (EOP) is integrated to ensure comprehensive protection for incoming emails and attachments.

**Microsoft Defender for Identity** collects signals from Active Directory Domain Services (AD DS) domain controllers, Active Directory Federation Services (AD FS), Active Directory Certificate Services (AD CS), and Entra Connect servers. It leverages these signals to secure your hybrid identity environment, including defending against attackers who exploit compromised accounts to navigate laterally across devices within the on-premises environment.

**Microsoft Defender for Endpoint** offers endpoint detection and response (EDR), antivirus, and vulnerability management. It collects signals from organization devices and sends them to Microsoft Defender XDR, which in turn provides advanced monitoring and protection for those devices.

**Microsoft Defender for Cloud Apps** gathers signals related to the organization’s usage of cloud applications. It ensures secured data communication between your IT infrastructure and these applications, covering sanctioned and unsanctioned cloud apps.

**Microsoft Entra ID Protection** evaluates risky event data from billions of sign-in attempts to determine the risk level of each sign-in to your environment. Based on the conditions and restrictions of your Conditional Access policies, Microsoft Entra ID uses this evaluated risk data to either allow or prevent user access. It is worth noting that Microsoft Entra ID Protection operates independently from Microsoft Defender XDR as it is not part of the Microsoft Defender product suite but also shares signals with Microsoft Defender XDR.

**How Microsoft Defender XDR Works**

**Data Collection and Integration:** Defender XDR gathers and consolidates data from multiple sources, including endpoints (Defender for Endpoint), identities (Defender for Identity), email (Defender for Office 365), and cloud applications (Defender for Cloud Apps). The collected data is then enriched and correlated in real-time to offer actionable insights, enabling security teams to prioritize incidents effectively.

**Threat Detection and Analysis:** Defender XDR uses advanced analytics, machine learning models, and global threat intelligence to analyze collected data and detect known and emerging threats, indicators of compromise (IOCs), and anomalous user or system behaviors that may signal potential threats in their early stages. This allows Defender XDR to see the full scope of multi-stage attacks.

**Automated Incident Response:** Microsoft Defender XDR enables rapid threat containment and remediation through Automated Investigation and Remediation (AIR) for supported endpoints and mailboxes. It also offers Automatic Attack Disruption to stop lateral movement or ransomware in progress. It offers threat containment capabilities such as isolating machines, revoking tokens, disabling compromised accounts, and blocking malicious apps.

**Proactive Threat Hunting:** With Microsoft Defender XDR's advanced hunting feature, security teams can proactively hunt for threats using advanced Kusto Query Language (KQL) queries within a unified hunting interface, enabling deep, cross-domain investigation across all integrated Defender solutions.

**Orchestration:** Microsoft Defender XDR can integrate with security tools like Microsoft Sentinel to enhance orchestration and incident management. Its additional features, such as auto-tagging, alert prioritization, and role-based access control (RBAC), ensure efficient triage and response.

**Answer the questions below**

> Which of the Defender XDR signals focuses on email security?
> 

Microsoft Defender for Office 365

> Which querying language does Microsoft Defender XDR use for threat hunting?
> 

Kusto Query Language

### Task 4 - Microsoft Defender XDR Settings

the attack attempt scenario above:

1. **Exchange Online Protection**, a Microsoft Defender for Office 365 component, can identify phishing emails and apply **mail flow** rules (also known as **transport rules**) to prevent them from reaching a user's inbox.
2. **Defender for Office 365** can also use its **Safe Attachments** and **Safe Links** feature to evaluate attachments and links in an email and ascertain whether they are harmful or not. This ensures that the emails that come through are either not actionable for the user or are blocked from being delivered by established policies.
3. To prevent the exploitation of malware-infected devices, Defender for Endpoint can identify and remediate vulnerabilities on devices and networks before the attacker exploits them on organization-managed devices.
4. **Defender for Identity** will monitor and flag sudden changes to on-premises user accounts, such as unauthorized privilege escalation or risky lateral movements, for security teams to investigate. It also highlights commonly exploited identity vulnerabilities, like unconstrained Kerberos delegation, so the security team can investigate and mitigate them.
5. Finally, **Defender for Cloud Apps** can prevent attackers from exfiltrating sensitive data. It can detect unusual behaviors such as impossible travel, credential theft, atypical activities, usual file downloads and sharing, or email forwarding and report these incidents to the security team for further investigation.

On the Microsoft Defender XDR settings page, you can configure the following:

- **Email notifications**: Enables security teams to set up email notifications for incidents, response actions, and threat analytics reports.
- **Permissions and roles**: On this tab, you can configure a centralized permissions management solution to control user access and permissions across different Microsoft security solutions. We will discuss this further in the next task.
- **Streaming API**: Security teams can ingest event data directly to Azure Event hubs for consumption by visualization services, data processing engines, third-party SIEM solutions, or Azure storage for long-term data retent.
- **Asset rule management**: enables you to create rules for assets and decide which actions will apply to them.
- **Alert tuning:** Previously known as alert suppression, it allows security teams to tune and manage alerts in advance.
- **Critical asset management**: can be configured to manage the criticality level of the organization's assets to predefined classifications or by creating your own custom ones.
- **Identity automated response**: Used to exclude users from automated response actions. This tab only appears when Microsoft Defender for Identity is set up.

### Task 5 - Microsoft Defender XDR Roles and Permissions

**Using Microsoft Entra Global Roles**

Accounts with these Microsoft Entra roles can access Microsoft Defender XDR settings, features, and security control.

- Global Administrator
- Security Administrator
- Security Operator
- Global Reader
- Security Reader

**Configuring Custom Roles for Specific Microsoft Defender Product**

For instance, the security admin can create custom roles for Microsoft Defender for Endpoint, allowing them to control what can be configured or modified on Defender for Endpoint devices. Alternatively, the security admin can create custom roles for Microsoft Defender for Office to manage access and control configurations for specific email and collaboration settings.

Each Microsoft Defender service has its own custom role management settings to locate custom role management settings in the Microsoft Defender portal:

- In the navigation pane, select Permissions.
- Select Roles under the service where you want to create a custom role.

**Answer the questions below**

> From which tab can security admins create custom roles for specific Microsoft Defender Products?
> 

Permissions

### Task 6 - Lab Instructions

Joined the lab

### Task 7 - Lab: Microsoft Defender XDR Unified Role Based Access Control (RBAC)

**Microsoft Defender XDR unified role-based access control** (RBAC) is a centralized permissions management system that streamlines access management across the Defender security ecosystem. It provides a single interface for administrators to manage who can access what across the Microsoft Defender XDR. It unifies access control across endpoints, identities, email, cloud apps, and data based on assigned roles and responsibilities.

Unified RBAC controls access for workloads where it is active. The workloads shown depend on the tenant’s licenses and configuration. An administrator with the required permissions can change their activation state.

**From the Permissions and Roles Page**

- On the [Microsoft Defender portal](https://security.microsoft.com/)
- Select permissions on the navigation pane
- Select Roles under Microsoft Defender XDR

**From the Microsoft Defender XDR Settings**

- On the [Microsoft Defender portal](https://security.microsoft.com/)
- Select **Settings** on the navigation pane
- Select **Microsoft Defender XDR**
- Select **Permissions and roles**
- Review the status of the workloads listed.

**Answer the questions below**

> How many ways can Microsoft Defender XDR unified role-based access control (RBAC) be activated?
> 

2

> Aside from the **Activate workload** option, which other option can be used to activate Microsoft Defender XDR unified role-based access control (RBAC) from the permissions and roles page?
> 

Workload settings

### Task 8 - Lab: Navigating Defender XDR Portal

**Step 1:** **Navigating the Microsoft Defender Portal**

- Sign in to the [Microsoft Defender portal](https://security.microsoft.com/) using your lab credentials
- Microsoft Defender XDR is mainly the first few tabs on the navigation pane.
- Then, navigating down to the bottom, you will find additional settings for reports and product-specific settings.
- It's worth noting that the Defender portal consists of other specific Defender products, such as Exposure management, Endpoints, Identities, Email, and Collaboration, which are placed in separate sections.

**Step 2: Incident and Alert Investigations**

- On the Microsoft Defender portal, select **Cases** to see a list of all cases across all domains. (**Incidents & alerts** > **Incidents** opens the same list.)
- Set **Last update time** to **6 Months (1)** so the lab case shows in the list. On a smaller screen this setting is a calendar icon to the right of the search box.
- Click **Hands-on keyboard attack was launched from a compromised account (attack disruption) (2)** (Incident ID 17304) to open the case page. You can also select its row, then select **Open case**.

Select each item to view case details and related entities.

- The **assignee (1)** shows who owns the case
- Select each item in the **Case menu (2)** (Overview, Alerts, Assets, Evidence, Activities, Similar cases, Comments & Attachments) to see related entities and alerts
- Select **Manage case (3)**, the pencil icon, to edit or modify the case details. Your lab account has read-only access, so it is greyed out.
- Use the **"..." case actions menu (4)** to access additional options such as **Export case as PDF**
- The **Detection & Categories panel (5)** on the left summarises active alerts, categories, first/last activity, and creation time
- The incident graph **(6)** shows the relationship between the different entities (URLs, user accounts, devices, and processes involved)
- Review the **Priority assessment and Disruption actions taken panels (7)** on the right for the priority score and details of any automated response actions taken by attack disruption
- Take the time to review the incidents, drill down into the incident details, and practice to understand how to access the information and determine the next steps in your analysis.

**Step 3: Hunting**

Hunting is a feature in Microsoft Defender XDR that uses a query-based threat-hunting interface to allow security teams proactively hunt for and detect advanced threats within their organization's environment.

- Select **Advanced hunting** in the navigation pane.
- If pop-ups such as **Try out guided hunting** or **Introducing Copilot Threat Hunting Assistant** appear, close them (select **Not now** or **Close**).
- Open the **Schema** dropdown above the left pane and select **Queries**. If the selector already shows **Queries**, continue there.
- Under **Shared queries**, double-click **High Severity** to open it in a query tab. Select **Run query**, then inspect the **Results** tab. The number of alerts depends on the selected time range.
- Select **Community queries** to see all queries from the Microsoft Defender community

**Answer the questions below**

> In the overview for incident ID 17304, what Case ID does Defender show for this incident?
> 

152

> Which option do you need to click to modify the case details?
> 

Manage case

### Task 9 - Lab: Reviewing Custom Unified RBAC Roles

**Task 1: Review Custom Role Creation in Microsoft Defender**

- Sign in to the [Microsoft Defender portal](https://security.microsoft.com/).
- In the navigation pane, select **Permissions**.
- Select **Roles** under Microsoft Defender XDR to get to the Permissions and roles page.
- Select the **Defender Analyst T1** role to see the role details.

**Permission groups** are organized into three different categories; Each permission group can be reviewed by clicking on the **Edit** button next to it.

- **Security operations**: This permission is for security administrators who perform security operations and respond to incidents and advisories.
- **Security posture**: This permission is for security administrators who need to act on security recommendations and track remediation tasks, exceptions, and vulnerabilities.
- **Authorization and settings**: This permission is for security administrators who are in charge of configuring security controls and system settings and creating and assigning roles.

Feel free to hover over the info icon to review each role permission. Once done reviewing the permission click cancel to head back to the role screen;

- In the **Defender Analyst T1** role, scroll down to **Assignments**. On the assignment row, open **Actions** (the three dots) and select **Edit assignment**. Under **Data and scope**, read the product names listed under **Data sources**. Select **Cancel** after reviewing the assignment.
- On the Edit assignment screen, you will see the following;
    - Assignment name
    - Employees, the users or groups to which this role is assigned
    - The data sources (the Defender products to which this role gives access).

**Answer the questions below**

> Which two Defender products are listed under Data sources for the Defender Analyst T1 assignment? Enter them in the order shown, omit “Microsoft Defender for” from each name, and join them with “and”.
> 

Endpoint and Office 365

> Which permission group is for security admins in charge of configuring security controls?
> 

Authorization and settings

### Task 10 - Conclusion

- Microsoft Defender XDR in detail
- Microsoft Defender XDR architecture
- The various Microsoft Defender XDR settings
- Implement Unified role-based access control
- Navigating the Microsoft Defender portal
