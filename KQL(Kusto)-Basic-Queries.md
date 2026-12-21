# KQL (Kusto): Basic Queries

### Task 1 - Introduction

**Learning Objectives**

- Understanding the difference between SQL and KQL
- How to use the **where** operator to find suspicious events
- How to use the **search** and **summarize** operators
- Using the **let** statement to declare variables

### Task 2 - SQL and KQL Comparison

**SQL to KQL Comparison Sheet**

| **Category** | **SQL** | **KQL** |
| --- | --- | --- |
| Select data from a table | **SELECT * FROM table_name** | **table_name** |
| Select data from a table | **SELECT column1, column2 FROM table_name** | **table_name | project column1, column2** |
| Aggregation/ Grouping | **SELECT DISTINCT column FROM table_name** | **table_name | summarize by column** |
| Aggregation/ Grouping | **SELECT AVG(column1), SUM(column2) FROM table_name** | **table_name | summarize AvgColumn1=avg(column1), SumColumn2=sum(column2)** |
| Aggregation/ Grouping | **SELECT COUNT(\*) FROM dependencies GROUP BY name HAVING COUNT(\*) > 3** | **table_name | summarize Count = count() by name | where Count > 3** |
| Select data from a table | **SELECT TOP 10 * FROM table_name** | **table_name | take 10** |
| Filtering data | **SELECT * FROM table_name WHERE condition** | **table_name | where condition** |
| Top n by measure | **SELECT * FROM table_name ORDER BY column** | **table_name | order by column asc** |
| Top n by measure | **SELECT TOP 10 * FROM table_name** | **table_name | top 10 by *** |
| Join | **SELECT * FROM table1 INNER JOIN table2 ON table1.column = table2.column** | **table_name | join kind=inner table2 on $left.column == $right.column** |
| Select data from a table | **SELECT name, resultCode FROM dependencies** | **table_name | project name, resultCode** |
| Subquery | **SELECT column1 FROM (SELECT * FROM table_name) AS subquery** | **let subquery = table_name; subquery | project column1;** |
| Comparison operator (date) | **SELECT * FROM dependencies WHERE timestamp > getdate()-1** | **table_name | where timegenerated > ago(1d)** |

**Answer the questions below**

> What is the purpose of the query "table_name | where condition"?
> 

Filtering data

### Task 3 - Using the Where and Sort Operators

The **`where`** operator filters logs based on specific conditions. It allows you to selectively retrieve rows from a table that meet certain criteria, making it an essential tool for narrowing down the scope of your analysis. Conditions with the **`where`** operator can include comparison operators (e.g., equals, not equals, greater than, less than), logical operators (e.g., AND, OR), and even functions (e.g., `startswith()`, `contains()`).

```bash
SecurityEvent
| where TimeGenerated > ago(3h)
```

This query will give an output of all the security events in the past 3 hours.

```bash
SecurityEvent
| where Computer == "[DC11.na.contosohotels.com](http://dc11.na.contosohotels.com/)"
```

The query below returns all the security events associated with the computer defined. Since no duration is determined, it uses the time range value at the top of the query editor (24 hours).

The `sort` operator arranges the rows of the output table in a specific order based on one or more columns, either ascending or descending. A similar operator is the `order by` operator, which is essentially an alias for the `sort by` operator and is used for the same purpose.

```bash
SecurityEvent
| where EventID == 4625
| sort by Account asc
```

The query below retrieves failed logon attempts from the **SecurityEvent** table, filters them by event ID, and sorts the output by the account column in ascending order.

```bash
ProtectionStatus
| where TimeGenerated > ago(1h)
| where ThreatStatus != "No threats detected"
| sort by Computer desc
```

The query below retrieves machines with potential malware detected from the **ProtectionStatus** table and sorts them by computer in descending order. The first `where` filters the logs by the TimeGenerated column, in this case, 1 hour ago, while the second `where` filters the **ThreatStatus** column with the entry "No threats detected". Scroll to the side for more column details.

