# MS Sentinel: Investigate

### Task 1 - Introduction

In this room, we will look into **incident investigation and management** concepts to see how we can easily manage security incidents in Microsoft Sentinel.

### Task 2 - Events / Alerts / Incidents

| **Event** | Any observable change or occurrence within a system could be routine, informational, or indicative of issues.All technology devices create events in the form of log entries and regular status updates, which are recorded as event data in various databases and other files. | A point in time representing the state of service |
| --- | --- | --- |
| **Alert** | A notification triggered by an event designed to inform stakeholders of a situation that needs attention. | Certain event(s) that meet a threshold |
| **Incident** | A specific kind of negative event that disrupts normal operations or services and requires intervention. | Contains correlated alerts that indicate impact, disruptive issue, or breach |

Answer the questions below

> What is a normal activity that happens at a point in time, neither good nor bad called?
> 

event

> What is a negative event that disrupts normal operations and requires investigation called?
> 

incident

### Task 3 - Incidents Overview

Let's see how Microsoft Sentinel ****presents these concepts and what additional information is available for investigation.

 <img width="1028" height="526" alt="image" src="https://github.com/user-attachments/assets/4181ac7a-5c67-4853-8e63-7aeba0221a32" />


1. Showing the number of **Open**, **New**, ****and **Active** incidents.
2. Show **all incidents** based on the filters applied, e.g., the last 30 days.
3. **Incident management details** for the selected incident: This part will be relevant later when we discuss **triaging** and **taking ownership** of an incident.
    - **Owner:** Unassigned or assigned owner
    - **Status:** New, Active, Closed
    - **Severity:** High, Medium, Low, Informational
4. **Evidence: Events** and **Alerts** related to the selected incident.

**Answer the questions below**

> Is Microsoft Sentinel the only product contributing to incidents? (Yea/Nay)
> 

Nay

### Task 4 - Triage and Investigate - Ownership, Status, Tasks

When it's time for a more in-depth investigation, the **Incident Details** page will reveal many details for the SOC analyst. By clicking "**View full details**", we get to the page where most investigation actions can be performed.

<img width="947" height="591" alt="image 1" src="https://github.com/user-attachments/assets/fd492e0f-68db-4075-860b-64a407b3a459" />


Answer the questions below

> What ensures the smooth and efficient operation of security operations (SecOps)?
> 

process standardization

> What helps to guarantee that every incident receives uniform treatment?
> 

incident tasks

### Task 5 - Triage and Investigate - Timeline, Logs, Entities, Visual

To investigate a specific alert without leaving the incident details page, click "**Link to LA**". This will bring up the **Log Analytics Query** page, where we can further analyze this alert.

<img width="773" height="455" alt="image 2" src="https://github.com/user-attachments/assets/35a8b587-adf5-41a6-8e42-621027838ede" />


Based on the **rule logic**, certain **entities** could be of interest here, such as IP addresses, accounts, etc.

<img width="945" height="485" alt="image 3" src="https://github.com/user-attachments/assets/88fbd08e-4ef8-4b82-8db7-e739a1bdb84b" />


Knowing the IP address entity involved in the incident, incident enhancement playbooks can be applied to provide more context for this IP. For instance, these automation playbooks can call APIs such as IP-API to get **geolocation** details for the IP.

<img width="945" height="506" alt="image 4" src="https://github.com/user-attachments/assets/7c235dea-0ce4-4dc5-8f7c-63cb0fe2ea32" />


**Answer the questions below**

> Which link can you click to see the specific logs of an alert without leaving the context of the incident details page?
> 

Link to LA

> During graphical investigation, which queries can be utilized to deepen the investigation?
> 

exploration

### Task 6 - Incident Closure - True / Benign / False Positives

Upon setting the status to "**Closed**", you will be prompted to select one of the following **classifications**:

| **Classification** | **Description** |
| --- | --- |
| True Positive | Suspicious activity |
| Benign Positive | Suspicious but expected |
| False Positive | Incorrect alert logic |
| False Positive | Inaccurate data |
| Undetermined | --- |

**True Positive - Suspicious Activity**

- The root cause was an actual threat.

**Benign Positive - Suspicious but Expected**

- The action detected is **real** but **not malicious**. For instance:
    - Penetration tests
    - Elevating privileges to deploy system updates

**False Positive - Inaccurate Data**

- **Data** contained in the incident details is inaccurate
    - Wrong user account, IP, etc.
    - Analytics rule may need tuning

**False Positive - Incorrect Alert Logic**

