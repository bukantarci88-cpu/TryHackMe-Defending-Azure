# Defending Azure:  MS Sentinel: Just Looking

### Task 1 - Deploy Microsoft Sentinel Challenge Workspace

**Scenario:** You are a SOC Analyst and/or SIEM practitioner or maybe a Cloud Security Engineer. What we know is that **incidents have been fired** in Microsoft Sentinel, and you have been called to the task. Can you handle these incidents?

In this challenge, as a SOC Analyst, you will be investigating incidents and their corresponding analytics rules.

Let's get you into the lab.

1. In the **Cloud Details** modal, click **Join Lab**. Your username and Temporary Access Pass (TAP) appear there.

2. Open a private browser window, go to [https://portal.azure.com](https://portal.azure.com/) and sign in with the username and TAP.

3. Search for **Microsoft Sentinel** and select your lab workspace. Its name starts with `law-lab-`.

![](https://cdn-images.tryhackme.com/user-uploads/6acc8cb3cbf797824777c070/room-content/6acc8cb3cbf797824777c070-1797847633817.png)

### Task 2 - Logs Ready, Steady, Go!

Before starting the challenge, confirm that logs have been ingested successfully.

**Note**: Set the time range to **Last 7 days** before you count rows. The logs were ingested when your lab was built, which can be up to a day before you joined, so **Last 24 hours** may not show every row.

**Answer the questions below**

> What's the row count for SigninLogs_CL table?
> 

930

> What's the row count for AuditLogs_CL table?
> 

58

> Key combination for running KQL queries in Query Editor?
> 

Shift + Enter

### Task 3 - Analytics

With the logs in place, we need the detection mechanism that fires up the incidents used in this challenge. This detection mechanism is no other than our good old **Analytics Rules**. Confirm that the rules are deployed by navigating to:

**`MS Sentinel > Configuration > Analytics`**

![](https://cdn-images.tryhackme.com/user-uploads/6acc8cb3cbf797824777c070/room-content/6acc8cb3cbf797824777c070-1797847633789.png)

**Answer the questions below**

> MITRE ATT&CK sub-technique for rule: Account Created and Deleted in Short Timeframe
> 

T1078.004

> Rule frequency (in hrs) for rule: Attempts to sign in to disabled accounts
> 

1

> ResultType filter in rule: Explicit MFA Deny
> 

500121

> AppDisplayName filter in rule: Brute force attack against Azure Portal
> 

Azure Portal

> Category filter in rule: Privileged Role Assigned Outside PIM
> 

RoleManagement

### Task 4 - Incident #1: Account Created and Deleted in Short Timeframe

To confirm that threat detection worked, navigate to the Incidents blade to see that the incidents fired up and are ready to be investigated.

**`MS Sentinel > Threat management > Incidents`**

![](https://cdn-images.tryhackme.com/user-uploads/6acc8cb3cbf797824777c070/room-content/6acc8cb3cbf797824777c070-1797847633767.png)

Investigate the accounts created and deleted in a short timeframe incident to answer the following questions.

**Answer the questions below**

> How many accounts were created and deleted in a short time frame?
> 

5

> Which entity deleted these accounts?
> 

thmMultiTenantApp

> Tactic for this incident?
> 

Initial Access

> Workflow Id involved in this incident?
> 

b3f33fbcc5a541dc803a9b9bb7a5105f

> UPNSuffix
> 

[tryhackmelabs.onmicrosoft.com](http://tryhackmelabs.onmicrosoft.com/)

### Task 5 - Incident #2: Attempts to Sign in to Disabled Accounts

`MS Sentinel > Threat Management > Incidents`

**Answer the questions below**

> What's the IP Address involved in this incident?
> 

181.214.151.205

> IP Geolocation (City)
> 

Miami

> Disabled account?
> 

[marcus@tryhackmelabs.onmicrosoft.com](mailto:marcus@tryhackmelabs.onmicrosoft.com)

> ResultType filter in rule?
> 

50057

### Task 6 - Incident #3: Explicit MFA Deny

MS Sentinel > Threat Management > Incidents

**Answer the questions below**

> Tactic for this incident?
> 

Credential Access

> How about its technique?
> 

Brute Force

> What's the error code when MFA is denied?
> 

500121

> What's the name of the Access Policy that triggered this MFA during authentication?
> 

Security Defaults

> Which authentication method was used for this MFA?
> 

Mobile app notification

> Browser version of the device initiated this authentication?
> 

125.0

> How many entities are mapped in this incident?
> 

2

### Task 7 - Incident #4: Privileged Role Assigned Outside PIM

MS Sentinel > Threat Management > Incidents

**Answer the questions below**

> Which UPN escalated Marcus' privileges?
> 

[breakglass@tryhackmelabs.onmicrosoft.com](mailto:breakglass@tryhackmelabs.onmicrosoft.com)

> Which privileged role has been assigned to Marcus?
> 

Privileged Role Administrator

> In which source table has this privilege escalation been logged?
> 

AuditLogs_CL

> Which other user has been a target?
> 

[usr-24052103@tryhackmelabs.onmicrosoft.com](mailto:usr-24052103@tryhackmelabs.onmicrosoft.com)

> What's the initiating IP Address?
> 

2.59.157.197