**Answer the questions below**

> What default time range value is used if no duration is defined within a query?
> 

Last 24 hours

> On the "Using the "Order By" Operator to Sort a Query Output" query, what column is the output arranged by?
> 

ProcessName

### Task 4 - Using the Search Operator

The `search` operator allows you to search `for` data across multiple tables and/or columns. However, it is less efficient when compared to the `where` operator. Despite its inefficiency, the search operator is useful when you are unsure of which table or column to filter for granular search.

```bash
search in (SecurityEvent, SecurityDetection, SecurityAlert) "error"
```

The below query will search for the word "error" within the **SecurityEvent** , **SecurityDetection** , and **SecurityAlert** tables.

**Answer the questions below**

> What operator can you use if you're unsure which table or column to filter?
> 

search

> What suffix do custom logs have?
> 

_CL

### Task 5 - Using Let Statement for Declaring Variables

The `let` statement is a utility query used to declare variables based on expressions or functions. It can be used for further analysis since the variables can be reused. It enables you to break up a complex expression into multiple parts.

`let VariableName = Expression;`

- **let:** The keyword indicating the start of the let statement.
- **VariableName**: Name of the variable defined.
- **Expression**: The expression used to define the variable’s value.

```bash
let threshold = 1000;
Perf
| where CounterValue > threshold
| order by CounterValue asc
```

The below query sets a **threshold** value of 1000. It then selects the performance table where the **CounterValue** is greater than this threshold and returns the result in ascending order.

```bash
let timeOffset = 7d;
let discardEventID = 4688;
SecurityEvent
| where TimeGenerated > ago(timeOffset * 2) and EventID != discardEventID
```

Here, we query the **SecurityEvent** table based on the time offset in this example, finding the security events for the past 14 days and exempting event ID 4688.

**Answer the questions below**

> Which operator can you use to declare variables?
> 

Let

### Task 6 - Using Time Functions

Here are some commonly used time functions:

- `now()`: This function returns the current UTC date and time when the query is executed.
- `ago()`: This function is used to specify a time frame relative to the current time.
- `startofday()`: This function returns the start of the day (00:00:00) for a given timestamp. For instance, `startofday(ago(1d))` returns the start of the day one day ago.
- `endofday()`: This function is similar to `startofday()`, but it returns the end of the day (just before midnight) for the specified datetime value.
- `datetime()`: This function is used to represent a point in time, typically expressed as a date and time of day. For instance, `datetime(2020-12-31 23:59:59)` represents the specified date and time.
- `startofmonth()`: This function returns the start of the month (00:00:00) for a given timestamp. For example, `startofmonth(datetime("2023-11-15T12:00:00"))` returns the start of the month for November 2023.

```bash
WindowsFirewall
| where TimeGenerated >= startofday(ago(1d)) and TimeGenerated < startofday(now())
```

The below query filters the **WindowsFirewall** table to return only the records generated within the last 24 hours, but only up to the start of the current day. Essentially, it retrieves firewall events that occurred during the previous day.

```bash
Operation
| where TimeGenerated > ago(14d)
| where OperationStatus == "Warning"
| take 100
```

The query below retrieves up to 100 records from the `Operation` table, where the operation status is "Warning" within the last 14 days.

**Answer the questions below**

> On the "Defining a Specific Time Range Within a Query" query, what event ID are we looking for?
> 

4625

> Which time function returns the current UTC date and time when the query is executed?
> 

now()

### Task 7 - Using the Summarize and Render Operator

The `summarize` operator is used to aggregate security logs. As its name implies, it helps security analysts determine how the results are shown when identifying patterns, trends, and anomalies, which in turn helps generate actionable insights. The summarize operator organizes rows with similar values in the columns specified and calculates the aggregate for each of those columns.

```bash
SecurityEvent
| summarize EventCount = count() by EventID
```

The query below counts the number of security events by their respective EventIDs.

```bash
SecurityEvent
| where TimeGenerated > ago(3days)
| where EventID == 4648
| summarize count() by Process, Computer, AccountType
```

