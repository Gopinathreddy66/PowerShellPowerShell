---
title: Grouping and sorting input objects flow
---
This document describes the flow of grouping and sorting input objects based on specified properties. The flow receives input objects and processes them to group and sort according to user-defined properties. It generates order entries by evaluating these objects and maintains type consistency to ensure proper grouping.

# Starting grouping with property initialization and parameter processing

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="387">

---

We initialize grouping keys from the first input object, prepare them for ordering, and validate output flags before continuing to parameter processing.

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

In this function we pick how to process parameters depending on the command type. Then we turn the raw expressions into parameter objects and split them into two groups: those with wildcards and those without. This split is key because wildcard parameters need special handling later on.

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

We validate flags, create an order entry for the input, and set up a comparer to sort order values ascending.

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

We create a comparer after the first input and mark it processed to handle ordering consistently for all inputs.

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

## Generating order entries with wildcard expansion and evaluation

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="497">

---

In this function we first expand any wildcard parameters against the input object to get concrete properties. Then we call a helper to evaluate the object with these parameters, collecting any errors or debug info. This prepares an order entry for grouping.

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

### Evaluating input objects against sorting parameters

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start processing input object"] --> node2{"Are there properties to sort by?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:541:570"
    node2 -->|"No"| node3["Create order entry with input object as sort value"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:550:556"
    node3 --> node7["Return order entry"]
    click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:569:570"
    node2 -->|"Yes"| subgraph loop1["For each property in property list"]
        node4["Evaluate sorting expression for property"]
        click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:559:567"
        node4 --> node5{"Property found?"}
        node5 -->|"No"| node6["Add property not found message"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:563:566"
        node5 -->|"Yes"| node8["Continue to next property"]
        node8 --> node4
    end
    loop1 --> node7

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start processing input object"] --> node2{"Are there properties to sort by?"}
%%     click node1 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:541:570"
%%     node2 -->|"No"| node3["Create order entry with input object as sort value"]
%%     click node3 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:550:556"
%%     node3 --> node7["Return order entry"]
%%     click node7 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:569:570"
%%     node2 -->|"Yes"| subgraph loop1["For each property in property list"]
%%         node4["Evaluate sorting expression for property"]
%%         click node4 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:559:567"
%%         node4 --> node5{"Property found?"}
%%         node5 -->|"No"| node6["Add property not found message"]
%%         click node6 openCode "<SwmPath>[src/…/utility/OrderObjectBase.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs)</SwmPath>:563:566"
%%         node5 -->|"Yes"| node8["Continue to next property"]
%%         node8 --> node4
%%     end
%%     loop1 --> node7
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="541">

---

Here we check if there are sorting parameters. If none, we just sort by the object itself. Otherwise, we evaluate each parameter to get order values and track if the object is comparable. We also keep the original index for stable sorting.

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

### Evaluating individual sorting expressions

See <SwmLink doc-title="Evaluating sorting expressions flow">[Evaluating sorting expressions flow](.swm%5Cevaluating-sorting-expressions-flow.x1tcr3gv.sw.md)</SwmLink>

### Handling evaluation results and reporting

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="519">

---

We report errors and debug info collected during evaluation to inform the user.

```c#
            foreach (string debugMsg in propertyNotFoundMsgs)
            {
                cmdlet.WriteDebug(debugMsg);
            }
```

---

</SwmSnippet>

## Adding order entries and maintaining type consistency

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node0["Start processing grouped entries"] --> loop1
    subgraph loop1["For each grouped entry"]
        node1["Add current entry to ordered list"]
        node2{"Grouped entries have different value types?"}
        node1 --> node2
        node2 -->|"No"| node3["Update order property type info"]
        node2 -->|"Yes"| node4["Skip update"]
        node3 --> node5["Proceed to next entry in loop"]
        node4 --> node5
    end
    node5 --> node6["End processing"]

    click node0 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:429:430"
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:429:430"
    click node2 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:432:435"
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:434:435"
    click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:432:435"
    click node5 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:429:436"
    click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs:436:437"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node0["Start processing grouped entries"] --> loop1
%%     subgraph loop1["For each grouped entry"]
%%         node1["Add current entry to ordered list"]
%%         node2{"Grouped entries have different value types?"}
%%         node1 --> node2
%%         node2 -->|"No"| node3["Update order property type info"]
%%         node2 -->|"Yes"| node4["Skip update"]
%%         node3 --> node5["Proceed to next entry in loop"]
%%         node4 --> node5
%%     end
%%     node5 --> node6["End processing"]
%% 
%%     click node0 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:429:430"
%%     click node1 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:429:430"
%%     click node2 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:432:435"
%%     click node3 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:434:435"
%%     click node4 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:432:435"
%%     click node5 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:429:436"
%%     click node6 openCode "<SwmPath>[src/…/utility/Group-Object.cs](src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs)</SwmPath>:436:437"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/Group-Object.cs" line="429">

---

We add the order entry and update type info to keep grouping consistent.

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

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
