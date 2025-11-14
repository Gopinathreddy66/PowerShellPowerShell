---
title: Ordering input objects flow
---
This document explains how input objects are ordered based on specified properties to support sorting and grouping commands. It details the preparation of ordering parameters, evaluation of sorting expressions, and finalization of ordered entries with type checks.

```mermaid
flowchart TD
 node1["Initializing and Preparing Ordering Parameters"]:::HeadingStyle --> node2{"Are sorting parameters provided?
(Creating and Evaluating Order Entries)"}:::HeadingStyle
 node2 -->|"No"| node3["Evaluate whole input object for ordering
(Evaluating Properties for Ordering)"]:::HeadingStyle
 node2 -->|"Yes"| node4["Evaluate sorting expressions for each property
(Evaluating Properties for Ordering)"]:::HeadingStyle
 node3 --> node5["Finalizing Order Entries and Updating Type Info"]:::HeadingStyle
 node4 --> node5["Finalizing Order Entries and Updating Type Info"]:::HeadingStyle

click node1 goToHeading "Initializing and Preparing Ordering Parameters"
click node2 goToHeading "Creating and Evaluating Order Entries"
click node3 goToHeading "Evaluating Properties for Ordering"
click node4 goToHeading "Evaluating Properties for Ordering"
click node5 goToHeading "Finalizing Order Entries and Updating Type Info"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Initializing and Preparing Ordering Parameters

This section initializes ordering parameters and processes expressions to set up how objects will be ordered, validates parameters to avoid conflicts, and prepares sorting structures for grouping or sorting commands.

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="387">

---

We initialize ordering parameters and process expressions to set up how objects will be ordered, then validate parameters and prepare sorting structures.

```c#
        protected override void ProcessRecord()
        {
            if (InputObject != null && InputObject != AutomationNull.Value)
            {
                OrderByPropertyEntry currentEntry;

                if (!_hasProcessedFirstInputObject)
                {
                    Property ??= OrderByProperty.GetDefaultKeyPropertySet(InputObject);

                    _orderByProperty.ProcessExpressionParameter(this, Property);

```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="237">

---

In <SwmToken path="src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" pos="237:5:5" line-data="        internal void ProcessExpressionParameter(">`ProcessExpressionParameter`</SwmToken>, the function picks a <SwmToken path="src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" pos="243:1:1" line-data="            ParameterProcessor processor = cmdlet is SortObjectCommand ?">`ParameterProcessor`</SwmToken> depending on whether the cmdlet is a sort or group command. It processes the expression parameters, then splits them into those with and without wildcards. This categorization determines how parameters are expanded and evaluated later.

```c#
        internal void ProcessExpressionParameter(
            PSCmdlet cmdlet,
            object[] expr)
        {
            TerminatingErrorContext invocationContext = new(cmdlet);
            // compare-object and group-object use the same definition here
            ParameterProcessor processor = cmdlet is SortObjectCommand ?
                new ParameterProcessor(new SortObjectExpressionParameterDefinition()) :
                new ParameterProcessor(new GroupObjectExpressionParameterDefinition());

            if (expr != null)
            {
                if (_unexpandedParameterList == null)
                {
                    _unexpandedParameterList = processor.ProcessParameters(expr, invocationContext);

                    foreach (MshParameter unexpandedParameter in _unexpandedParameterList)
                    {
                        PSPropertyExpression mshExpression = (PSPropertyExpression)unexpandedParameter.GetEntry(FormatParameterDefinitionKeys.ExpressionEntryKey);
                        if (!mshExpression.HasWildCardCharacters) // this special cases 1) script blocks and 2) wildcard-less strings
                        {
                            _mshParameterList.Add(unexpandedParameter);
                        }
                        else
                        {
                            _unExpandedParametersWithWildCardPattern ??= new List<MshParameter>();

                            _unExpandedParametersWithWildCardPattern.Add(unexpandedParameter);
                        }
                    }
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="399">

---

We validate parameters to avoid conflicting output formats, then create the initial order entry and set up sorting order flags.

```c#
                    if (AsString && !AsHashTable)
                    {
                        ArgumentException ex = new(UtilityCommonStrings.GroupObjectWithHashTable);
                        ErrorRecord er = new(ex, "ArgumentException", ErrorCategory.InvalidArgument, AsString);
                        ThrowTerminatingError(er);
                    }

                    if (AsHashTable && !AsString && (Property != null && (Property.Length > 1 || _orderByProperty.MshParameterList.Count > 1)))
                    {
                        ArgumentException ex = new(UtilityCommonStrings.GroupObjectSingleProperty);
                        ErrorRecord er = new(ex, "ArgumentException", ErrorCategory.InvalidArgument, Property);
                        ThrowTerminatingError(er);
                    }

                    currentEntry = _orderByProperty.CreateOrderByPropertyEntry(this, InputObject, CaseSensitive, _cultureInfo);
                    bool[] ascending = new bool[currentEntry.orderValues.Count];
                    for (int index = 0; index < currentEntry.orderValues.Count; index++)
                    {
                        ascending[index] = true;
                    }
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="420">

---

Here we create order entries for each input object and add them to a list for sorting. We also update type info to detect if property types differ, which influences sorting behavior.

```c#
                    _orderByPropertyComparer = new OrderByPropertyComparer(ascending, _cultureInfo, CaseSensitive);

                    _hasProcessedFirstInputObject = true;
                }
                else
                {
                    currentEntry = _orderByProperty.CreateOrderByPropertyEntry(this, InputObject, CaseSensitive, _cultureInfo);
                }

```

---

</SwmSnippet>

## Creating and Evaluating Order Entries

This section describes the process of creating and evaluating order entries for sorting objects based on specified properties, handling wildcard expansions, and managing errors and debug messages.

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="497">

---

In this function, we first expand any wildcard parameters on the input object, then process the object to evaluate ordering properties. We collect errors and debug messages during this process and write them to the cmdlet. This relies on class fields that hold parameter info set earlier.

```c#
        internal OrderByPropertyEntry CreateOrderByPropertyEntry(
            PSCmdlet cmdlet,
            PSObject inputObject,
            bool isCaseSensitive,
            CultureInfo cultureInfo)
        {
            Diagnostics.Assert(cmdlet != null, "cmdlet must be an instance");

            if (_unExpandedParametersWithWildCardPattern != null)
            {
                ExpandExpressions(inputObject, _unExpandedParametersWithWildCardPattern, _mshParameterList);
            }

            List<ErrorRecord> evaluationErrors = new();
            List<string> propertyNotFoundMsgs = new();
            OrderByPropertyEntry result =
                OrderByPropertyEntryEvaluationHelper.ProcessObject(inputObject, _mshParameterList, evaluationErrors, propertyNotFoundMsgs, isCaseSensitive, cultureInfo);
            foreach (ErrorRecord err in evaluationErrors)
            {
                cmdlet.WriteError(err);
            }

```

---

</SwmSnippet>

### Evaluating Properties for Ordering

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start processing input object"] --> node2{"Are sorting parameters provided?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:541:570"
    node2 -->|"No"| node3["Create order entry based on whole input object"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:550:556"
    node3 --> node6["Return order entry"]
    click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:569:570"
    node2 -->|"Yes"| subgraph loop1["For each sorting parameter"]
        node4["Evaluate sorting expression and collect order values"]
        click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:559:567"
        node5{"Property not found message?"}
        node5 -->|"Yes"| node7["Add message to property not found list"]
        click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:563:566"
        node5 -->|"No"| node8["Continue to next parameter"]
    end
    loop1 --> node6

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start processing input object"] --> node2{"Are sorting parameters provided?"}
%%     click node1 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:541:570"
%%     node2 -->|"No"| node3["Create order entry based on whole input object"]
%%     click node3 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:550:556"
%%     node3 --> node6["Return order entry"]
%%     click node6 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:569:570"
%%     node2 -->|"Yes"| subgraph loop1["For each sorting parameter"]
%%         node4["Evaluate sorting expression and collect order values"]
%%         click node4 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:559:567"
%%         node5{"Property not found message?"}
%%         node5 -->|"Yes"| node7["Add message to property not found list"]
%%         click node7 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:563:566"
%%         node5 -->|"No"| node8["Continue to next parameter"]
%%     end
%%     loop1 --> node6
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section processes input objects to generate order entries for sorting, either using the whole object or specific sorting parameters.

| Category       | Rule Name                          | Description                                                                                                                 |
| -------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Default whole object sorting       | If no sorting parameters are provided, the entire input object is used as the order value for sorting.                      |
| Business logic | Evaluate sorting parameters        | When sorting parameters are provided, each parameter's sorting expression is evaluated to collect order values for sorting. |
| Business logic | Stable sorting with original index | The original index of the input object is recorded to ensure stable sorting when order values are equal.                    |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="541">

---

This function checks if there are parameters to evaluate. If none, it adds the whole input object as the order value. Otherwise, it evaluates each sorting expression and collects order values and errors. It also sets the original index for stable sorting.

```c#
        internal static OrderByPropertyEntry ProcessObject(PSObject inputObject, List<MshParameter> mshParameterList,
            List<ErrorRecord> errors, List<string> propertyNotFoundMsgs, bool isCaseSensitive = false, CultureInfo cultureInfo = null, int originalIndex = -1)
        {
            Diagnostics.Assert(errors != null, "errors cannot be null!");
            Diagnostics.Assert(propertyNotFoundMsgs != null, "propertyNotFoundMsgs cannot be null!");
            OrderByPropertyEntry entry = new();
            entry.inputObject = inputObject;
            entry.originalIndex = originalIndex;

            if (mshParameterList == null || mshParameterList.Count == 0)
            {
                // we do not have a property to evaluate, we sort on $_
                entry.orderValues.Add(new ObjectCommandPropertyValue(inputObject, isCaseSensitive, cultureInfo));
                entry.comparable = true;
                return entry;
            }

            // we need to compute the properties
            foreach (MshParameter p in mshParameterList)
            {
                string propertyNotFoundMsg = null;
                EvaluateSortingExpression(p, inputObject, entry.orderValues, errors, out propertyNotFoundMsg, ref entry.comparable);
                if (!string.IsNullOrEmpty(propertyNotFoundMsg))
                {
                    propertyNotFoundMsgs.Add(propertyNotFoundMsg);
                }
            }

            return entry;
        }
```

---

</SwmSnippet>

### Evaluating Sorting Expressions for Each Property

This section describes the evaluation of sorting expressions for each property in <SwmToken path="src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" pos="16:4:4" line-data="namespace Microsoft.PowerShell.Commands">`PowerShell`</SwmToken>'s sorting operations, determining how properties are processed to order output data.

See <SwmLink doc-title="Evaluating sorting expressions flow">[Evaluating sorting expressions flow](.swm%5Cevaluating-sorting-expressions-flow.274hdlnt.sw.md)</SwmLink>

### Reporting Errors and Debug Messages After Evaluation

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="519">

---

We output debug info about missing properties after evaluation to aid troubleshooting.

```c#
            foreach (string debugMsg in propertyNotFoundMsgs)
            {
                cmdlet.WriteDebug(debugMsg);
            }
```

---

</SwmSnippet>

## Finalizing Order Entries and Updating Type Info

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start processing grouped entries"] --> node2{"Are property types set?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:439:441"
    node2 -->|"No"| node3["Set property types from current entry"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:441:445"
    node3 --> node10["End processing"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:441:445"
    node2 -->|"Yes"| node4{"Do property types count match current entry?"}
    click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:447:451"
    node4 -->|"No"| node5["Mark types as different"]
    click node5 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:449:450"
    node5 --> node10
    node4 -->|"Yes"| subgraph loop1["For each property type"]
        node6["Compare current property type with candidate"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:456:460"
        node7{"Is current property type missing?"}
        click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:460:464"
        node7 -->|"Yes"| node8["Skip property"]
        click node8 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:462:464"
        node7 -->|"No"| node9{"Is there a type mismatch?"}
        click node9 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:466:478"
        node9 -->|"Yes"| node11{"Is candidate type missing?"}
        click node11 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:469:473"
        node11 -->|"Yes"| node12["Update candidate type"]
        click node12 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:471:472"
        node11 -->|"No"| node13["Mark types as different and stop checking"]
        click node13 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:474:478"
        node9 -->|"No"| node8
        node8 --> loop1
    end
    loop1 --> node10["End processing"]
    click node10 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:478:479"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start processing grouped entries"] --> node2{"Are property types set?"}
%%     click node1 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:439:441"
%%     node2 -->|"No"| node3["Set property types from current entry"]
%%     click node2 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:441:445"
%%     node3 --> node10["End processing"]
%%     click node3 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:441:445"
%%     node2 -->|"Yes"| node4{"Do property types count match current entry?"}
%%     click node4 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:447:451"
%%     node4 -->|"No"| node5["Mark types as different"]
%%     click node5 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:449:450"
%%     node5 --> node10
%%     node4 -->|"Yes"| subgraph loop1["For each property type"]
%%         node6["Compare current property type with candidate"]
%%         click node6 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:456:460"
%%         node7{"Is current property type missing?"}
%%         click node7 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:460:464"
%%         node7 -->|"Yes"| node8["Skip property"]
%%         click node8 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:462:464"
%%         node7 -->|"No"| node9{"Is there a type mismatch?"}
%%         click node9 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:466:478"
%%         node9 -->|"Yes"| node11{"Is candidate type missing?"}
%%         click node11 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:469:473"
%%         node11 -->|"Yes"| node12["Update candidate type"]
%%         click node12 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:471:472"
%%         node11 -->|"No"| node13["Mark types as different and stop checking"]
%%         click node13 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:474:478"
%%         node9 -->|"No"| node8
%%         node8 --> loop1
%%     end
%%     loop1 --> node10["End processing"]
%%     click node10 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:478:479"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="429">

---

After creating an order entry, we add it to the list of entries to order and update type info to check for mixed property types, which influences grouping behavior.

```c#
                _entriesToOrder.Add(currentEntry);

                var currentEntryOrderValues = currentEntry.orderValues;
                if (!_hasDifferentValueTypes)
                {
                    UpdateOrderPropertyTypeInfo(currentEntryOrderValues);
                }
            }
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="439">

---

This function checks the types of property values by unwrapping them with <SwmToken path="src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" pos="443:15:17" line-data="                _propertyTypesCandidate = currentEntryOrderValues.Select(static c =&gt; PSObject.Base(c.PropertyValue)?.GetType()).ToArray();">`PSObject.Base`</SwmToken>. It updates a candidate type list and flags if multiple different types are found, which affects grouping.

```c#
        private void UpdateOrderPropertyTypeInfo(List<ObjectCommandPropertyValue> currentEntryOrderValues)
        {
            if (_propertyTypesCandidate == null)
            {
                _propertyTypesCandidate = currentEntryOrderValues.Select(static c => PSObject.Base(c.PropertyValue)?.GetType()).ToArray();
                return;
            }

            if (_propertyTypesCandidate.Length != currentEntryOrderValues.Count)
            {
                _hasDifferentValueTypes = true;
                return;
            }

            // check all the types we group on.
            // if we find more than one set of types, _hasDifferentValueTypes is set to true,
            // and we are forced to take a slower code path when we group our objects
            for (int i = 0; i < _propertyTypesCandidate.Length; i++)
            {
                var candidateType = _propertyTypesCandidate[i];
                var propertyType = PSObject.Base(currentEntryOrderValues[i].PropertyValue)?.GetType();
                if (propertyType == null)
                {
                    // we ignore properties without values. We can always compare against null.
                    continue;
                }

                // if we haven't gotten a type for a property yet, update it when we do get a value
                if (propertyType != candidateType)
                {
                    if (candidateType == null)
                    {
                        _propertyTypesCandidate[i] = propertyType;
                    }
                    else
                    {
                        _hasDifferentValueTypes = true;
                        break;
                    }
                }
            }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
