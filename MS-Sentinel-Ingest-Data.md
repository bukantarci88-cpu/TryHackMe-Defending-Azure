# MS Sentinel: Ingest Data

### Task 1 - Getting Ready To Ingest Data

In Microsoft Sentinel, logs are sent to Log Analytics workspaces via data connectors. As a Microsoft Security Analyst, it is essential to know how to connect log data from different sources. The organization may have data from Microsoft and non-Microsoft resources as well as on-premise and network appliances.

### Task 2 - Data Connectors Introduction

Data connectors are used to connect log data to various data sources. As of this writing, several hundred data sources could send data to Microsoft Sentinel, and this number keeps growing each day. Hence, there are several hundreds of associating data connectors since these connectors are specific to the data sources, data types and data formats of the ingested log data. Microsoft Sentinel includes various data connectors for both Microsoft and third-party products to assist in onboarding your data. These data connectors are essential for integrating and ingesting data from various sources, such as Microsoft Defender, AWS, Cisco, etc., into Microsoft Sentinel, providing real-time threat detection and analysis.

<img width="1347" height="816" alt="image" src="https://github.com/user-attachments/assets/91a77696-f26b-49ec-8da7-ec2a59a23332" />


**Answer the questions below**

> Are data connectors specific to each data source?
> 

Yea

> Data connectors are available in how many ways?
> 

2

### Task 3 - Content Hub Introduction

Microsoft Sentinel **Content hub** is a place to centrally discover, install, enable, and manage out-of-the-box content and solutions for Microsoft Sentinel. It is usually the starting point for any Microsoft Sentinel administrator after the initial deployment.

Content hub provides:

- Centralized in-product search for solutions
- Single-step deployment
- Installation of out-of-the-box solutions and content in Microsoft Sentinel

Content hub can also be referred to as a Security Information and Event Management (SIEM) library that enables you to ingest data, monitor, alert, hunt, investigate, respond, and connect with different products, platforms, and services in Microsoft Sentinel.

<img width="1347" height="675" alt="image 1" src="https://github.com/user-attachments/assets/3b49c3a7-dde5-403f-bf5d-dc638a5bff67" />


**Content Source: Standalone vs. Solutions:** Microsoft Sentinel Solutions are packages of content, such as data connectors, workbooks, analytic rules, playbooks, etc., that fulfil an end-to-end product, domain, or industry vertical scenario in Microsoft Sentinel. We will explore the details of these content types in some upcoming rooms, but for now, we need to get a good grasp of how they are organized in Microsoft Sentinel.

Answer the questions below

> What are bundles of data connectors, workbooks, analytic rules, and playbooks called in Microsoft Sentinel?
> 

Solutions

> Content source can either be a Solution or?
> 

standalone

### Task 4 - Lab Instructions

Signed in with the **Username** and the **Temporary Access Pass** (a temporary password) from the **Credentials** tab.

### Task 5 - Lab-02: Install Content Hub Solutions

**Lab scenario:** Following the initial deployment of Microsoft Sentinel, you are tasked with **installing a Content hub solution**.

- First, make sure **Sentinel is enabled for the workspace**
- Then, you will install a **Content hub solution**
- Finally, you will **review** the results

**Step 1: Install a Content hub solution**

- Log in to [Azure portal]using your lab credentials (make sure you first logged out of any previous lab account)
- Go to **Microsoft Sentinel** and open the available workspace
- Under **Content management**, select **Content hub**

Search for solution: **Microsoft Entra ID**, select it and click **Install**

**Step 2: Review the results**

- Select the recently installed Content hub solution
- Review the Content hub **solution details** on the right pane
- Click **Manage** to see the **package details** for the Content hub solution
- Under **Content name**, click on **Microsoft Entra ID**
- Review the data connector **status**

 <img width="1058" height="790" alt="image 2" src="https://github.com/user-attachments/assets/59cd1295-eeb5-47f6-866f-dd61962bc28b" />


Answer the questions below

> What Content source type is Microsoft Entra ID?
> 

Solution

> What category is the Microsoft Entra ID?
> 

Identity, Security - Automation (SOAR)

### Task 6 - Connecting Data Connectors

To connect a data connector, the concept is to go to its **connector page** and follow the specific instructions for that connector.

The main sections to note are:

- **Description:** What the connector is
- **Data types:** **Log tables** that will be populated in the Log Analytics workspace once the connector is connected, i.e., types of log data
- **Instructions:**
    - **Prerequisites:** Permissions you need to have to connect the data
    - **Configuration:** Specific config steps for the connector

Answer the questions below

> Where can you find all the details about a connector?
> 

connector page

> In order to configure the Microsoft Entra ID data connector, what permissions are required on the Log Analytics workspace?
> 

read and write

### Task 7 - Lab-03: Connect and Configure a Data Connector

**Lab scenario:** Following the installation of the Content hub solution, you are tasked with **configuring data connectors**.

- First, you will install another Content hub solution: **Threat Intelligence (NEW)**
- Then, you will connect the **data connector**
- Finally, you will **review** the ingested **Threat Intelligence** data

**Step 1: Install the Threat Intelligence Content hub solution**

- Log in to [Azure portal] using your lab credentials (make sure you first logged out of any previous lab account)
- Go to **Microsoft Sentinel** and open the available workspace
- Under **Content Management**, Select **Content hub**
- Search for **Threat Intelligence** and select the solution named **Threat Intelligence (NEW)**
- Install the **Threat Intelligence (NEW)** Content hub solution

**Step 2: Connect the Threat Intelligence data connector**

• After the installation is complete, select **Manage** to **review** the deployed **Threat Intelligence** (TI) connectors

• Select the **Microsoft Defender Threat Intelligence** data connector and **open the connector page**. In the data connector list, it is now called **Microsoft Threat Intelligence**

• **Review** the data connector's status to ensure it is **connected**

• When the log data starts to flow, the **Last Log Received** will be updated (this might take 10-15min, but it's not required to wait for it)

• Once the connection is established, **the data type icon will turn to green**, indicating that the corresponding **log table** is populated and now contains data in the Log Analytics workspace

 <img width="1352" height="883" alt="image 3" src="https://github.com/user-attachments/assets/ec2e0b7d-84c1-4cc2-ab39-005ff1558d6c" />


Answer the questions below

> What does the Microsoft Defender Threat Intelligence (MDTI) connector import?
> 

Indicators of Compromise

> Can threat indicators include IP addresses and domains? (Yea/Nay)
> 

Yea

### Task 8 - Conclusion

After completing this room, you should better understand what a **Content hub** solution is and what **Data connectors** are.  

- Describe what **Content hub** solutions and **Data Connectors** are
- Install a **Content hub** solution
- Connect and configure a **Data connector**
- Confirm the connection results by reviewing **ingested logs**
