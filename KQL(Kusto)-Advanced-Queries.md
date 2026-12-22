# KQL (Kusto): Advanced Queries

### Task 1 - Introduction

**Learning Objectives**

- How to use the join operator
- How to use the union operator
- How to use the project operator
- How to use the extend operator
- How to create parsers and use the parse operator

### Task 2 - Using the Join Operator

The KQL `join` operator enables you to create a new table with values by combining the rows of two tables and matching the specified columns from each table. KQL join works similarly to SQL join; security administrators can pair rows from one table with rows from another table using specific columns. When combining tables, you can use different types of join operators (flavors) to define your desired output.

```bash
LeftTable | join [JoinFlavor] (RightTable) on Attributes
```

| **Join Flavor** | **Output Records** |
| --- | --- |
| `kind=leftanti, kind=leftantisemi` | This join flavour returns all the records from the left table that don't have matching values from the right. |
| `kind=rightanti, kind=rightantisemi` | This join flavor returns all the records from the right table that don't have matching values from the left. |
| `kind unspecified, kind=innerunique` | This join flavor returns rows with matching values in the specified columns, ensuring that only unique combinations are included in the result. |
| `kind=leftsemi` | Returns all the records from the left table that have matching values from the right. |
| `kind=rightsemi` | This join flavor returns all the records from the right table with matches from the left. |
| `kind=inner` | This join flavor returns a row in the output for every combination of matching rows from left and right. |
| `kind=leftouter` | Returns all the records from the left table and only matching values from the right table. |
| `kind=fullouter` | Returns all the records from both tables. Unmatched cells contain nulls. |
| `kind=rightouter` | This join flavor returns all the records from the right table and only matches the ones from the left. |

```bash
SecurityEvent
| where EventID == 4625
| summarize FailedLogins = count() by Computer
| join kind=inner (
Heartbeat
) on Computer
| project Computer, FailedLogins, ComputerEnvironment
```

The query below joins the **SecurityEvent** and **Heartbeat** tables, matching the computer column. It then finds the number of failed login attempts per computer and outputs the computer name, failed logon count, and environment type.

```bash
SecurityEvent
| join kind=rightanti (
Heartbeat
) on Computer
| project TimeGenerated, Computer, ComputerIP, ComputerEnvironment
```

This query retrieves the computers from the **Heartbeat** table that do not have a matching event in the **SecurityEvent** table.

```bash
VMComputer
| project Computer, AzureImageOffering, BootTime, TimeGenerated
| join kind=rightouter (
VMConnection
| where Computer == "[SQL01.na.contosohotels.com](http://sql01.na.contosohotels.com/)"
| project Computer, TimeGenerated, RemoteIp, RemoteCountry, ProcessName
) on Computer
| project Computer, TimeGenerated, AzureImageOffering, RemoteCountry, RemoteIp, BootTime, ProcessName
```

This query retrieves all records from the **VMComputer** table and matches them with the **VMConnection** table, where the Computer is "SQL01.na.contosohotels.com". If no match is found in the **VMConnection** table, the columns will contain NULL values.

Answer the questions below

> Which join flavor returns all the records from the left table and only matching values from the right table?
> 

Kind=leftouter

> Which join flavor contains a row in the output for every matching row combination from both tables?
> 

Kind=inner

**`kind=leftouter`** (returns all records from the left table and only matching values from the right table).

**`kind=inner`** — per the Join Flavors table in your lab notes, it returns a row in the output for every combination of matching rows from both the left and right tables.

### Task 3 - Using the Union Operator

The `union` operator is handy when you don't want to run multiple queries and want to retrieve all the results in one result. The union operator combines multiple tables and outputs. Wildcards can also be used with the union operator to output multiple tables that start with a specific name; it works similarly to the SQL union operator.

```bash
Table1 | union Table2, Table3
```

Some of what you can do with the union operator includes but are not limited to:

- Return all rows from table A and all rows from column B
- Return the count of all rows from table A and table B
- Return all rows from table A and one row from table B
- Returns all rows from table A and table B starting with a specific value

```bash
SecurityEvent
| union ProtectionStatus
```

The query below will return all rows of SecurityEvent and all rows of ProtectionStatus. This is very useful when you need to see all the events for both tables. You can also use the search bar to search for a particular machine.

```bash
SecurityEvent
| summarize count() by Computer
| union (
SigninLogs
| summarize count() by Location
)
| order by count_ desc
```

This query combines the summarised count of computers from the **SecurityEvent** table with the summarised count of sign-in locations from the SigninLogs, then arranges the output in a descending order using the count_ desc. This is useful when you want to see the count of security events per computer and the count of sign-ins per location in the same output.

```bash
VMComputer
| where Computer == "CH1-UBNTVM"
| union ProtectionStatus
| where Computer == "CH1-UBNTVM"
| where ProtectionStatus != "Real Time Protection"
```

The query below combines filtered records from the **VMComputer** table and **ProtectionStatus** table where the computer name is "CH1-UBNTVM".

**Answer the questions below**

> Can the union operator return all rows from multiple tables?
> 

Yea

