---
title: Computer rename process
---
This document explains the process of renaming a computer system by validating the target name, handling special cases such as localhost, confirming the rename action with the user, performing the rename operation remotely or locally, and optionally restarting the computer to apply changes. The flow receives the target computer name and new name as input and outputs the status of the rename operation, including any restart actions if requested.

```mermaid
flowchart TD
 node1["Starting the rename process and handling localhost case
(Starting the rename process and handling localhost case)"]:::HeadingStyle --> node2{"Is target computer name valid?
(Starting the rename process and handling localhost case)"}:::HeadingStyle
 node2 -->|"No"| node3["Finalizing rename with error handling and warnings"]:::HeadingStyle
 node2 -->|"Yes"| node4{"Is rename action confirmed by user?
(Validating rename parameters and initiating rename action)"}:::HeadingStyle
 node4 -->|"No"| node3
 node4 -->|"Yes"| node5{"Is new name different from old name?
(Establishing CIM session and invoking rename method)"}:::HeadingStyle
 node5 -->|"No"| node3
 node5 -->|"Yes"| node6["Perform rename operation
(Establishing CIM session and invoking rename method)"]:::HeadingStyle
 node6 --> node7{"Did rename succeed?
(Handling rename result and conditional restart)"}:::HeadingStyle
 node7 -->|"No"| node3
 node7 -->|"Yes"| node8{"Is restart requested?
(Handling rename result and conditional restart)"}:::HeadingStyle
 node8 -->|"Yes"| node9["Performing shutdown or restart via WSMan with privilege management"]:::HeadingStyle
 node8 -->|"No"| node10["Complete rename operation
(Handling rename result and conditional restart)"]:::HeadingStyle
 click node1 goToHeading "Starting the rename process and handling localhost case"
 click node2 goToHeading "Starting the rename process and handling localhost case"
 click node3 goToHeading "Finalizing rename with error handling and warnings"
 click node4 goToHeading "Validating rename parameters and initiating rename action"
 click node5 goToHeading "Establishing CIM session and invoking rename method"
 click node6 goToHeading "Establishing CIM session and invoking rename method"
 click node7 goToHeading "Handling rename result and conditional restart"
 click node8 goToHeading "Handling rename result and conditional restart"
 click node9 goToHeading "Performing shutdown or restart via WSMan with privilege management"
 click node10 goToHeading "Handling rename result and conditional restart"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% flowchart TD
%%  node1["Starting the rename process and handling localhost case
%% (Starting the rename process and handling localhost case)"]:::HeadingStyle --> node2{"Is target computer name valid?
%% (Starting the rename process and handling localhost case)"}:::HeadingStyle
%%  node2 -->|"No"| node3["Finalizing rename with error handling and warnings"]:::HeadingStyle
%%  node2 -->|"Yes"| node4{"Is rename action confirmed by user?
%% (Validating rename parameters and initiating rename action)"}:::HeadingStyle
%%  node4 -->|"No"| node3
%%  node4 -->|"Yes"| node5{"Is new name different from old name?
%% (Establishing CIM session and invoking rename method)"}:::HeadingStyle
%%  node5 -->|"No"| node3
%%  node5 -->|"Yes"| node6["Perform rename operation
%% (Establishing CIM session and invoking rename method)"]:::HeadingStyle
%%  node6 --> node7{"Did rename succeed?
%% (Handling rename result and conditional restart)"}:::HeadingStyle
%%  node7 -->|"No"| node3
%%  node7 -->|"Yes"| node8{"Is restart requested?
%% (Handling rename result and conditional restart)"}:::HeadingStyle
%%  node8 -->|"Yes"| node9["Performing shutdown or restart via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management"]:::HeadingStyle
%%  node8 -->|"No"| node10["Complete rename operation
%% (Handling rename result and conditional restart)"]:::HeadingStyle
%%  click node1 goToHeading "Starting the rename process and handling localhost case"
%%  click node2 goToHeading "Starting the rename process and handling localhost case"
%%  click node3 goToHeading "Finalizing rename with error handling and warnings"
%%  click node4 goToHeading "Validating rename parameters and initiating rename action"
%%  click node5 goToHeading "Establishing CIM session and invoking rename method"
%%  click node6 goToHeading "Establishing CIM session and invoking rename method"
%%  click node7 goToHeading "Handling rename result and conditional restart"
%%  click node8 goToHeading "Handling rename result and conditional restart"
%%  click node9 goToHeading "Performing shutdown or restart via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management"
%%  click node10 goToHeading "Handling rename result and conditional restart"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the rename process and handling localhost case

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start ProcessRecord"] --> node2{"Is target computer name valid?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1587:1588"
    node2 -->|"No"| node3["Exit without renaming"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1589:1593"
    node2 -->|"Yes"| node4{"Is target computer localhost?"}
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1595:1603"
    node4 -->|"Yes"| node5["Mark localhost rename and exit"]
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1596:1602"
    node4 -->|"No"| node6["Perform rename action"]
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1605:1606"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1587:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken>"] --> node2{"Is target computer name valid?"}
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1587:1588"
%%     node2 -->|"No"| node3["Exit without renaming"]
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1589:1593"
%%     node2 -->|"Yes"| node4{"Is target computer localhost?"}
%%     click node4 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1595:1603"
%%     node4 -->|"Yes"| node5["Mark localhost rename and exit"]
%%     click node5 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1596:1602"
%%     node4 -->|"No"| node6["Perform rename action"]
%%     click node6 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1605:1606"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section handles the start of the computer rename process, including validation of the target computer name and special handling for the localhost case.

| Category        | Rule Name                 | Description                                                                                                                                                                                                     |
| --------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Invalid target name exit  | If the target computer name is invalid, the rename process must exit immediately without performing any rename action.                                                                                          |
| Business logic  | Localhost rename handling | If the target computer name is 'localhost' (case insensitive), the process must mark that a localhost rename is requested, store the new name for localhost, and exit early without performing a remote rename. |
| Business logic  | Remote rename execution   | If the target computer name is valid and not localhost, the rename operation must proceed by invoking the remote rename action with the target computer and new name.                                           |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="1587">

---

Here, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1587:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken> starts by validating the target computer name. If it's localhost, it sets flags and stores the new name but returns early. For other computers, it proceeds to call <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1605:1:1" line-data="            DoRenameComputerAction(targetComputer, NewName, false);">`DoRenameComputerAction`</SwmToken> to perform the rename operation remotely.

```c#
        protected override void ProcessRecord()
        {
            string targetComputer = ValidateComputerName();
            if (targetComputer == null)
            {
                return;
            }

            bool isLocalhost = targetComputer.Equals("localhost", StringComparison.OrdinalIgnoreCase);
            if (isLocalhost)
            {
                if (!_containsLocalHost)
                    _containsLocalHost = true;
                _newNameForLocalHost = NewName;

                return;
            }

            DoRenameComputerAction(targetComputer, NewName, false);
        }
