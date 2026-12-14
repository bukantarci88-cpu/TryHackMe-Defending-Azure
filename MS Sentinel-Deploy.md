MS Sentinel - Deploy

### Task 1 - Getting Ready for Deployment

| **Azure Resource** | **Azure Service** |
| --- | --- |
| Something you do create ****in Azure | Something you do NOT create ****in Azure |
| An instance | It is always there, provided for you |
| Consumes either computing, networking, or storage | Gets added to a resource OR enabled ****for a resource |
| - | To provide additional functionality to that resource |
| E.g. Lab Machine, Azure Storage, Log Analytics workspace | E.g. Microsoft Sentinel, Azure Policy, Entra ID |

**Microsoft Sentinel Architecture**

The core component of MS Sentinel architecture is Log Analytics workspaces (LAWs). Essentially, a LAW is an Azure ***resource*** where the logs are stored. We will further look into LAW details in the following tasks; however, for now, we can say that the number of LAWs and how they are structured will determine the architecture of the Microsoft Sentinel environment.

When it comes to implementing Microsoft Sentinel, there are mainly three options:

- **Single Tenant - Single Log Analytics workspace**
    - **Central repo** for all logs across all resources
        - Central pane of glass
        - Consolidated logs
    - **Potential concerns:** Logs will travel across Azure regions. As a result of this:
        - **Bandwidth costs** due to logs travelling across regions
        - **Data governance issues** due to data residency requirements
- **Single Tenant - Multiple Log Analytics workspaces (Regional)**
    - In order to address the logs travelling across regions, regional LAWs ****can be created in different regions.
    - Although this might address bandwidth costs and data governance concerns, on the other hand, it will bring other concerns, such as:
        - No central pane of glass
        - Granular access control
        - Granular retention settings
- **Multi-Tenant**
    - If LAWs are not home tenants, then a multi-tenant architecture will be needed.
    - An example of this architecture would be cloud service providers.
        - I.e., when a security organization needs to monitor other organizations' Microsoft Sentinel deployments.

To recap, on a high level, the following considerations ****will shape your Microsoft Sentinel architecture and deployment options:

- Tenancy
- Compliance
- Region
- Access

**Answer the questions below**

> Is Microsoft Sentinel a resource or a service?
> 

service

> What is a potential concern due to logs travelling across the Azure regions?
> 

bandwidth costs

### Task 2 - Log Analytics Workspace

What Log Analytics workspaces are in Microsoft Sentinel:

1. **Data collection:** Log Analytics workspaces serve as centralized repositories where log data from different sources, such as security devices, servers, applications, and cloud services, can be aggregated. These sources include Azure services like Microsoft Defender for Cloud, Microsoft Entra ID, Azure Monitor, and non-Azure sources through agents or connectors.
2. **Data storage:** Log Analytics workspaces store the collected log data in a structured format, typically utilizing the Log Analytics data model. This model enables efficient querying and analysis of large volumes of data. The data is retained based on the configured retention settings, allowing for historical analysis and compliance requirements.
3. **Querying and analysis:** Users can leverage the Log Analytics query language, **Kusto Query Language (KQL),** to analyze the log data ****stored in the workspace. KQL provides a powerful and flexible way to query and manipulate data, enabling security analysts to identify patterns, anomalies, and potential threats within their environment.
4. **Visualization and reporting:** Log Analytics workspaces offer ****built-in visualization tools and dashboards ****to help users visualize query results and key metrics. These visualizations can aid in understanding the environment's security posture, detecting trends, and identifying areas that require attention.
5. **Integration with Microsoft Sentinel:** Log Analytics workspaces are tightly integrated with Microsoft Sentinel, Microsoft's cloud-native SIEM (Security Information and Event Management) solution. Microsoft Sentinel utilizes the data stored in Log Analytics workspaces to perform advanced threat detection, hunting, and investigation activities. Sentinel leverages machine learning, behavioral analytics, and threat intelligence to detect and respond to security threats in real-time.

Answer the questions below

> What does a Log Analytics workspace, where log data from different sources is aggregated, essentially serve as?
> 

Centralized repository

> How can we also refer to a Log Analytics workspace once Microsoft Sentinel is enabled on it?
> 

Microsoft Sentinel workspace

### Task 3 - How to Create a LAW

**Creating a Log Analytics Workspace**

1. In the Azure portal, search for **Sentinel** at the search bar and select **Microsoft Sentinel**.
    
    ![A search result for "sentinel" in the azure portal. The search results are categorized under "All" and "Services," with one service listed: "Microsoft Sentinel."](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/1055a9a1625f32cba18ffd38dc0badae.png)
    
