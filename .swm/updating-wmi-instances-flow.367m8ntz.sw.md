---
title: Updating WMI Instances Flow
---
This document explains the flow of updating WMI instances on specified computers. The flow receives parameters about the WMI instances and target computers as input and either runs the update as a background job or performs it synchronously. It includes preparing or retrieving WMI objects, confirming updates with the user, performing the update, and outputting the results or job objects.

```mermaid
flowchart TD
  node1["Handling WMI instance updates and job execution logic
(Decide to run as job or not)"]
  node2["Retrieving or creating WMI objects for remote update
(Prepare or create WMI objects)"]
  node3["User confirms update? (Confirm update for each WMI object)"]
  node4["Perform WMI instance update
(Update WMI object and output result)"]
  node5["Skip update
(If user does not confirm)"]

  node1 -->|"Run as job?"| node2
  node2 --> node3
  node3 -->|"Yes"| node4
  node3 -->|"No"| node5
```

# Handling WMI instance updates and job execution logic

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Run as job?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:78:82"
    node1 -->|"Yes"| node2["Run operation as background job and exit"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1449:1458"
    node1 -->|"No"| node3["Prepare WMI instance or build management path"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:84:136"
    node3 --> loop1
    subgraph loop1["For each computer in ComputerName"]
        node4["Retrieving or creating WMI objects for remote update"]
        
        node5{"User confirms update?"}
        click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:151:153"
        node5 -->|"Yes"| node6["Perform WMI instance update"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:156:157"
        node5 -->|"No"| node7["Skip update"]
        node6 --> node8["Output update result"]
        click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:179:179"
        node7 --> node8
        node8 --> node4
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node4 goToHeading "Retrieving or creating WMI objects for remote update"
node4:::HeadingStyle

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Run as job?"}
%%     click node1 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:78:82"
%%     node1 -->|"Yes"| node2["Run operation as background job and exit"]
%%     click node2 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1449:1458"
%%     node1 -->|"No"| node3["Prepare WMI instance or build management path"]
%%     click node3 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:84:136"
%%     node3 --> loop1
%%     subgraph loop1["For each computer in <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="134:1:1" line-data="                        ComputerName = serverName;">`ComputerName`</SwmToken>"]
%%         node4["Retrieving or creating WMI objects for remote update"]
%%         
%%         node5{"User confirms update?"}
%%         click node5 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:151:153"
%%         node5 -->|"Yes"| node6["Perform WMI instance update"]
%%         click node6 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:156:157"
%%         node5 -->|"No"| node7["Skip update"]
%%         node6 --> node8["Output update result"]
%%         click node8 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:179:179"
%%         node7 --> node8
%%         node8 --> node4
%%     end
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
%% click node4 goToHeading "Retrieving or creating WMI objects for remote update"
%% node4:::HeadingStyle
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" line="76">

---

In <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="76:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken>, the function first checks if it should run as a job. If yes, it calls the job handler and returns early. This avoids doing the work twice and lets the job system handle the operation asynchronously.

```c#
        protected override void ProcessRecord()
        {
            if (this.AsJob)
            {
                RunAsJob("Set-WMIInstance");
                return;
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" line="1449">

---

<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1449:5:5" line-data="        internal void RunAsJob(string cmdletName)">`RunAsJob`</SwmToken> creates a job object using the current object's properties, ignoring the input string. It then adds this job to a repository in the current runspace and outputs the job object for pipeline use.

```c#
        internal void RunAsJob(string cmdletName)
        {
            PSWmiJob wmiJob = new PSWmiJob(this, ComputerName, this.ThrottleLimit, Job.GetCommandTextFromInvocationInfo(this.MyInvocation));
            if (_context != null)
            {
                ((System.Management.Automation.Runspaces.LocalRunspace)_context.CurrentRunspace).JobRepository.Add(wmiJob);
            }

            WriteObject(wmiJob);
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" line="84">

---

After returning from the job logic, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="76:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken> checks if an <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="84:4:4" line-data="            if (InputObject != null)">`InputObject`</SwmToken> is provided. If yes, it gets a <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="87:1:1" line-data="                ManagementObject mObj = null;">`ManagementObject`</SwmToken> from it and updates it. If not, it builds a <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="125:1:1" line-data="                ManagementPath mPath = null;">`ManagementPath`</SwmToken> and loops over computers to set instances remotely.

```c#
            if (InputObject != null)
            {
                object result = null;
                ManagementObject mObj = null;
                try
                {
                    PutOptions pOptions = new PutOptions();
                    mObj = SetWmiInstanceGetPipelineObject();
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" line="1383">

---

<SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1383:5:5" line-data="        internal ManagementObject SetWmiInstanceGetPipelineObject()">`SetWmiInstanceGetPipelineObject`</SwmToken> checks if <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1391:6:6" line-data="                if (wmiInstance.InputObject != null)">`InputObject`</SwmToken> is a class or instance, validates the update mode accordingly, clones or creates an instance, and applies any additional property arguments.

```c#
        internal ManagementObject SetWmiInstanceGetPipelineObject()
        {
            // Should only be called from Set-WMIInstance cmdlet
            ManagementObject mObj = null;
            var wmiInstance = this as SetWmiInstance;
            if (wmiInstance != null)
            {
                // Extra check
                if (wmiInstance.InputObject != null)
                {
                    if (wmiInstance.InputObject.GetType() == typeof(ManagementClass))
                    {
                        // Check if Flag specified is CreateOnly or not
                        if (wmiInstance.flagSpecified && wmiInstance.PutType != PutType.CreateOnly)
                        {
                            // Throw terminating error
                            ThrowTerminatingError(new ErrorRecord(
                            new InvalidOperationException(),
                            "CreateOnlyFlagNotSpecifiedWithClassPath",
                            ErrorCategory.InvalidOperation,
                            wmiInstance.PutType));
                        }

                        mObj = ((ManagementClass)wmiInstance.InputObject).CreateInstance();
                        wmiInstance.PutType = PutType.CreateOnly;
                    }
                    else
                    {
                        // Check if Flag specified is Updateonly or UpdateOrCreateOnly or not
                        if (wmiInstance.flagSpecified)
                        {
                            if (!(wmiInstance.PutType == PutType.UpdateOnly || wmiInstance.PutType == PutType.UpdateOrCreate))
                            {
                                // Throw terminating error
                                ThrowTerminatingError(new ErrorRecord(
                                new InvalidOperationException(),
                                "NonUpdateFlagSpecifiedWithInstancePath",
                                ErrorCategory.InvalidOperation,
                                wmiInstance.PutType));
                            }
                        }
                        else
                        {
                            wmiInstance.PutType = PutType.UpdateOrCreate;
                        }

                        mObj = (ManagementObject)wmiInstance.InputObject.Clone();
                    }

                    if (wmiInstance.Arguments != null)
                    {
                        IDictionaryEnumerator en = wmiInstance.Arguments.GetEnumerator();
                        while (en.MoveNext())
                        {
                            mObj[en.Key as string] = en.Value;
                        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" line="92">

---

After getting the management path, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="76:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken> loops over computers, gets WMI objects, updates them with the specified mode, handles errors, and writes results.

```c#
                    pOptions.Type = _putType;
                    if (mObj != null)
                    {
                        if (!ShouldProcess(mObj.Path.Path.ToString()))
                        {
                            return;
                        }

                        mObj.Put(pOptions);
                    }
                    else
                    {
                        InvalidOperationException exp = new InvalidOperationException();
                        throw exp;
                    }

                    result = mObj;
                }
                catch (ManagementException e)
                {
                    ErrorRecord errorRecord = new ErrorRecord(e, "SetWMIManagementException", ErrorCategory.InvalidOperation, null);
                    WriteError(errorRecord);
                }
                catch (System.Runtime.InteropServices.COMException e)
                {
                    ErrorRecord errorRecord = new ErrorRecord(e, "SetWMICOMException", ErrorCategory.InvalidOperation, null);
                    WriteError(errorRecord);
                }

                WriteObject(result);
            }
            else
            {
                ManagementPath mPath = null;
                // If Class is specified only CreateOnly flag is supported
                mPath = this.SetWmiInstanceBuildManagementPath();
                // If server name is specified loop through it.
                if (mPath != null)
                {
                    if (!(mPath.Server == "." && serverNameSpecified))
                    {
                        string[] serverName = new string[] { mPath.Server };
                        ComputerName = serverName;
                    }
                }

                ConnectionOptions options = GetConnectionOption();
                object result = null;
                ManagementObject mObject = null;
                foreach (string name in ComputerName)
                {
                    result = null;
                    try
                    {
                        mObject = this.SetWmiInstanceGetObject(mPath, name);
```

---

</SwmSnippet>

## Retrieving or creating WMI objects for remote update

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" line="1215">

---

In <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1215:5:5" line-data="        internal ManagementObject SetWmiInstanceGetObject(ManagementPath mPath, string serverName)">`SetWmiInstanceGetObject`</SwmToken>, the function casts 'this' to access cmdlet-specific properties, then checks if the path is a class or instance to create or get the WMI object accordingly.

```c#
        internal ManagementObject SetWmiInstanceGetObject(ManagementPath mPath, string serverName)
        {
            ConnectionOptions options = GetConnectionOption();
            ManagementObject mObject = null;
            var setObject = this as SetWmiInstance;
            if (setObject != null)
            {
                if (setObject.Path != null)
                {
                    mPath.Server = serverName;
                    ManagementScope mScope = new ManagementScope(mPath, options);
                    if (mPath.IsClass)
                    {
                        ManagementClass mClass = new ManagementClass(mPath);
                        mClass.Scope = mScope;
                        mObject = mClass.CreateInstance();
                    }
                    else
                    {
                        // This can throw if path does not exist caller should catch it.
                        ManagementObject mInstance = new ManagementObject(mPath);
                        mInstance.Scope = mScope;
                        try
                        {
                            mInstance.Get();
                        }
```

---

</SwmSnippet>

### Caching and retrieving analysis data for WMI operations

See <SwmLink doc-title="Retrieving analysis cache data flow">[Retrieving analysis cache data flow](.swm%5Cretrieving-analysis-cache-data-flow.3i4vddzu.sw.md)</SwmLink>

### Handling instance retrieval failures and fallback creation

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start: Attempt to get WMI instance"]
    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1241:1278"
    node1 --> node2{"Instance found?"}
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1241:1246"
    node2 -->|"Yes"| node3["Use existing instance"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1267:1270"
    node2 -->|"No"| node4{"Is setObject.Path valid?"}
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1248:1259"
    node4 -->|"Yes"| node5["Create new instance from class path"]
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1260:1276"
    node4 -->|"No"| node6["Fail due to invalid path"]
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1250:1258"
    node3 --> node7{"Arguments provided?"}
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1278:1284"
    node5 --> node7
    node7 -->|"Yes"| subgraph loop1["For each argument in setObject.Arguments"]
        node8["Set argument key-value on instance"]
        click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1280:1284"
    end
    node7 -->|"No"| node9["Return instance"]
    click node9 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs:1267:1270"
    node8 --> node9
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start: Attempt to get WMI instance"]
%%     click node1 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1241:1278"
%%     node1 --> node2{"Instance found?"}
%%     click node2 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1241:1246"
%%     node2 -->|"Yes"| node3["Use existing instance"]
%%     click node3 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1267:1270"
%%     node2 -->|"No"| node4{"Is <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1222:4:6" line-data="                if (setObject.Path != null)">`setObject.Path`</SwmToken> valid?"}
%%     click node4 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1248:1259"
%%     node4 -->|"Yes"| node5["Create new instance from class path"]
%%     click node5 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1260:1276"
%%     node4 -->|"No"| node6["Fail due to invalid path"]
%%     click node6 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1250:1258"
%%     node3 --> node7{"Arguments provided?"}
%%     click node7 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1278:1284"
%%     node5 --> node7
%%     node7 -->|"Yes"| subgraph loop1["For each argument in <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" pos="1278:4:6" line-data="                if (setObject.Arguments != null)">`setObject.Arguments`</SwmToken>"]
%%         node8["Set argument key-value on instance"]
%%         click node8 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1280:1284"
%%     end
%%     node7 -->|"No"| node9["Return instance"]
%%     click node9 openCode "<SwmPath>[src/…/management/WMIHelper.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs)</SwmPath>:1267:1270"
%%     node8 --> node9
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/WMIHelper.cs" line="1241">

---

After returning from AnalysisCache, <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="146:7:7" line-data="                        mObject = this.SetWmiInstanceGetObject(mPath, name);">`SetWmiInstanceGetObject`</SwmToken> catches not found errors, parses the path string to get class info, creates a new instance, and applies arguments if any.

```c#
                        catch (ManagementException e)
                        {
                            if (e.ErrorCode != ManagementStatus.NotFound)
                            {
                                throw;
                            }

                            int namespaceIndex = setObject.Path.IndexOf(':');
                            if (namespaceIndex == -1)
                            {
                                throw;
                            }

                            int classIndex = (setObject.Path.Substring(namespaceIndex)).IndexOf('.');
                            if (classIndex == -1)
                            {
                                throw;
                            }
                            // Get class object and create instance.
                            string newPath = setObject.Path.Substring(0, classIndex + namespaceIndex);
                            ManagementPath classPath = new ManagementPath(newPath);
                            ManagementClass mClass = new ManagementClass(classPath);
                            mClass.Scope = mScope;
                            mInstance = mClass.CreateInstance();
                        }

                        mObject = mInstance;
                    }
                }
                else
                {
                    ManagementScope scope = new ManagementScope(WMIHelper.GetScopeString(serverName, setObject.Namespace), options);
                    ManagementClass mClass = new ManagementClass(setObject.Class);
                    mClass.Scope = scope;
                    mObject = mClass.CreateInstance();
                }

                if (setObject.Arguments != null)
                {
                    IDictionaryEnumerator en = setObject.Arguments.GetEnumerator();
                    while (en.MoveNext())
                    {
                        mObject[en.Key as string] = en.Value;
                    }
```

---

</SwmSnippet>

## Finalizing WMI instance updates and error handling

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    Start["Start processing WMI instances"] --> loop1
    subgraph loop1["For each WMI object"]
        node1{"Does WMI object exist?"}
        node1 -->|"No"| node2["Throw error and stop"]
        node1 -->|"Yes"| node3{"User confirms update?"}
        node3 -->|"No"| node4["Skip update"]
        node3 -->|"Yes"| node5["Update WMI object"]
        node5 --> node6["Set result to updated object"]
        node4 --> node7["Next WMI object"]
        node6 --> node7
    end
    loop1 --> node8{"Is there a result?"}
    node8 -->|"Yes"| node9["Output updated object"]
    node8 -->|"No"| End["End processing"]

    click node1 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:149:151"
    click node2 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:160:162"
    click node3 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:151:153"
    click node4 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:153:154"
    click node5 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:156:157"
    click node6 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:164:165"
    click node7 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:153:154"
    click node8 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:177:179"
    click node9 openCode "src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs:179:180"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     Start["Start processing WMI instances"] --> loop1
%%     subgraph loop1["For each WMI object"]
%%         node1{"Does WMI object exist?"}
%%         node1 -->|"No"| node2["Throw error and stop"]
%%         node1 -->|"Yes"| node3{"User confirms update?"}
%%         node3 -->|"No"| node4["Skip update"]
%%         node3 -->|"Yes"| node5["Update WMI object"]
%%         node5 --> node6["Set result to updated object"]
%%         node4 --> node7["Next WMI object"]
%%         node6 --> node7
%%     end
%%     loop1 --> node8{"Is there a result?"}
%%     node8 -->|"Yes"| node9["Output updated object"]
%%     node8 -->|"No"| End["End processing"]
%% 
%%     click node1 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:149:151"
%%     click node2 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:160:162"
%%     click node3 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:151:153"
%%     click node4 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:153:154"
%%     click node5 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:156:157"
%%     click node6 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:164:165"
%%     click node7 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:153:154"
%%     click node8 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:177:179"
%%     click node9 openCode "<SwmPath>[src/…/management/SetWMIInstanceCommand.cs](src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs)</SwmPath>:179:180"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" line="147">

---

Back in <SwmToken path="src/Microsoft.PowerShell.Commands.Management/commands/management/SetWMIInstanceCommand.cs" pos="76:7:7" line-data="        protected override void ProcessRecord()">`ProcessRecord`</SwmToken>, after getting the WMI object, the function updates it with the specified mode, handles errors, and writes the result if successful.

```c#
                        PutOptions pOptions = new PutOptions();
                        pOptions.Type = _putType;
                        if (mObject != null)
                        {
                            if (!ShouldProcess(mObject.Path.Path.ToString()))
                            {
                                continue;
                            }

                            mObject.Put(pOptions);
                        }
                        else
                        {
                            InvalidOperationException exp = new InvalidOperationException();
                            throw exp;
                        }

                        result = mObject;
                    }
                    catch (ManagementException e)
                    {
                        ErrorRecord errorRecord = new ErrorRecord(e, "SetWMIManagementException", ErrorCategory.InvalidOperation, null);
                        WriteError(errorRecord);
                    }
                    catch (System.Runtime.InteropServices.COMException e)
                    {
                        ErrorRecord errorRecord = new ErrorRecord(e, "SetWMICOMException", ErrorCategory.InvalidOperation, null);
                        WriteError(errorRecord);
                    }

                    if (result != null)
                    {
                        WriteObject(result);
                    }
                }
            }
        }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