```

---

</SwmSnippet>

# Validating rename parameters and initiating rename action

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start RenameComputerAction"] --> node2{"ShouldProcess(computerName)?"}
    node2 -->|"No"| node3["Exit without renaming"]
    node2 -->|"Yes"| node4{"Is newName length > max allowed?"}
    node4 -->|"No"| node7["Perform rename operation"]
    node4 -->|"Yes"| node5{"Force flag set or user confirms truncation?"}
    node5 -->|"No"| node3
    node5 -->|"Yes"| node7
    
    node7[DoRenameComputerWsman]

    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1412:1434"
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1416:1419"
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1422:1431"
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1427:1430"
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1433:1434"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start RenameComputerAction"] --> node2{"<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1416:5:5" line-data="            if (!ShouldProcess(computerName))">`ShouldProcess`</SwmToken>(<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1414:3:3" line-data="            string computerName = isLocalhost ? _shortLocalMachineName : computer;">`computerName`</SwmToken>)?"}
%%     node2 -->|"No"| node3["Exit without renaming"]
%%     node2 -->|"Yes"| node4{"Is <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1412:14:14" line-data="        private void DoRenameComputerAction(string computer, string newName, bool isLocalhost)">`newName`</SwmToken> length > max allowed?"}
%%     node4 -->|"No"| node7["Perform rename operation"]
%%     node4 -->|"Yes"| node5{"Force flag set or user confirms truncation?"}
%%     node5 -->|"No"| node3
%%     node5 -->|"Yes"| node7
%%     
%%     node7[<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1433:1:1" line-data="            DoRenameComputerWsman(computer, computerName, newName, isLocalhost);">`DoRenameComputerWsman`</SwmToken>]
%% 
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1412:1434"
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1416:1419"
%%     click node4 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1422:1431"
%%     click node5 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1427:1430"
%%     click node7 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1433:1434"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section validates the parameters for renaming a computer and initiates the rename action if all conditions are met.

| Category        | Rule Name                  | Description                                                                                                                                                                                                                                                                                    |
| --------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | User confirmation required | The rename operation should only proceed if the user confirms the action through the <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1416:5:5" line-data="            if (!ShouldProcess(computerName))">`ShouldProcess`</SwmToken> check.  |
| Data validation | Name length limit          | The new computer name must not exceed the maximum allowed length defined by <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1718:15:15" line-data="        /// The maximum length of a valid NetBIOS name.">`NetBIOS`</SwmToken> standards. |
| Data validation | Truncation confirmation    | If the new name exceeds the maximum length, the user must either set a force flag or explicitly confirm truncation to proceed.                                                                                                                                                                 |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="1412">

---

Here, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1412:5:5" line-data="        private void DoRenameComputerAction(string computer, string newName, bool isLocalhost)">`DoRenameComputerAction`</SwmToken> checks if the rename should proceed with <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1416:5:5" line-data="            if (!ShouldProcess(computerName))">`ShouldProcess`</SwmToken>, validates the new name length against <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1718:15:15" line-data="        /// The maximum length of a valid NetBIOS name.">`NetBIOS`</SwmToken> limits, prompts the user if truncation is needed, and then calls <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1433:1:1" line-data="            DoRenameComputerWsman(computer, computerName, newName, isLocalhost);">`DoRenameComputerWsman`</SwmToken> to execute the rename via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken>.

```c#
        private void DoRenameComputerAction(string computer, string newName, bool isLocalhost)
        {
            string computerName = isLocalhost ? _shortLocalMachineName : computer;

            if (!ShouldProcess(computerName))
            {
                return;
            }

            // Check the length of the new name
            if (newName != null && newName.Length > ComputerWMIHelper.NetBIOSNameMaxLength)
            {
                string truncatedName = newName.Substring(0, ComputerWMIHelper.NetBIOSNameMaxLength);
                string query = StringUtil.Format(ComputerResources.TruncateNetBIOSName, truncatedName);
                string caption = ComputerResources.TruncateNetBIOSNameCaption;
                if (!Force && !ShouldContinue(query, caption))
                {
                    return;
                }
            }

            DoRenameComputerWsman(computer, computerName, newName, isLocalhost);
        }
```

---

</SwmSnippet>

# Establishing CIM session and invoking rename method

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start Rename Computer WSMan"]
    
    subgraph loop1["For each computer system instance"]
        node2{"Is new name same as old name?"}
        node2 -->|"Yes"| node3["Finalizing rename with error handling and warnings"]
        node2 -->|"No"| node4["Preparing and validating method invocation arguments"]
        node4 --> node5{"Was rename successful?"}
        node5 -->|"Yes"| node6{"Is restart requested?"}
        node5 -->|"No"| node3
        node6 -->|"Yes"| node7["Performing shutdown or restart via WSMan with privilege management"]
        node6 -->|"No"| node3
    end
    
    node1 --> loop1
    loop1 --> node3
    
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1436:1440"
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1463:1466"
    
    
    
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node3 goToHeading "Finalizing rename with error handling and warnings"
node3:::HeadingStyle
click node4 goToHeading "Preparing and validating method invocation arguments"
node4:::HeadingStyle
click node5 goToHeading "Handling rename result and conditional restart"
node5:::HeadingStyle
click node7 goToHeading "Performing shutdown or restart via WSMan with privilege management"
node7:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start Rename Computer <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken>"]
%%     
%%     subgraph loop1["For each computer system instance"]
%%         node2{"Is new name same as old name?"}
%%         node2 -->|"Yes"| node3["Finalizing rename with error handling and warnings"]
%%         node2 -->|"No"| node4["Preparing and validating method invocation arguments"]
%%         node4 --> node5{"Was rename successful?"}
%%         node5 -->|"Yes"| node6{"Is restart requested?"}
%%         node5 -->|"No"| node3
%%         node6 -->|"Yes"| node7["Performing shutdown or restart via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management"]
%%         node6 -->|"No"| node3
%%     end
%%     
%%     node1 --> loop1
%%     loop1 --> node3
%%     
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1436:1440"
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1463:1466"
%%     
%%     
%%     
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node3 goToHeading "Finalizing rename with error handling and warnings"
%% node3:::HeadingStyle
%% click node4 goToHeading "Preparing and validating method invocation arguments"
%% node4:::HeadingStyle
%% click node5 goToHeading "Handling rename result and conditional restart"
%% node5:::HeadingStyle
%% click node7 goToHeading "Performing shutdown or restart via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management"
%% node7:::HeadingStyle
```

This section handles the process of renaming a computer system using <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> by establishing a CIM session, validating the new name, invoking the rename method, and optionally restarting the computer.

| Category        | Rule Name                             | Description                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Prevent redundant rename              | If the new computer name is the same as the current name, the rename operation should not proceed and an error should be reported.                                                                                                                                                                                                                                                                                            |
| Business logic  | Credential selection based on context | Credentials used for the rename operation depend on whether the target computer is localhost or remote and whether it is part of a domain.                                                                                                                                                                                                                                                                                    |
| Business logic  | Domain credential usage               | If the target computer is part of a domain and domain credentials are provided, those credentials must be used for the rename method invocation; otherwise, the caller's context is used.                                                                                                                                                                                                                                     |
| Business logic  | Rename method parameter preparation   | The rename method must be invoked with parameters including the new name, username, and password, with null values used appropriately when credentials are not available.                                                                                                                                                                                                                                                     |
| Business logic  | Conditional restart after rename      | If the rename operation is successful and a restart is requested, the system must perform a shutdown or restart using <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with appropriate privilege management. |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="1436">

---

In <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1436:5:5" line-data="        private void DoRenameComputerWsman(string computer, string computerName, string newName, bool isLocalhost)">`DoRenameComputerWsman`</SwmToken>, it picks credentials based on whether the target is localhost or remote and domain membership. It creates a CIM session, queries the computer system instances to get current info, checks if the new name equals the old one to avoid redundant renames, prepares parameters including credentials, and invokes the rename method. The next step involves dynamic method invocation handled in <SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>.