> On the "Combining Multiple Columns From Different Tables" query, what row is excluded from the ProtectionStatus table?
> 

Real Time Protection

### Task 4 - Using the Project Operator

The `project` operator determines what columns to add, remove, rename, or rearrange in the output of a query statement. It helps tailor your query result to include only necessary columns during investigations. Using `project` operators in your query will help you simplify your result by focusing on the columns you are more interested in. This is more efficient than viewing all columns in an output because it enhances clarity, especially when working with complex queries.

```bash
Table | project (ColumnName[,] (ColumnName[,]
```

| **Operator** | **Description** |
| --- | --- |
| `project` | Determines the columns to include, rename, or drop, and insert new computed columns. |
| `project-away` | Determines which columns from the input should be excluded from the output. |
| `project-keep` | Determine what columns from the input to keep in the output using a column name pattern matcher. |
| `project-rename` | Renames columns in the output |
| `project-reorder` | Reorder columns in the resulting output |

```bash
SigninLogs
| where TimeGenerated >= ago(5d)
| where Location != "US"
| project AppDisplayName, Location, DeviceDetail, UserDisplayName, ResultDescription
```

The query below will search the **SigninLogs** for the past 5 days for access to resources from unusual locations. This is useful when you want to identify impossible travel.

```bash
SigninLogs
| where ResultType == 50074
| project-keep UserDisplayName, Identity, UserPrincipalName, ResultDescription, AppDisplayName, AppId, ResourceDisplayName
| summarize FailureCount=count(), FailedResources=dcount(ResourceDisplayName), ResultDescription=any(ResultDescription) by UserDisplayName
```

The query below searches the **SigninLogs** table for failed MFA challenges and returns the sign-in failures caused by failed MFA challenges.

```bash
SecurityEvent
| where TimeGenerated >= ago(5d)
| where AccountType == "Machine"
| project-away AdditionalInfo, AdditionalInfo2, CallerProcessId, CallerProcessName, ElevatedToken, KeyLength, RestrictedAdminMode, AccessList, AccessMask
```

The query below retrieves the **SecurityEvent** table for machines for the past 5 days and removes the columns defined.

**Answer the questions below**

> Which project operator sets the column order in the resulting output?
> 

project-reorder

> Can project operators be used to add, remove, or rename columns in a result set? (Yea/Nay)
> 

Yea

### Task 5 - Using the Extend Operator

By using the `extend` operator, you can create newly calculated columns in a query's output. However, unlike the project operator, which can also rename and remove columns, the extend operator retains all existing columns and appends the new columns to the result.

```bash
Table | extend [ColumnName | (ColumnName[, ...]) =] Expression [, ...]
```

**Using Extend To Create a New Calculated Column (TimeSinceReboot)**

- The query below searches for security events from "**JBOX10**".
- The extend operator creates a new column called "**TimeSinceReboot**".
- The expression calculates the difference between the current time **now()** and the event time **TimeGenerated**, essentially showing how long it's been since the server last rebooted.
- Then, the project operator selects the desired columns **Computer**, **TimeGenerated**, and **TimeSinceReboot** in the output.

```bash
SecurityEvent
| where Computer == "JBOX10"
| extend TimeSinceReboot = (now() - TimeGenerated)
| project Computer, TimeGenerated, TimeSinceReboot
```

This query adds a new calculated column, EventCategory, and populates the eventID 4624 as logon and 4634 as logoff, while other event IDs are treated as others.

```bash
SecurityEvent
| extend EventCategory = case(EventID == 4624, "Logon", EventID == 4634, "Logoff", "Other")
| project TimeGenerated, AccountType, EventID, EventCategory, Computer
```

The query below uses the extend operator to create a new calculated column called **FreeSpaceinGB** and input the value of the **CounterValue** column when converted to gigabytes by dividing its value by 1000.

```bash
Perf
| where CounterName == "Free Megabytes"
| extend FreeSpaceinGB = CounterValue / 1000
| project TimeGenerated, Computer, FreeSpaceinGB, CounterName, ObjectName
```

**Answer the questions below**

> What new column is created on the "Using Extend To Calculate Free Disk Spaces" query?
> 

FreeSpaceinGB

> What is the event category for event ID 4624?
> 

Logon

### Task 6 - Using the Parse Operator

The `parse` operator evaluates a string expression and parses its value into one or more calculated columns. Unsuccessful parsed strings will result in null values in the calculated columns. It allows security admins to extract and parse specific information into separate columns for easier analysis and querying.

Other parse operators include:

`parse-kv`parse-kv is used to extract structured information from a string expression and represent it in a key/value format.

`parse-where`parse-where is used to evaluate a string expression and parses its value into one or more calculated columns. In this case, the output is only the successfully parsed strings by filtering out strings that were unsuccessfully parsed.

**Syntax**

`Table | parse [kind=regex [flags=regex_flags] |simple|relaxed] Expression with * (StringConstant ColumnName [: ColumnType]) *...`

**Parameters Breakdown**

