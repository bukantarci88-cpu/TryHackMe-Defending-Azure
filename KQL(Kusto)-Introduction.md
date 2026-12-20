# KQL (Kusto): Introduction

### Task 1 - Introduction

This room aims to provide you with the fundamental knowledge and skills necessary to use Kusto Query Language (KQL) for security analysis within MS Sentinel Log Analytics workspace.

### Task 2 - Overview of Microsoft Sentinel

MS Sentinel is a cloud-native Security Information and Event Management (SIEM) solution enabling security administrators to better detect, investigate, and respond to security threats across their enterprise environment. Sentinel is built on top of Azure, providing a centralized platform for security monitoring, log collection, threat detection, response, and investigation. It is not only a SIEM solution but also a Security Orchestration, Automation, and Response (SOAR) solution, which enhances its capabilities.

**Integration With Microsoft Services**

- **Microsoft Entra ID:** Sentinel integrates with Entra ID for identity protection, identity and access management, and threat detection. You will be able to monitor user activities, filter audit logs, identify suspicious login attempts, and enforce conditional access policies if configured
- **Microsoft Defender:** When Sentinel is integrated with Microsoft's Defender suite, it expands its threat detection capabilities to several Azure resources, such as lab machines, databases, and containers. This integration allows MS Sentinel to use Defender's advanced threat protection features for a more comprehensive security analysis. For instance, collecting endpoint security logs to detect and isolate devices with malware or even initiate an automated response
- **Azure Logic Apps:** Sentinel can leverage Azure Logic Apps to automate response and remediation workflows. This enables the harmonization of complex responses across different services when a threat is detected
- **Azure Monitor:** Integrating Azure Monitor with Sentinel allows the ingestion of metrics and logs from various Microsoft services, generating comprehensive security insights and analytics

**Integration With Third-Party Services**

- Syslog integration: Syslog is a widely used standard for transmitting logs. Sentinel can ingest security data from various devices, servers, and applications that support the Syslog format, providing flexibility when integrating with a wider range of security logs
- **REST API integration:** Sentinel offers an alternative through REST API for security solutions not covered by built-in connectors. This option may require experts to build custom scripts or applications that interact with the service API to transmit data to Microsoft Sentinel

**Answer the questions below**

> In addition to being a SIEM solution, what else is Microsoft Sentinel?
> 

SOAR

> How does MS Sentinel support other security solutions that are not included in the built-in connectors?
> 

REST API Integration

### Task 3 - What Is KQL

A simple description of KQL would be that it is a:

1. **Security analysis language:** Used to filter, search, and analyze security logs and events.
2. **Powerful and flexible tool:** Used to run simple and complex queries to extract detailed security insights.
3. **Tool for large datasets:** Optimized for handling massive amounts of security logs.
4. **Tool built-in for Microsoft Sentinel:** Seamlessly integrated for data exploration and threat hunting.
5. **Tool used in other Microsoft services:** Such as Azure Data Explorer, Log Analytics, Azure Monitor, and Azure Sentinel.

**Example KQL Query**

```bash
Heartbeat
| summarize AggregatedHeartbeatCount = count() by Computer
| order by AggregatedHeartbeatCount desc
| take 10
```

**Explanation**

- This query retrieves data from the `Heartbeat` table, which typically contains information about the health and status of devices or systems within the organization.
- Then, the `summarize` operator aggregates the data by counting the number of heartbeats for each unique computer.
- The result is then outputted in descending order based on the aggregated heartbeat count.
- Finally, the `take` operator limits the output to the top 10 computers with the highest heartbeats.

**Answer the questions below**

> What initial service was KQL created for?
> 

Azure Data Explorer

> Analyze the example query from the task. How many computers will the query return?
> 

10

> What table is the example query retrieving its data from?
> 

Heartbeat

### Task 4 - KQL Concepts in Microsoft Sentinel

Functions and operators are symbols or keywords that carry out operations, such as performing specific tasks or calculations on ingested logs. They are used to manipulate, aggregate, filter, transform, or analyze data and are usually invoked by name or customized parameters.