```c#
        private void DoRenameComputerWsman(string computer, string computerName, string newName, bool isLocalhost)
        {
            bool successful = false;
            int retVal;
            PSCredential credToUse = isLocalhost ? null : (LocalCredential ?? DomainCredential);

            try
            {
                using (CancellationTokenSource cancelTokenSource = new())
                using (CimSession cimSession = RemoteDiscoveryHelper.CreateCimSession(computer, credToUse, WsmanAuthentication, isLocalhost, this, cancelTokenSource.Token))
                {
                    var operationOptions = new CimOperationOptions
                    {
                        Timeout = TimeSpan.FromMilliseconds(10000),
                        CancellationToken = cancelTokenSource.Token,
                        // This prefix works against all versions of the WinRM server stack, both win8 and win7
                        ResourceUriPrefix = new Uri(ComputerWMIHelper.CimUriPrefix)
                    };

                    IEnumerable<CimInstance> mCollection = cimSession.QueryInstances(
                                                             ComputerWMIHelper.CimOperatingSystemNamespace,
                                                             ComputerWMIHelper.CimQueryDialect,
                                                             "Select * from " + ComputerWMIHelper.WMI_Class_ComputerSystem,
                                                             operationOptions);

                    foreach (CimInstance cimInstance in mCollection)
                    {
                        var oldName = cimInstance.CimInstanceProperties["DNSHostName"].Value.ToString();
                        if (oldName.Equals(newName, StringComparison.OrdinalIgnoreCase))
                        {
                            string errMsg = StringUtil.Format(ComputerResources.NewNameIsOldName, computerName, newName);
                            ErrorRecord error = new(
                                    new InvalidOperationException(errMsg), "NewNameIsOldName",
                                    ErrorCategory.InvalidArgument, newName);
                            WriteError(error);

                            continue;
                        }

                        // If the target computer is in a domain, always use the DomainCred. If the DomainCred is not given,
                        // use null for UserName and Password, so the context of the caller will be used.
                        // If the target computer is not in a domain, just use null for the UserName and Password
                        string dUserName = null;
                        string dPassword = null;
                        if (((bool)cimInstance.CimInstanceProperties["PartOfDomain"].Value) && (DomainCredential != null))
                        {
                            dUserName = DomainCredential.UserName;
                            dPassword = Utils.GetStringFromSecureString(DomainCredential.Password);
                        }

                        var methodParameters = new CimMethodParametersCollection();
                        methodParameters.Add(CimMethodParameter.Create(
                            "Name",
                            newName,
                            Microsoft.Management.Infrastructure.CimType.String,
                            CimFlags.None));

                        methodParameters.Add(CimMethodParameter.Create(
                            "UserName",
                            dUserName,
                            Microsoft.Management.Infrastructure.CimType.String,
                            (dUserName == null) ? CimFlags.NullValue : CimFlags.None));

                        methodParameters.Add(
                            CimMethodParameter.Create(
                            "Password",
                            dPassword,
                            Microsoft.Management.Infrastructure.CimType.String,
                            (dPassword == null) ? CimFlags.NullValue : CimFlags.None));

                        if (!InternalTestHooks.TestRenameComputer)
                        {
                            CimMethodResult result = cimSession.InvokeMethod(
                                ComputerWMIHelper.CimOperatingSystemNamespace,
                                cimInstance,
                                "Rename",
                                methodParameters,
                                operationOptions);

```

---

</SwmSnippet>

## Preparing and validating method invocation arguments

This section describes the process of preparing and validating method invocation arguments in <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="27:4:4" line-data="namespace Microsoft.PowerShell.Commands">`PowerShell`</SwmToken>, including handling special cases like by-ref-like types, param arrays, optional parameters, and by-ref parameters.

| Category       | Rule Name                 | Description                                                                                                                                                                                          |
| -------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | ParamArrayHandling        | Param array parameters must be handled specially: if parameter expansion is enabled, the arguments are expanded into individual elements; otherwise, the param array is passed as a single argument. |
| Business logic | OptionalParameterDefaults | Missing optional parameters are filled with their default values or type defaults if no explicit default is provided, ensuring method calls have complete argument lists.                            |

<SwmSnippet path="/src/System.Management.Automation/engine/runtime/Binding/Binders.cs" line="7072">

---

In <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7072:7:7" line-data="        internal static Expression InvokeMethod(MethodBase mi, DynamicMetaObject target, DynamicMetaObject[] args, bool expandParameters, MethodInvocationType invocationType)">`InvokeMethod`</SwmToken>, it first checks if the method or constructor involves by-ref-like types and throws exceptions if so. Then it handles param array expansion, fills in missing optional parameters with defaults, wraps by-ref parameters using <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7225:15:15" line-data="                        if (args[i].Value is not PSReference)">`PSReference`</SwmToken>, and builds the call expression accordingly. The next step continues argument conversion and call construction.