Microsoft Sentinel **Analytics rules** alert you when suspicious activity arises within your network. Recognizing that no analytics rule is flawless, it's inevitable that you'll encounter false positives requiring attention.

Some **false positives** can occur due to some common activities, such as the following:

- Routine activities performed by certain users, often service principals, exhibit patterns that appear suspicious
- Purposeful security scanning originating from recognized IP addresses being flagged as malicious
- A rule designed to exclude private IP addresses may inadvertently include some internal IP addresses that aren't private

Answer the questions below

> You investigate an incident and conclude that it is due to red team activities. What is your closure classification?
> 

benign positive

> How do you eliminate a false positive without modifying the analytics rule?
> 

automation rule

> What do you classify an actual threat as?
> 

true positive

### Task 7 - Lab Instructions

Accessed the labs.

### Task 8 - Lab-05: Investigate Incidents

**Lab scenario:** As a **SOC LVL 1 Analyst**, you need to start **triaging and investigating the incidents**. You will:

- First, review open incidents and **take ownership**
- Then, **investigate** the **incident**
- Finally, **escalate** the incident to SOC LVL 2 for **in-depth investigation** and **threat hunting**

**Step 1: Investigate Incidents - Take Ownership**

- Go back to your Microsoft Sentinel workspace's **Incidents** page under **Threat management**.
- You may see a prompt directing you to Defender. **Refresh** the browser page to continue in the Azure portal
- You should see multiple **open** and **new** incidents generated by Azure Sentinel and Microsoft Defender XDR. Microsoft Defender XDR has generated duplicate incidents and these can be ignored.
- Select each unique, open incident and **review** their **incident descriptions** on the right pane.
- You decide to **take ownership** of a **Solorigate Network Beacon** incident. To take ownership, use the right details pane and **assign the incident** to your lab user.
- Also, update the **Status** from **New** to **Active**.

**Step 2: Investigate Incidents - Incident Details**

- Now that we have taken ownership of this incident, let's proceed with reviewing the **Incident details.**
- Click **View full details** to get to the **Incident details** page.

To review any work performed on this incident, click on the **Activity log** tab to see the details. Notice our recent changes listed there while taking ownership of the incident.

- Review the alerts for this incident using the **Incident timeline** in the middle section.
- Select one of the alerts ****in the timeline and review the information on the ****flyout ****menu shown.
- Remembering the **event/alert/incident** concepts discussed in Task 2, note that this information is about an individual alert ****that contributes to this incident.
- Now, let's peek at the actual event ****data that triggered this alert by clicking **"Link to LA**".

This will open up the **Logs** pane in the context of the incident details so you can investigate the events of the selected alert without leaving the page.

Notice the **IP Address entity** in the logs. Let's further investigate this entity. Close the Logs pane to reveal the **Entities** section next to the Incident timeline.

Selecting the IP entity will reveal **Geolocation information** on the right pane for this IP.

At this point, we have enough evidence to conclude that this incident needs to be escalated to SOC LVL 2 Analysts for further **investigation** and **threat hunting**.

**Step 3: Escalate Incident to SOC LVL 2 for Threat Hunting**

• Before escalating this incident for further investigation, **creating a task** for the SOC LVL 2 Analyst is a good idea.
• Create a **task** for **threat hunting** and click **Save**.
• Finally, using the left pane, **assign** the incident to the **SOC LVL 2 Analysts** group.Answer the questions below

- Create a **task** for **threat hunting** and click **Save**.
- Finally, using the left pane, **assign** the incident to the **SOC LVL 2 Analysts** group.

![User profile photo.](https://tryhackme.com/_next/static/immutable/media/avatar.0ujcpx05v85k0.svg)

**Answer the questions below**

> What is the MITRE Tactics classification for Solorigate incidents?
> 

command and control

> Investigate the incident "Sign-ins from IPs that attempt sign-ins to disabled accounts". What is the IP entity involved in this incident?
> 

175.45.176.99

> Check out this IP's geolocation. What is the country?
> 

Korea

> Now, dive back into the alert logs for this incident. Which disabled account was targeted by attackers?
> 

[johns@m365x816222.onmicrosoft.com](mailto:johns@m365x816222.onmicrosoft.com)

Correct Answer

> How many login attempts were there for this disabled account?
> 

4

### Task 9 - Conclusion

We learnt: 

- Describe what **events, alerts**, and **incidents** are
- Identify different sections of the incidents and Incident Details pages
- Take ownership of incidents
- Investigate the incidents as SOC LVL 1 Analyst
- Close the incidents with the right classification
- If needed, escalate the incident to SOC LVL 2 Analysts for deeper investigation and hunting