2. Since there is no previously created Log Analytics workspace with Sentinel enabled, select **Create Microsoft Sentinel**.
    
    ![Microsoft Azure portal interface for Microsoft Sentinel. The screen shows that there are no Microsoft Sentinel instances currently displayed.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/c5fb6a9c7bb738b0fdb53229c572d9c4.png)
    
3. As mentioned earlier, creating a Microsoft Sentinel instance enables or adds the service ****to a LAW. First, we need to create a LAW instance by clicking **Create a new workspace**.
    
    ![Microsoft Azure interface for adding Microsoft Sentinel to a workspace. The screen indicates that no workspaces are found and provides an option to create a new workspace.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/443d3560682aabf4df92c933421464d5.png)
    
4. Provide the below details and click **Create + Review**, followed by clicking **Create**.
    - **Subscription:** Select the subscription available in the drop-down
    - **Resource Group:** Select the resource group available in the drop-down
    - **Name**: Name of LAW instance
    - **Region**: Azure region where the **ingested log data will reside**. This setting is significant as the organization might have certain data residency requirements. It is important to note that once created, the **region of a LAW cannot be changed**
        
        ![The "Create Log Analytics workspace" page in Microsoft Azure, which is used to set up a workspace for storing and querying log data.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/f3837c897f85978e022a4d964c757dd4.png)
        

**Adding Microsoft Sentinel to a Log Analytics Workspace**

1. Now, we can add Microsoft Sentinel ****to the previously created LAW by clicking the **Add** button at the bottom.
    
    ![Microsoft Azure portal showing the "Add Microsoft Sentinel to a workspace" page.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/3ae134fe71f3a478863678aeb9ad9f2f.png)
    