```c#
        internal static Expression InvokeMethod(MethodBase mi, DynamicMetaObject target, DynamicMetaObject[] args, bool expandParameters, MethodInvocationType invocationType)
        {
            List<ParameterExpression> temps = new List<ParameterExpression>();
            List<Expression> initTemps = new List<Expression>();
            List<Expression> copyOutTemps = new List<Expression>();

            ConstructorInfo constructorInfo = null;
            MethodInfo methodInfo = mi as MethodInfo;
            if (methodInfo != null)
            {
                Type returnType = methodInfo.ReturnType;
                if (returnType.IsByRefLike)
                {
                    ConstructorInfo exceptionCtorInfo;
                    switch (invocationType)
                    {
                        case MethodInvocationType.Getter:
                            exceptionCtorInfo = CachedReflectionInfo.GetValueException_ctor;
                            break;
                        case MethodInvocationType.Setter:
                            exceptionCtorInfo = CachedReflectionInfo.SetValueException_ctor;
                            break;
                        default:
                            exceptionCtorInfo = CachedReflectionInfo.MethodException_ctor;
                            break;
                    }

                    return Expression.Throw(
                        Expression.New(
                            exceptionCtorInfo,
                            Expression.Constant(nameof(ExtendedTypeSystem.CannotCallMethodWithByRefLikeReturnType)),
                            Expression.Constant(null, typeof(Exception)),
                            Expression.Constant(ExtendedTypeSystem.CannotCallMethodWithByRefLikeReturnType),
                            Expression.NewArrayInit(
                                typeof(object),
                                Expression.Constant(methodInfo.Name),
                                Expression.Constant(returnType, typeof(Type)))),
                        typeof(object));
                }
            }
            else
            {
                constructorInfo = (ConstructorInfo)mi;
                Type declaringType = constructorInfo.DeclaringType;
                if (declaringType.IsByRefLike)
                {
                    return Expression.Throw(
                        Expression.New(
                            CachedReflectionInfo.MethodException_ctor,
                            Expression.Constant(nameof(ExtendedTypeSystem.CannotInstantiateBoxedByRefLikeType)),
                            Expression.Constant(null, typeof(Exception)),
                            Expression.Constant(ExtendedTypeSystem.CannotInstantiateBoxedByRefLikeType),
                            Expression.NewArrayInit(
                                typeof(object),
                                Expression.Constant(declaringType, typeof(Type)))),
                        typeof(object));
                }
            }

            // Invoking a base constructor or a base method (non-virtual call) depends reflection invocation
            // via helper methods, and thus all arguments need to be casted to 'object'. The ByRef-like types
            // cannot be boxed and won't work with reflection.
            bool allowCastingToByRefLikeType =
                invocationType != MethodInvocationType.BaseCtor &&
                invocationType != MethodInvocationType.NonVirtual;
            var parameters = mi.GetParameters();
            var argExprs = new Expression[parameters.Length];
            var argsToLog = new List<Expression>(Math.Max(parameters.Length, args.Length));

            for (int i = 0; i < parameters.Length; ++i)
            {
                Type parameterType = parameters[i].ParameterType;
                string paramName = parameters[i].Name;
                if (string.IsNullOrWhiteSpace(paramName))
                {
                    paramName = i.ToString(CultureInfo.InvariantCulture);
                }

                // The extension method 'CustomAttributeExtensions.GetCustomAttributes(ParameterInfo, Type, Boolean)' has inconsistent
                // behavior on its return value in both FullCLR and CoreCLR. According to MSDN, if the attribute cannot be found, it
                // should return an empty collection. However, it returns null in some rare cases [when the parameter isn't backed by
                // actual metadata].
                // This inconsistent behavior affects OneCore powershell because we are using the extension method here when compiling
                // against CoreCLR. So we need to add a null check until this is fixed in CLR.
                var paramArrayAttrs = parameters[i].GetCustomAttributes(typeof(ParamArrayAttribute), false);
                if (paramArrayAttrs != null && paramArrayAttrs.Length > 0)
                {
                    Diagnostics.Assert(i == parameters.Length - 1, "vararg parameter is not the last");
                    var paramElementType = parameterType.GetElementType();

                    if (expandParameters)
                    {
                        IEnumerable<Expression> elements = args
                            .Skip(i)
                            .Select(a =>
                                a.CastOrConvertMethodArgument(
                                    paramElementType,
                                    paramName,
                                    mi.Name,
                                    allowCastingToByRefLikeType: false,
                                    temps,
                                    initTemps))
                            .ToList();

                        argExprs[i] = Expression.NewArrayInit(paramElementType, elements);
                        // User specified the element arguments, so we log them instead of the compiler-created array.
                        argsToLog.AddRange(elements);
                    }
                    else
                    {
                        var arg = args[i].CastOrConvertMethodArgument(
                            parameterType,
                            paramName,
                            mi.Name,
                            allowCastingToByRefLikeType: false,
                            temps,
                            initTemps);

                        argExprs[i] = arg;
                        argsToLog.Add(arg);
                    }
                }
                else if (i >= args.Length)
                {
                    // We don't log the default value for an optional parameter, as it's not specified by the user.
                    Diagnostics.Assert(
                        parameters[i].IsOptional,
                        "if there are too few arguments, FindBestMethod should only succeed if parameters are optional");

                    var argValue = parameters[i].DefaultValue;
                    if (argValue == null)
                    {
                        argExprs[i] = Expression.Default(parameterType);
                    }
                    else if (!parameters[i].HasDefaultValue && parameterType != typeof(object) && argValue == Type.Missing)
                    {
                        // If the method contains just [Optional] without a default value set then we cannot use
                        // Type.Missing as a placeholder. Instead we use the default value for that type. Only
                        // exception to this rule is when the parameter type is object.
                        argExprs[i] = Expression.Default(parameterType);
                    }
                    else
                    {
                        // We don't specify the parameter type in the constant expression. Normally the default
                        // argument's type should match the parameter type, but sometimes it won't, e.g. with COM,
                        // the default can be System.Reflection.Missing.Value and this value is handled specially.
                        argExprs[i] = Expression.Constant(argValue);
                    }
                }
                else
                {
                    if (parameterType.IsByRef)
                    {
                        if (args[i].Value is not PSReference)
                        {
                            return Compiler.CreateThrow(typeof(object), typeof(MethodException),
                                     new[] { typeof(string), typeof(Exception), typeof(string), typeof(object[]) },
                                     "NonRefArgumentToRefParameterMsg", null, ExtendedTypeSystem.NonRefArgumentToRefParameter,
                                     new object[] { i + 1, typeof(PSReference).FullName, "[ref]" });
                        }

                        var temp = Expression.Variable(parameterType.GetElementType());
                        temps.Add(temp);
                        var psRefValue = Expression.Property(args[i].Expression.Cast(typeof(PSReference)), CachedReflectionInfo.PSReference_Value);
                        initTemps.Add(Expression.Assign(temp, psRefValue.Convert(temp.Type)));
                        copyOutTemps.Add(Expression.Assign(psRefValue, temp.Cast(typeof(object))));

                        argExprs[i] = temp;
                        argsToLog.Add(temp);
                    }
                    else
                    {
                        var convertedArg = args[i].CastOrConvertMethodArgument(
                            parameterType,
                            paramName,
                            mi.Name,
                            allowCastingToByRefLikeType,
                            temps,
                            initTemps);

```

---

</SwmSnippet>

### Casting and converting method arguments with special cases

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is argument value AutomationNull?"}
    node1 -->|"Yes"| node2["Return null constant of parameter type"]
    node1 -->|"No"| node3{"Is parameter type 'object' and argument type PSObject?"}
    node3 -->|"Yes"| node4["Unwrap PSObject to base value"]
    node3 -->|"No"| node5{"Is argument type assignable to parameter type?"}
    node5 -->|"Yes"| node6["Perform direct cast to parameter type"]
    node5 -->|"No"| node7{"Is casting to ByRef-like type allowed and applicable?"}
    node7 -->|"Yes"| node8["Attempt conversion via ByRef-like casting"]
    node7 -->|"No"| node9["Perform general conversion with error handling"]
    node8 -->|"Conversion successful"| node10["Return converted expression"]
    node8 -->|"Conversion failed"| node9

    click node1 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:256:258"
    click node2 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:258:259"
    click node3 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:262:265"
    click node4 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:264:265"
    click node5 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:268:271"
    click node6 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:270:271"
    click node7 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:274:283"
    click node8 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:276:280"
    click node9 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:291:314"
    click node10 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:279:280"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is argument value <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="256:10:10" line-data="            if (target.Value == AutomationNull.Value)">`AutomationNull`</SwmToken>?"}