**Examples**

`count()`, `sum()`, `avg()`, `where()`, `parse()`

`==` - (equal to)

`!=` - (not equal to)

`<` - (less than)

`render`

`summarize`

`|` - (Pipeline)

```bash
SecurityEvent
| where TimeGenerated >= ago(3h) and TargetUserName == "JBOX00$"
| project TimeGenerated, Account, Activity, Computer
| sort by TimeGenerated desc
```

**Explanation**

`SecurityEvents` - The table to query.

`where TimeGenerated >= ago(3h) and TargetUserName == "JBOX00$"` - This expression checks if the time column value is within three hours and the user account name is equal to **JBOX00$**.

`project TimeGenerated, Account, Activity, Computer` - This expression outputs the selected columns.

`sort by TimeGenerated desc` - This expression arranges the output in a descending order.

**Answer the questions below**

> What operator can be used to output results in graphical form?
> 

render

> What operator can be used to filter a specified table based on specified conditions?
> 

where

> What user account name was queried in our second example query above?
> 

JBOX00$

### Task 5 - KQL Statement Structure

```bash
SecurityEvent
| where TimeGenerated > ago(1d)
| summarize EventCount = count() by Computer
| order by EventCount desc | limit 10
```

**Explanation**

- **Data source:** The data source specifies the table from which you want to retrieve data.
    - `SecurityEvent`- Specifies the table from which data will be retrieved.
- **Conditions:** They are used to perform specific actions on data.
    - `| where TimeGenerated > ago(1d)` - Filters the data to include only events that occurred within the last 24 hours `ago(1d)`). This ensures that only recent events are analyzed.
    - `| summarize EventCount = count() by Computer` - Aggregates the filtered events by the `Computer` column and counts the number of events for each device.
- **Output:** This defines how you want to view the output result.
    - `| order by EventCount desc` - Sorts the aggregated data by the `EventCount` column in descending order `desc`).
    - `| limit 10` - Limits the output to the top 10 devices with the highest number of security events.

**Answer the questions below**

> What is the name of the table queried in our example query?
> 

SecurityEvent

> Analyze the example query from the task. What does the query aggregate per computer?
> 

EventCount

### Task 6 - KQL Use Cases

Here are some technical KQL use cases in Microsoft Sentinel:

- **Investigating security incidents:** You can use KQL to analyze security alerts, identify the root cause of incidents, and investigate attack timelines by querying relevant logs.
- **Hunting for malware:** KQL queries can be used to detect anomalies and search for suspicious malware-related activities, such as malicious file downloads, unusual registry changes, or network manipulations.
- **Detecting lateral movement:** KQL can identify suspicious user logins from different devices or locations, which may indicate unauthorized access and lateral movement within your network.
- **Monitoring user activity:** As a security analyst, you can review login attempts, access patterns, and privileged user activity using KQL queries, which can help detect account misuse or compromises.
- **Security operations automation:** Security admins can automate security operations and incident response by integrating KQL queries into workflows and triggering alerts, notifications, or remedial actions based on query results.
- **Alerting:** In Microsoft Sentinel, custom alerts can be created using KQL queries to inform you of possible security events by specifying particular criteria in the query. Also, an alert rule can be created within KQL from a query.
- **Log analysis and reporting:** Additionally, you can use KQL queries to extract and analyze security logs, creating custom reports to determine your current security posture, usage and performance metrics, compliance requirements, and threat trends.

Answer the questions below

> What are we searching for in the SecurityEvent table on the first query?
> 

failed login attempts

> Which operator was used on the second query to streamline our search to a range of user accounts from the TargetUserName column?
> 

Contains

### Task 7 - Conclusion

We discussed MS Sentinel as a robust SIEM solution that enables organizations to easily identify, investigate, and respond to security threats. KQL, on the other hand, is an effective method of querying and analyzing security logs. When combined, they form a holistic security operations tool for securing modern digital infrastructure.