This query searches the security event table for the past three days, where the event with ID 4648 occurred: "A login was attempted using explicit credentials." It returns the count, Process, Computer, and Account type.

The `render` operator is mainly used to visualize query results. It doesn't alter the output but instead creates a visual representation of the result within the query output. A few important things to keep in mind about the render operator are:

- It must be the last operator in your KQL query.
- The query results should be in a single tabular data stream format.
- Supports various chart types:
    - Bar chart
    - Column chart
    - Pie chart
    - Area chart
    - Scatter chart
    - Time chart

```bash
SecurityEvent
| summarize count() by Computer
| render piechart
```

The query uses the summarize operator to count the number of security events logged by the computer using the **SecurityEvent** table and the render operator to visualize the query results as a pie chart.

```bash
Perf
| where CounterName == "Disk Read Bytes/sec"
| summarize AvgValue = avg(CounterValue) by bin(TimeGenerated, 1h)
| render barchart
```

**Answer the questions below**

> Does the render operator have to be the last operator in your KQL query? (Yea/Nay)
> 

Yea

> On the "Using Summarize To Output the Count of Different Columns" query, which columns are summarized?
> 

Process, Computer, AccountType

### Task 8 - Lab Instructions

Joined lab

### Task 9 - Lab-01: Investigate and Identify

Lab scenario: Your initial assignment is to investigate any suspicious activity.

- First, identify the user account
- Then, review authentication events
- Finally, recommend remediations

Step 1: **Run a KQL Query to Search for Security Events Related to the User Account**

- Log in to the Azureusing your lab credentials (make sure you first logged out of any previous lab account).
- Search for **Log Analytics workspaces** in the top search bar.
- Select the available Log Analytics workspace.
- Click on **Logs** on the left side menu.
- Close the pop-up box to see the query editor.
- If it is available to you, change the mode to KQL on the far right. Otherwise, you can skip this step.
- Type in the following query.

```
SecurityEvent_CL
| where Account_s contains_cs "timadmin"
```

- Review the output to see all events by the "timadmin" account. Scroll to the **Activity_s** column and review the different activities on the account for suspicious events.

**Step 2: Examine the User Account’s Authentication Events to Pinpoint Any Suspicious Login Attempts**

- In the query editor, run the following query to see only the authenticator events.

```bash
SecurityEvent_CL
| where Account_s contains_cs "timadmin"
| where Activity_s contains "logged on" or Activity_s contains_cs "logged off"
```

• Click the **Time range** tab ****to add a custom time frame for broader coverage.
• Click on the expandable icon on any event to see more details about it. 
• Additionally, run the query with the summarize and order by operator to see the log-on and log-off counts by machine, helping to identify which machine may have been compromised.

```bash
SecurityEvent_CL
| where Account_s contains_cs "timadmin"
| where Activity_s contains_cs "logged on" or Activity_s contains_cs "logged off"
| summarize count() by Computer
| order by Computer
```

Finally, you can generate an incident report based on your findings and recommend remediation based on the investigation.

**Recommendations**
1. Requesting Tim to reset his admin credentials and ensure a complex password is used.
2. Review Tim's access to critical workloads.
3. Scan the workloads for malware.
4. If in doubt, Tim's account should be disabled to ensure no access to critical workloads. 

**Answer the questions below**

> What is the event ID for the logged off event?
> 

4634

> What event can be seen in the security log for timadmin relating to special privileges?
> 

4672 - Special privileges assigned to new logon

> What is the count of log on and log off events for DC10 by timadmin in the last 7 days?
> 

21

> What is the authentication package name for timadmin's successful login?
> 

Kerberos

### Task 10 - Conclusion

- Know the key difference between SQL and KQL
- Understand how to use the **Where**, **Sort**, **Summarize** and **Render** operators
- Understand how to use the **Search** operator to find specific terms
- Understand how to use **Time** functions for wider coverage
- Understand how to use the **Let** statement when there is a need to declare variables