%%     node1 -->|"Yes"| node2["Return null constant of parameter type"]
%%     node1 -->|"No"| node3{"Is parameter type 'object' and argument type <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="262:21:21" line-data="            if (parameterType == typeof(object) &amp;&amp; argType == typeof(PSObject))">`PSObject`</SwmToken>?"}
%%     node3 -->|"Yes"| node4["Unwrap <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="262:21:21" line-data="            if (parameterType == typeof(object) &amp;&amp; argType == typeof(PSObject))">`PSObject`</SwmToken> to base value"]
%%     node3 -->|"No"| node5{"Is argument type assignable to parameter type?"}
%%     node5 -->|"Yes"| node6["Perform direct cast to parameter type"]
%%     node5 -->|"No"| node7{"Is casting to <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7132:35:37" line-data="            // via helper methods, and thus all arguments need to be casted to &#39;object&#39;. The ByRef-like types">`ByRef-like`</SwmToken> type allowed and applicable?"}
%%     node7 -->|"Yes"| node8["Attempt conversion via <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7132:35:37" line-data="            // via helper methods, and thus all arguments need to be casted to &#39;object&#39;. The ByRef-like types">`ByRef-like`</SwmToken> casting"]
%%     node7 -->|"No"| node9["Perform general conversion with error handling"]
%%     node8 -->|"Conversion successful"| node10["Return converted expression"]
%%     node8 -->|"Conversion failed"| node9
%% 
%%     click node1 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:256:258"
%%     click node2 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:258:259"
%%     click node3 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:262:265"
%%     click node4 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:264:265"
%%     click node5 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:268:271"
%%     click node6 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:270:271"
%%     click node7 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:274:283"
%%     click node8 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:276:280"
%%     click node9 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:291:314"
%%     click node10 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:279:280"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the business logic for casting and converting method arguments in <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="27:4:4" line-data="namespace Microsoft.PowerShell.Commands">`PowerShell`</SwmToken>, including handling special cases such as <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="256:10:10" line-data="            if (target.Value == AutomationNull.Value)">`AutomationNull`</SwmToken>, <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="262:21:21" line-data="            if (parameterType == typeof(object) &amp;&amp; argType == typeof(PSObject))">`PSObject`</SwmToken> unwrapping, direct casting, by-ref-like type casting, and general conversion with error handling.

<SwmSnippet path="/src/System.Management.Automation/engine/runtime/Binding/Binders.cs" line="248">

---

In <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="248:7:7" line-data="        internal static Expression CastOrConvertMethodArgument(this DynamicMetaObject target,">`CastOrConvertMethodArgument`</SwmToken>, it handles <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="256:10:10" line-data="            if (target.Value == AutomationNull.Value)">`AutomationNull`</SwmToken> by returning a null constant, unwraps <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="262:21:21" line-data="            if (parameterType == typeof(object) &amp;&amp; argType == typeof(PSObject))">`PSObject`</SwmToken> to its base object when converting to object, uses direct casting if possible, tries special casting for by-ref-like types if allowed, and falls back to conversion with exception handling. The next step continues conversion logic.

```c#
        internal static Expression CastOrConvertMethodArgument(this DynamicMetaObject target,
                                                               Type parameterType,
                                                               string parameterName,
                                                               string methodName,
                                                               bool allowCastingToByRefLikeType,
                                                               List<ParameterExpression> temps,
                                                               List<Expression> initTemps)
        {
            if (target.Value == AutomationNull.Value)
            {
                return Expression.Constant(null, parameterType);
            }

            var argType = target.LimitType;
            if (parameterType == typeof(object) && argType == typeof(PSObject))
            {
                return Expression.Call(CachedReflectionInfo.PSObject_Base, target.Expression.Cast(typeof(PSObject)));
            }

            // If the conversion can't fail, skip wrapping the conversion in try/catch so we generate less code.
            if (parameterType.IsAssignableFrom(argType))
            {
                return target.Expression.Cast(parameterType);
            }

            ConversionRank? rank = null;
            if (parameterType.IsByRefLike && allowCastingToByRefLikeType)
            {
                var conversionResult = PSConvertBinder.ConvertToByRefLikeTypeViaCasting(target, parameterType);
                if (conversionResult != null)
                {
                    return conversionResult;
                }

                rank = ConversionRank.None;
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/runtime/Binding/Binders.cs" line="3859">

---

<SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="3859:7:7" line-data="        internal static Expression ConvertToByRefLikeTypeViaCasting(DynamicMetaObject argument, Type resultType)">`ConvertToByRefLikeTypeViaCasting`</SwmToken> extracts the base object from the argument, verifies it's not null or a pure <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="3861:7:7" line-data="            var baseObject = PSObject.Base(argument.Value);">`PSObject`</SwmToken>, checks if a cast conversion is possible using <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="3869:1:3" line-data="                LanguagePrimitives.FigureCastConversion(fromType, resultType, ref rank);">`LanguagePrimitives.FigureCastConversion`</SwmToken>, and if so, builds an expression to cast the base object to the target type. Otherwise, it returns null.

```c#
        internal static Expression ConvertToByRefLikeTypeViaCasting(DynamicMetaObject argument, Type resultType)
        {
            var baseObject = PSObject.Base(argument.Value);

            // Source value cannot be null or AutomationNull, and it cannot be a pure PSObject.
            if (baseObject != null && baseObject is not PSObject)
            {
                Type fromType = baseObject.GetType();
                ConversionRank rank = ConversionRank.None;

                LanguagePrimitives.FigureCastConversion(fromType, resultType, ref rank);
                if (rank != ConversionRank.None)
                {
                    var valueToConvert = baseObject == argument.Value
                        ? argument.Expression
                        : Expression.Call(CachedReflectionInfo.PSObject_Base, argument.Expression);

                    return Expression.Convert(valueToConvert.Cast(fromType), resultType);
                }
            }

            return null;
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/runtime/Binding/Binders.cs" line="285">

---

After returning from <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="248:7:7" line-data="        internal static Expression CastOrConvertMethodArgument(this DynamicMetaObject target,">`CastOrConvertMethodArgument`</SwmToken>, the function builds an expression block that tries the conversion, catches exceptions, converts them to argument conversion exceptions, and uses temporary variables to hold intermediate values and exceptions.

```c#
            var exceptionParam = Expression.Variable(typeof(Exception));
            var targetTemp = Expression.Variable(target.Expression.Type);
            bool debase = false;

            // ConstrainedLanguage note - calls to this conversion are covered by the method resolution algorithm
            // (which ignores method arguments with disallowed types)
            var conversion = rank == ConversionRank.None
                ? LanguagePrimitives.NoConversion
                : LanguagePrimitives.FigureConversion(target.Value, parameterType, out debase);
            var invokeConverter = PSConvertBinder.InvokeConverter(conversion, targetTemp, parameterType, debase, ExpressionCache.InvariantCulture);
            var expr =
                Expression.Block(new[] { targetTemp },
                    Expression.TryCatch(
                        Expression.Block(
                            Expression.Assign(targetTemp, target.Expression),
                            invokeConverter),
                        Expression.Catch(exceptionParam,
                            Expression.Block(
                                Expression.Call(CachedReflectionInfo.ExceptionHandlingOps_ConvertToArgumentConversionException,
                                                exceptionParam,
                                                Expression.Constant(parameterName),
                                                targetTemp.Cast(typeof(object)),
                                                Expression.Constant(methodName),
                                                Expression.Constant(parameterType, typeof(Type))),
                                Expression.Default(invokeConverter.Type)))));
            var tmp = Expression.Variable(expr.Type);
            temps.Add(tmp);
            initTemps.Add(Expression.Assign(tmp, expr));
            return tmp;
        }
```

---

</SwmSnippet>

### Constructing and invoking the method call with by-ref parameter handling

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start method invocation construction"] --> node2{"Constructor invocation?"}
    click node1 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7252:7327"
    node2 -->|"Yes"| node3{"Base constructor call?"}
    click node2 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7262:7279"
    node3 -->|"Yes"| node4["Create base constructor call"]
    click node3 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7264:7274"
    node3 -->|"No"| node5["Create normal constructor call"]
    click node4 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7269:7277"
    click node5 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7277:7278"
    node2 -->|"No"| node6{"Non-virtual instance method call?"}
    click node6 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7282:7299"
    node6 -->|"Yes"| node7["Create non-virtual method call"]
    click node7 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7284:7291"
    node6 -->|"No"| node8{"Static method?"}
    click node8 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7294:7299"
    node8 -->|"Yes"| node9["Create static method call"]
    click node9 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7294:7295"
    node8 -->|"No"| node10["Create normal instance method call"]
    click node10 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7296:7299"
    node4 --> node11{"Temporary variables present?"}
    node5 --> node11
    node7 --> node11
    node9 --> node11
    node10 --> node11
    node11 -->|"Yes"| node12{"Call return type void and copyOutTemps exist?"}
    click node11 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7308:7316"
    node11 -->|"No"| node15["Add logging to call"]
    click node15 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7323:7324"
    node12 -->|"Yes"| node13["Create return value variable and assign call"]
    click node12 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7310:7315"
    node13 --> node14["Add logging with temps"]
    click node13 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7312:7315"
    node14 --> node15
    click node14 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7318:7319"
    node15 --> node16["Return call expression"]
    click node16 openCode "src/System.Management.Automation/engine/runtime/Binding/Binders.cs:7326:7327"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start method invocation construction"] --> node2{"Constructor invocation?"}
%%     click node1 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7252:7327"
%%     node2 -->|"Yes"| node3{"Base constructor call?"}
%%     click node2 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7262:7279"
%%     node3 -->|"Yes"| node4["Create base constructor call"]
%%     click node3 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7264:7274"
%%     node3 -->|"No"| node5["Create normal constructor call"]
%%     click node4 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7269:7277"
%%     click node5 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7277:7278"
%%     node2 -->|"No"| node6{"Non-virtual instance method call?"}
%%     click node6 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7282:7299"
%%     node6 -->|"Yes"| node7["Create <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7131:20:22" line-data="            // Invoking a base constructor or a base method (non-virtual call) depends reflection invocation">`non-virtual`</SwmToken> method call"]
%%     click node7 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7284:7291"
%%     node6 -->|"No"| node8{"Static method?"}
%%     click node8 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7294:7299"
%%     node8 -->|"Yes"| node9["Create static method call"]
%%     click node9 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7294:7295"
%%     node8 -->|"No"| node10["Create normal instance method call"]
%%     click node10 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7296:7299"
%%     node4 --> node11{"Temporary variables present?"}
%%     node5 --> node11
%%     node7 --> node11
%%     node9 --> node11
%%     node10 --> node11
%%     node11 -->|"Yes"| node12{"Call return type void and <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7076:6:6" line-data="            List&lt;Expression&gt; copyOutTemps = new List&lt;Expression&gt;();">`copyOutTemps`</SwmToken> exist?"}
%%     click node11 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7308:7316"
%%     node11 -->|"No"| node15["Add logging to call"]
%%     click node15 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7323:7324"
%%     node12 -->|"Yes"| node13["Create return value variable and assign call"]
%%     click node12 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7310:7315"
%%     node13 --> node14["Add logging with temps"]
%%     click node13 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7312:7315"
%%     node14 --> node15
%%     click node14 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7318:7319"
%%     node15 --> node16["Return call expression"]
%%     click node16 openCode "<SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>:7326:7327"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/runtime/Binding/Binders.cs" line="7252">

---

After returning from <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="248:7:7" line-data="        internal static Expression CastOrConvertMethodArgument(this DynamicMetaObject target,">`CastOrConvertMethodArgument`</SwmToken>, the function wraps by-ref parameters using <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7225:15:15" line-data="                        if (args[i].Value is not PSReference)">`PSReference`</SwmToken>, builds the call expression based on invocation type (constructor, base ctor, <SwmToken path="src/System.Management.Automation/engine/runtime/Binding/Binders.cs" pos="7131:20:22" line-data="            // Invoking a base constructor or a base method (non-virtual call) depends reflection invocation">`non-virtual`</SwmToken>, static, or instance), adds logging, and constructs a block expression if temps are used.

```c#
                        argExprs[i] = convertedArg;
                        // If the converted arg is a byref-like type, then we log the original arg.
                        argsToLog.Add(convertedArg.Type.IsByRefLike
                            ? args[i].Expression
                            : convertedArg);
                    }
                }
            }

            Expression call;
            if (constructorInfo != null)
            {
                if (invocationType == MethodInvocationType.BaseCtor)
                {
                    var targetExpr = target.Value is PSObject
                        ? target.Expression.Cast(constructorInfo.DeclaringType)
                        : PSGetMemberBinder.GetTargetExpr(target, constructorInfo.DeclaringType);
                    call = Expression.Call(
                        CachedReflectionInfo.ClassOps_CallBaseCtor,
                        targetExpr,
                        Expression.Constant(constructorInfo, typeof(ConstructorInfo)),
                        Expression.NewArrayInit(typeof(object), argExprs.Select(static x => x.Cast(typeof(object)))));
                }
                else
                {
                    call = Expression.New(constructorInfo, argExprs);
                }
            }
            else
            {
                if (invocationType == MethodInvocationType.NonVirtual && !methodInfo.IsStatic)
                {
                    call = Expression.Call(
                        methodInfo.ReturnType == typeof(void)
                            ? CachedReflectionInfo.ClassOps_CallVoidMethodNonVirtually
                            : CachedReflectionInfo.ClassOps_CallMethodNonVirtually,
                        PSGetMemberBinder.GetTargetExpr(target, methodInfo.DeclaringType),
                        Expression.Constant(methodInfo, typeof(MethodInfo)),
                        Expression.NewArrayInit(typeof(object), argExprs.Select(static x => x.Cast(typeof(object)))));
                }
                else
                {
                    call = methodInfo.IsStatic
                           ? Expression.Call(methodInfo, argExprs)
                           : Expression.Call(
                               PSGetMemberBinder.GetTargetExpr(target, methodInfo.DeclaringType),
                               methodInfo, argExprs);
                }
            }

            // We need to add one expression to log the .NET invocation before actually invoking:
            //  - Log method invocation to AMSI Notifications (can throw PSSecurityException)
            //  - Invoke method
            string targetName = mi.ReflectedType?.FullName ?? string.Empty;
            string methodName = mi.Name is ".ctor" ? "new" : mi.Name;

            if (temps.Count > 0)
            {
                if (call.Type != typeof(void) && copyOutTemps.Count > 0)
                {
                    var retValue = Expression.Variable(call.Type);
                    temps.Add(retValue);
                    call = Expression.Assign(retValue, call);
                    copyOutTemps.Add(retValue);
                }

                AddMemberInvocationLogging(initTemps, targetName, methodName, argsToLog);
                call = Expression.Block(call.Type, temps, initTemps.Append(call).Concat(copyOutTemps));
            }
            else
            {
                call = AddMemberInvocationLogging(call, targetName, methodName, argsToLog);
            }

            return call;
        }
```

---

</SwmSnippet>

## Handling rename result and conditional restart

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start rename computer operation"] --> node2{"Did rename succeed? (retVal == 0)"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1515:1557"
    node2 -->|"No"| node3["Report rename failure error"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1522:1528"
    node2 -->|"Yes"| node4["Set successful flag"]
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1529:1532"
    node4 --> node5{"Is PassThru specified?"}
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1534:1537"
    node5 -->|"Yes"| node6["Output rename status object"]
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1536:1537"
    node5 -->|"No"| node7["Skip output"]
    node6 --> node7
    node7 --> node8{"Is Restart specified?"}
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1538:1539"
    node8 -->|"Yes"| node9["Restart the computer"]
    click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1540:1555"
    node8 -->|"No"| node10["End operation"]
    click node9 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1541:1555"
    node9 --> node10
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start rename computer operation"] --> node2{"Did rename succeed? (<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1439:3:3" line-data="            int retVal;">`retVal`</SwmToken> == 0)"}
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1515:1557"
%%     node2 -->|"No"| node3["Report rename failure error"]
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1522:1528"
%%     node2 -->|"Yes"| node4["Set successful flag"]
%%     click node4 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1529:1532"
%%     node4 --> node5{"Is <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1534:4:4" line-data="                        if (PassThru)">`PassThru`</SwmToken> specified?"}
%%     click node5 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1534:1537"
%%     node5 -->|"Yes"| node6["Output rename status object"]
%%     click node6 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1536:1537"
%%     node5 -->|"No"| node7["Skip output"]
%%     node6 --> node7
%%     node7 --> node8{"Is Restart specified?"}
%%     click node7 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1538:1539"
%%     node8 -->|"Yes"| node9["Restart the computer"]
%%     click node8 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1540:1555"
%%     node8 -->|"No"| node10["End operation"]
%%     click node9 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1541:1555"
%%     node9 --> node10
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="1515">

---

After invoking the rename method and returning from <SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>, the function checks the result, reports errors if rename failed, sets success flags, outputs status if <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1534:4:4" line-data="                        if (PassThru)">`PassThru`</SwmToken> is set, and if restart is requested, calls <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1545:3:3" line-data="                                ComputerWMIHelper.InvokeWin32ShutdownUsingWsman(">`InvokeWin32ShutdownUsingWsman`</SwmToken> to reboot the system. Otherwise, it warns that a restart is needed.

```c#
                            retVal = Convert.ToInt32(result.ReturnValue.Value, CultureInfo.CurrentCulture);
                        }
                        else
                        {
                            retVal = InternalTestHooks.TestRenameComputerResults;
                        }

                        if (retVal != 0)
                        {
                            var ex = new Win32Exception(retVal);
                            string errMsg = StringUtil.Format(ComputerResources.FailToRename, computerName, newName, ex.Message);
                            ErrorRecord error = new(new InvalidOperationException(errMsg), "FailToRenameComputer", ErrorCategory.OperationStopped, computerName);
                            WriteError(error);
                        }
                        else
                        {
                            successful = true;
                        }

                        if (PassThru)
                        {
                            WriteObject(ComputerWMIHelper.GetRenameComputerStatusObject(retVal, newName, computerName));
                        }

                        if (successful)
                        {
                            if (_restart)
                            {
                                // If successful and the Restart parameter is specified, restart the computer
                                object[] flags = new object[] { 6, 0 };
                                ComputerWMIHelper.InvokeWin32ShutdownUsingWsman(
                                    this,
                                    isLocalhost,
                                    computerName,
                                    flags,
                                    credToUse,
                                    WsmanAuthentication,
                                    ComputerResources.RestartcomputerFailed,
                                    "RestartcomputerFailed",
                                    cancelTokenSource.Token);
                            }
                            else
                            {
```

---

</SwmSnippet>

## Performing shutdown or restart via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start shutdown process"] --> node2{"Is target localhost?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2068:2072"
    node2 -->|"Yes"| node3["Enable local shutdown privilege"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2070:2071"
    node2 -->|"No"| node4["Enable remote shutdown privilege"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2096:2097"
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2096:2097"
    node3 --> node5{"Is privilege enabled?"}
    node4 --> node5
    node5 -->|"No"| node6["Report privilege not enabled error and stop"]
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2098:2105"
    node6 --> node7["Return failure"]
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2102:2104"
    node5 -->|"Yes"| node7
    node7 --> node8["Create WS-Man session with appropriate credentials"]
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2107:2112"
    node8 --> node9["Invoke shutdown method with flags"]
    click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2113:2147"
    node9 --> node10{"Did shutdown succeed?"}
    click node9 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2149:2154"
    node10 -->|"Yes"| node11["Return success"]
    click node10 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2156:2167"
    node10 -->|"No"| node12["Report shutdown failure error and return failure"]
    click node12 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:2157:2163"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start shutdown process"] --> node2{"Is target localhost?"}
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2068:2072"
%%     node2 -->|"Yes"| node3["Enable local shutdown privilege"]
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2070:2071"
%%     node2 -->|"No"| node4["Enable remote shutdown privilege"]
%%     click node3 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2096:2097"
%%     click node4 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2096:2097"
%%     node3 --> node5{"Is privilege enabled?"}
%%     node4 --> node5
%%     node5 -->|"No"| node6["Report privilege not enabled error and stop"]
%%     click node5 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2098:2105"
%%     node6 --> node7["Return failure"]
%%     click node6 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2102:2104"
%%     node5 -->|"Yes"| node7
%%     node7 --> node8["Create WS-Man session with appropriate credentials"]
%%     click node7 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2107:2112"
%%     node8 --> node9["Invoke shutdown method with flags"]
%%     click node8 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2113:2147"
%%     node9 --> node10{"Did shutdown succeed?"}
%%     click node9 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2149:2154"
%%     node10 -->|"Yes"| node11["Return success"]
%%     click node10 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2156:2167"
%%     node10 -->|"No"| node12["Report shutdown failure error and return failure"]
%%     click node12 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:2157:2163"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of performing shutdown or restart operations on a local or remote machine via <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="955:5:5" line-data="                                    // CIM-WSMan in use. In this case, restart stage checking is done by using WMIv2,">`WSMan`</SwmToken> with privilege management.

| Category       | Rule Name                   | Description                                                                                                                                                       |
| -------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Local shutdown privilege    | If the target machine is localhost, the system must enable the local shutdown privilege before proceeding.                                                        |
| Business logic | Remote shutdown privilege   | If the target machine is remote, the system must enable the remote shutdown privilege before proceeding.                                                          |
| Business logic | Shutdown method invocation  | The shutdown method must be invoked differently for local and remote machines, using instance method invocation for local and class method invocation for remote. |
| Business logic | Operation timeout           | The shutdown operation must respect a timeout of 10 seconds for the WS-Man CIM session operations.                                                                |
| Business logic | Privilege state restoration | After the shutdown operation completes or fails, the system must restore the previous privilege state to maintain security integrity.                             |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="2068">

---

In <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="2068:7:7" line-data="        internal static bool InvokeWin32ShutdownUsingWsman(">`InvokeWin32ShutdownUsingWsman`</SwmToken>, it asserts the flags array length, enables shutdown privileges differently for local and remote, creates a CIM session with timeout and resource URI prefix, and invokes the shutdown method differently for local (instance) and remote (class) machines. It uses repository helpers for constants and session creation. Next, it calls <SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath> for dynamic invocation.

```c#
        internal static bool InvokeWin32ShutdownUsingWsman(
            PSCmdlet cmdlet,
            bool isLocalhost,
            string computerName,
            object[] flags,
            PSCredential credential,
            string authentication,
            string formatErrorMessage,
            string ErrorFQEID,
            CancellationToken cancelToken)
        {
            Dbg.Diagnostics.Assert(flags.Length == 2, "Caller need to verify the flags passed in");

            bool isSuccess = false;
            string targetMachine = isLocalhost ? "localhost" : computerName;
            string authInUse = isLocalhost ? null : authentication;
            PSCredential credInUse = isLocalhost ? null : credential;
            var currentPrivilegeState = new PlatformInvokes.TOKEN_PRIVILEGE();
            var operationOptions = new CimOperationOptions
            {
                Timeout = TimeSpan.FromMilliseconds(10000),
                CancellationToken = cancelToken,
                // This prefix works against all versions of the WinRM server stack, both win8 and win7
                ResourceUriPrefix = new Uri(ComputerWMIHelper.CimUriPrefix)
            };

            try
            {
                if (!(isLocalhost && PlatformInvokes.EnableTokenPrivilege(ComputerWMIHelper.SE_SHUTDOWN_NAME, ref currentPrivilegeState)) &&
                    !(!isLocalhost && PlatformInvokes.EnableTokenPrivilege(ComputerWMIHelper.SE_REMOTE_SHUTDOWN_NAME, ref currentPrivilegeState)))
                {
                    string message =
                        StringUtil.Format(ComputerResources.PrivilegeNotEnabled, computerName,
                            isLocalhost ? ComputerWMIHelper.SE_SHUTDOWN_NAME : ComputerWMIHelper.SE_REMOTE_SHUTDOWN_NAME);
                    ErrorRecord errorRecord = new(new InvalidOperationException(message), "PrivilegeNotEnabled", ErrorCategory.InvalidOperation, null);
                    cmdlet.WriteError(errorRecord);
                    return false;
                }

                using (CimSession cimSession = RemoteDiscoveryHelper.CreateCimSession(targetMachine, credInUse, authInUse, isLocalhost, cmdlet, cancelToken))
                {
                    var methodParameters = new CimMethodParametersCollection();
                    int retVal;
                    methodParameters.Add(CimMethodParameter.Create(
                        "Flags",
                        flags[0],
                        Microsoft.Management.Infrastructure.CimType.SInt32,
                        CimFlags.None));

                    methodParameters.Add(CimMethodParameter.Create(
                        "Reserved",
                        flags[1],
                        Microsoft.Management.Infrastructure.CimType.SInt32,
                        CimFlags.None));

                    if (!InternalTestHooks.TestStopComputer)
                    {
                        CimMethodResult result = null;

                        if (isLocalhost)
                        {
                            // Win32_ComputerSystem is a singleton hence FirstOrDefault() return the only instance returned by EnumerateInstances.
                            var computerSystem = cimSession.EnumerateInstances(ComputerWMIHelper.CimOperatingSystemNamespace, ComputerWMIHelper.WMI_Class_OperatingSystem).FirstOrDefault();

                            result = cimSession.InvokeMethod(
                                ComputerWMIHelper.CimOperatingSystemNamespace,
                                computerSystem,
                                ComputerWMIHelper.CimOperatingSystemShutdownMethod,
                                methodParameters,
                                operationOptions);
                        }
                        else
                        {
                            result = cimSession.InvokeMethod(
                                ComputerWMIHelper.CimOperatingSystemNamespace,
                                ComputerWMIHelper.WMI_Class_OperatingSystem,
                                ComputerWMIHelper.CimOperatingSystemShutdownMethod,
                                methodParameters,
                                operationOptions);
                        }

```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="2149">

---

After returning from <SwmPath>[src/…/Binding/Binders.cs](src/System.Management.Automation/engine/runtime/Binding/Binders.cs)</SwmPath>, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1545:3:3" line-data="                                ComputerWMIHelper.InvokeWin32ShutdownUsingWsman(">`InvokeWin32ShutdownUsingWsman`</SwmToken> converts the shutdown result, reports errors if any, sets success flags, and uses repository helpers for constants and error messages.

```c#
                        retVal = Convert.ToInt32(result.ReturnValue.Value, CultureInfo.CurrentCulture);
                    }
                    else
                    {
                        retVal = InternalTestHooks.TestStopComputerResults;
                    }

                    if (retVal != 0)
                    {
                        var ex = new Win32Exception(retVal);
                        string errMsg = StringUtil.Format(formatErrorMessage, computerName, ex.Message);
                        ErrorRecord error = new(
                            new InvalidOperationException(errMsg), ErrorFQEID, ErrorCategory.OperationStopped, computerName);
                        cmdlet.WriteError(error);
                    }
                    else
                    {
                        isSuccess = true;
                    }
                }
            }
            catch (CimException ex)
            {
                string errMsg = StringUtil.Format(formatErrorMessage, computerName, ex.Message);
                ErrorRecord error = new(new InvalidOperationException(errMsg), ErrorFQEID,
                                                    ErrorCategory.OperationStopped, computerName);
                cmdlet.WriteError(error);
            }
            catch (Exception ex)
            {
                string errMsg = StringUtil.Format(formatErrorMessage, computerName, ex.Message);
                ErrorRecord error = new(new InvalidOperationException(errMsg), ErrorFQEID,
                                                    ErrorCategory.OperationStopped, computerName);
                cmdlet.WriteError(error);
            }
            finally
            {
                // Restore the previous privilege state if something unexpected happened
                PlatformInvokes.RestoreTokenPrivilege(
                    isLocalhost ? ComputerWMIHelper.SE_SHUTDOWN_NAME : ComputerWMIHelper.SE_REMOTE_SHUTDOWN_NAME, ref currentPrivilegeState);
            }

            return isSuccess;
        }
```

---

</SwmSnippet>

## Finalizing rename with error handling and warnings

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start rename operation on target computer"] --> node2["Attempt to rename computer remotely"]
    node2 --> node3{"Did rename operation throw an exception?"}
    node3 -->|"Yes"| node4["Write error message about failure to rename"]
    node3 -->|"No"| node5{"Is restart needed after rename?"}
    node5 -->|"Yes"| node6["Warn user that restart is needed to complete rename"]
    node5 -->|"No"| node7["Rename completed successfully without restart"]
    node4 --> node8["End operation with failure"]
    node6 --> node9["End operation with restart required"]
    node7 --> node10["End operation successfully"]

    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1558:1560"
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1558:1560"
    click node3 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1564:1577"
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1566:1576"
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1558:1560"
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1558:1560"
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1558:1560"
    click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1577:1578"
    click node9 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1577:1578"
    click node10 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs:1577:1578"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start rename operation on target computer"] --> node2["Attempt to rename computer remotely"]
%%     node2 --> node3{"Did rename operation throw an exception?"}
%%     node3 -->|"Yes"| node4["Write error message about failure to rename"]
%%     node3 -->|"No"| node5{"Is restart needed after rename?"}
%%     node5 -->|"Yes"| node6["Warn user that restart is needed to complete rename"]
%%     node5 -->|"No"| node7["Rename completed successfully without restart"]
%%     node4 --> node8["End operation with failure"]
%%     node6 --> node9["End operation with restart required"]
%%     node7 --> node10["End operation successfully"]
%% 
%%     click node1 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1558:1560"
%%     click node2 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1558:1560"
%%     click node3 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1564:1577"
%%     click node4 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1566:1576"
%%     click node5 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1558:1560"
%%     click node6 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1558:1560"
%%     click node7 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1558:1560"
%%     click node8 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1577:1578"
%%     click node9 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1577:1578"
%%     click node10 openCode "<SwmPath>[src/…/management/Computer.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs)</SwmPath>:1577:1578"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" line="1558">

---

After returning from <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/Computer.cs" pos="1545:3:3" line-data="                                ComputerWMIHelper.InvokeWin32ShutdownUsingWsman(">`InvokeWin32ShutdownUsingWsman`</SwmToken>, the function warns if restart isn't requested, and catches connection errors to report them properly, finalizing the rename process.

```c#
                                WriteWarning(StringUtil.Format(ComputerResources.RestartNeeded, null, computerName));
                            }
                        }
                    }
                }
            }
            catch (CimException ex)
            {
                string errMsg = StringUtil.Format(ComputerResources.FailToConnectToComputer, computerName, ex.Message);
                ErrorRecord error = new(new InvalidOperationException(errMsg), "RenameComputerException",
                                                    ErrorCategory.OperationStopped, computerName);
                WriteError(error);
            }
            catch (Exception ex)
            {
                string errMsg = StringUtil.Format(ComputerResources.FailToConnectToComputer, computerName, ex.Message);
                ErrorRecord error = new(new InvalidOperationException(errMsg), "RenameComputerException",
                                                    ErrorCategory.OperationStopped, computerName);
                WriteError(error);
            }
        }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