- **Table**: Table name
- **kind**:
    - **simple (the default)**: A regular string value and the match is strict.
    - **regex**: All string delimiters should appear in the parsed string, and all extended columns must match the required types.
    - **flags**: The flags to be used in regex mode, like `U` (Ungreedy), `m` (multi-line mode), `s` (match new line `\n`), and `i` (case-insensitive) in regular expressions (RE2) flags.
    - **relaxed**: All string delimiters should appear in the parsed string, but extended columns may partially match the required types.
- **Expression**: An expression that evaluates to a string.
- **ColumnName**: The column's name to assign a value to, extracted from the string expression.
- **ColumnType**: The scalar value that specifies the type to which to convert the value. Usually, a string.

**Example**

```
SecurityEvent
| where EventID == 4769
| where TimeGenerated >= ago(60d)
| parse EventData with * 'IpAddress">' IpAddress '</Data' *
| parse EventData with * 'IpPort">' IpPort '</Data' *
| parse EventData with * 'ServiceName">' ServiceName '</Data' *
| project TimeGenerated, Computer, IpAddress, IpPort, ServiceName, Activity
```

This query uses the parse operator to extract IpAddress, IpPort, and ServiceName from the EventData column. It assumes the EventData column contains text in the specified format.

```bash
| parse EventData with * 'IpAddress">' IpAddress '</Data' *
| parse EventData with * 'IpPort">' IpPort '</Data' *
| parse EventData with * 'ServiceName">' ServiceName '</Data' *
```

The last query displays the following columns in the output: Computer, IpAddress, IpPort, ServiceName, and Activity.

```bash
| project TimeGenerated, Computer, IpAddress, IpPort, ServiceName, Activity
```

Answer the questions below

> What column was parsed in our example?
> 

EventData

> In our full example query, how many columns are we projecting?
> 

6

**6** columns: `TimeGenerated`, `Computer`, `IpAddress`, `IpPort`, `ServiceName`, and `Activity`.

### Task 7 - Lab Instructions

Joined lab

### Task 8 - Creating KQL Parsers

Within the Azure portal:

- Search for **Log Analytics workspaces** in the top search bar and click it
- Select the available Log Analytics workspace
- Click on **Logs** on the left side menu and close the pop-up box to see the query editor

**Parsers:** Alongside **parse operators**, there are also parse functions called **parsers**, which define a virtual table with already parsed unstructured string fields. To create parsers, after typing in your query in the query editor window, press the **Save** button, select **Save as** **function** from the dropdown, enter the **Function name**, define a **Legacy category**, and click **Save**. To use the saved function, click on the **Functions** tab on the left, select the **workspace functions** dropdown, and select the function to run it.

The query below searches for all the security logs for the computer with the name DC for the past month and then saves it as a function that can be used later.

```bash
SecurityEvent_CL
| where Computer contains_cs "DC"
| where TimeGenerated >= ago(30d)
```

**Answer the questions below**

> Under which dropdown can you find your saved function?
> 

workspace functions

### Task 9 - Lab-02: Discover

Step 1: **Log in To Azure Log Analytics Workspace**

- Log in to the [Azure portal](https://portal.azure.com/#home) using your lab credentials.
- Search for **Log Analytics workspaces** in the top search bar and click it
- Select the available Log Analytics workspace
- Click on **Logs** on the left side menu and close the pop-up box to see the query editor

**Step 2**:**Run the Query To See Machines With TeamViewer Installed**

• In the query editor, run the query **ConfigurationData_CL** to see all machines that have TeamViewer installed

```bash
ConfigurationData_CL
| where ConfigDataType_s == "Software"
| where Publisher_s == "TeamViewer"
| where TimeGenerated >= ago(10d)
| summarize arg_max(TimeGenerated, *) by SoftwareName_s, Computer
| project-away _ResourceId_s, Type_s
```

**Step 3: Verify Which Machines Are up to Date or Require An Update**

• In the query editor, run the following query to see the machine's update status

```bash
Update_CL
| where OSType_s != "Linux" and UpdateState_s == "Needed" and Optional_s == "FALSE"
| where TimeGenerated >= ago(10d)
| project TimeGenerated, Computer, Title_s, KBID_s, Classification_s, MSRCSeverity_s, PublishedDate_UTC__s, _ResourceId_s
| sort by TimeGenerated desc
```

The result can then be exported by clicking **Share** in the new Log Analytics demo or **Export** in the classic demo workspace.

**Recommendations**

- Access the machines to uninstall TeamViewer. If you have a separate team in charge of device management, export and send the CVS document to the device management team so they can uninstall TeamViewer on affected machines
- Pass the exported CVS to the update management team and request that they patch the servers as soon as possible
- Check for all machines with pending updates using the update table
- Save the query as a function so you can run it quickly at any time

**Answer the questions below**

> What table is queried to search for installed software?
> 

ConfigurationData_CL

> How many machines have TeamViewer installed on them?
> 

13

> How many critical updates are found for JBOX00?
> 

6

> Search the Update_CL table. How many unique Linux machines can you find?
> 

4

> How many machines have Google Chrome installed?
> 

2

### Task 10 - Conclusion

- How to use the join operator
- Using the union operator to combine multiple tables
- Using the project operator to specify which columns should be displayed in the result
- Using the extend operator to create a new calculated column
- Working with parse functions