2. After a while, Microsoft Sentinel is ready to go.
    
    ![Microsoft Sentinel dashboard, showing the News & guides pane.](https://cdn-images.tryhackme.com/user-uploads/5efbaebdaaea011c857b438d/room-content/3f2fbb0992064727fc50a0b79cfb4bb7.png)
    
    **Answer the questions below**
    
    > What permissions do you need to enable Microsoft Sentinel?
    > 
    
    microsoft sentinel contributor
    
    > Do you need to have a Log Analytics workspace created before you can enable/onboard Microsoft Sentinel? (yea/nay)
    > 
    
    yea
    
    > While creating a LAW instance, which setting defines where the log data will reside?
    > 
    
    region
    

### Task 4 - Lab Instructions

Click the **Cloud Details** button. On the **Environment** tab, click the **Join Lab** button to deploy your lab environment. Click the **Open Lab** button to launch a new tab. This will direct you to the Microsoft Azure portal. Select the **Credentials** tab to view your login credentials required to access the Microsoft Azure portal. Sign in using your **Username** and **Password** from the **Credential** tab. Then click **Next** to continue. With the new Microsoft multifactor authentication enforcement, you will be required to set up MFA to sign in to the Microsoft Azure portal. Click **Next** to configure MFA using your preferred method. By clicking on **I want to set up a different method** you can see all available MFA options.

The default authentication method is to use the free Microsoft Authenticator app. If it is installed on your mobile device, select Next and follow the prompts to add this account. If you don't have it installed, a link is provided to download it. Complete the authentication process to sign in to the Microsoft Azure portal.

### Task 5 - Lab-01: Deploy Microsoft Sentinel

**Role:** You are logged in with the following Azure job function role assignments:

- [Log Analytics Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/analytics#log-analytics-contributor)
- [Microsoft Sentinel Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security#microsoft-sentinel-contributor)

**Lab scenario:** A SIEM product needs to be utilized as part of organizational security policies. Your initial assignment is to onboard Microsoft Sentinel for the organization. You will:

- First, create a **Log Analytics workspace**.
- Then, enable/onboard **Microsoft Sentinel** to that workspace.

**Step 1: Create a Log Analytics Workspace (LAW)**

- Log into the [Azure portal](https://portal.azure.com/) using your lab credentials (make sure you first logged out of any previous lab account).
- Using the top search bar, search for "**Sentinel**" and select "**Microsoft Sentinel**" in the dropdown.
- Click **Create Microsoft Sentinel.**
- On the **Add Microsoft Sentinel to a workspace** page, click **Create a new workspace**.
- Create a **Log Analytics workspace (LAW)** instance with the following values (your values might differ from the below screenshot):
    - **Subscription:** Az-Subs-Sentinel-Labs
    - **Resource Group:** rg-sentinel-lab-AZURE_LAB_ID
    - **Name:** law-AZURE_LAB_ID
    - **Region:** East US
- Click **Review + Create** followed by **Create** again.
- Wait for the LAW deployment.
- Confirm that the new LAW is listed on the **Add Microsoft Sentinel to a workspace** page (you might need to refresh).

**Step 2: Add Microsoft Sentinel to the workspace**

- Select recently created **LAW**, and click **Add**.
- Wait for Microsoft Sentinel to be added to the LAW.
- Click **OK** after the **Microsoft Sentinel free trial activated** message.
- Browse through the **Get Started** page to get an idea of what's to come next.
- Go to `General -> Overview` on the left hand side to see the tiles - **Incidents**, **Data**, **Automation** and **Analytics**.
- Confirm that no **data connectors** or **incidents** have been ****found yet, as this is a brand-new deployment.

**Answer the questions below**

> Is every Log Analytics workspace a Microsoft Sentinel workspace? (Yea/Nay)
> 

Nay

> What do you need to create before enabling or onboarding Microsoft Sentinel?
> 

Log analytics workspace

### Task 6 - MS Sentinel Roles and Permissions

- **Microsoft [Sentinel Reader](https://learn.microsoft.com/en-ca/azure/role-based-access-control/built-in-roles#microsoft-sentinel-reader)**
    - View ****data, incidents, workbooks, and other Microsoft Sentinel resources
- **Microsoft [Sentinel Responder](https://learn.microsoft.com/en-ca/azure/role-based-access-control/built-in-roles#microsoft-sentinel-responder)** (in addition to the above **Sentinel Reader**)
    - Manage incidents
- **Microsoft [Sentinel Contributor](https://learn.microsoft.com/en-ca/azure/role-based-access-control/built-in-roles#microsoft-sentinel-contributor)** (in addition to the above **Sentinel Responder**)
    - Install/Update solutions from the Content hub.
    - Create and edit workbooks, analytics rules, and other Microsoft Sentinel resources
- **Microsoft [Sentinel Playbook Operator](https://learn.microsoft.com/en-ca/azure/role-based-access-control/built-in-roles#microsoft-sentinel-playbook-operator)**
    - List, view, and manually run playbooks
- **Microsoft [Sentinel Automation Contributor](https://learn.microsoft.com/en-ca/azure/role-based-access-control/built-in-roles#microsoft-sentinel-automation-contributor)** (not for user accounts)
    - Allows Microsoft Sentinel to add playbooks to automation rules

Answer the questions below

> You are an incident responder who needs to manage incidents, such as assigning and dismissing them. Which role do you need?
> 

Microsoft Sentinel Responder

> You are a security engineer, and you are tasked with enabling pre-packaged Solutions from Content Hub. Which role do you need?
> 

Microsoft Sentinel Contributor

> You are the CISO of the organization. You need visibility into Sentinel data, but you don't directly manage the Sentinel environment. Which role do you need?
> 

Microsoft Sentinel Reader

### Task 7 - MS Sentinel Settings

Given that Microsoft Sentinel is an Azure service add-on to Log Analytics workspace, while working with Sentinel, there will be two sets of settings that you need to maintain.

- **Microsoft Sentinel settings**
- **Log Analytics workspace settings**

**Data Retention**. It is also important to note that Microsoft Sentinel is billed based on the **volume of data ingested** for analysis. These two tie together, and there is a correlation between them, i.e., the more data you have or keep in the Log Analytics workspace the more relevant and accurate threat analysis you can perform. Microsoft Sentinel settings can be found at `Microsoft Sentinel > Select the workspace > Configuration > Settings`. To modify **Data Retention**, we need to go to **Workspace settings** since data is stored in the underlying Log Analytics workspace ****for Microsoft Sentinel. **Data Retention** settings are tucked into **Usage and estimated costs** under **Settings**.

Answer the questions below

> How many sets of settings are there for Microsoft Sentinel?
> 

2

> Can Data Retention settings be found under Microsoft Sentinel workspace settings?
> 

Yea

> Under which subcategory of settings are the Data Retention settings tucked in?
> 

Usage and estimated costs

### Task 8 - Conclusion

In this room, we have looked into Microsoft Sentinel's initial deployment concepts and prerequisites. As for hands-on practice, in the lab, we have deployed:

- **Log Analytics workspace**
- **Microsoft Sentinel**
