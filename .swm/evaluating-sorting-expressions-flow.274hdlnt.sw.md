---
title: Evaluating sorting expressions flow
---
This document describes the flow of evaluating sorting expressions by extracting property values from input objects to enable sorting. It explains how property names and script expressions are resolved and evaluated, how property members are matched and expanded, and how the resulting values are processed and marked as comparable for sorting.

```mermaid
flowchart TD
 node1["Starting the Sorting Expression Evaluation"]:::HeadingStyle
 click node1 goToHeading "Starting the Sorting Expression Evaluation"
 node1 --> node2["Retrieving Property Values from Input"]:::HeadingStyle
 click node2 goToHeading "Retrieving Property Values from Input"
 node2 --> node6{"Are there any property values?
(Processing Evaluated Property Values)"}:::HeadingStyle
 click node6 goToHeading "Processing Evaluated Property Values"
 node6 -- No --> node7["Add placeholder for missing property and set message
(Processing Evaluated Property Values)"]:::HeadingStyle
 click node7 goToHeading "Processing Evaluated Property Values"
 node6 -- Yes --> node3["Resolving Property Names to Expressions"]:::HeadingStyle
 click node3 goToHeading "Resolving Property Names to Expressions"
 node3 --> node5["Processing Evaluated Property Values
(Processing Evaluated Property Values)"]:::HeadingStyle
 click node5 goToHeading "Processing Evaluated Property Values"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the Sorting Expression Evaluation

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Get property values from input object"]
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:581:584"
    node1 --> node2{"Are there any property values?"}
    
    node2 -->|"No"| node3["Add placeholder for missing property and set 'property not found' message"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:590:592"
    node3 --> node9["Return with error message"]
    click node9 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:592:592"

    node2 -->|"Yes"| node4["Start processing each property value"]
    click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:597:615"

    subgraph loop1["For each property value"]
        node4 --> node5{"Was there an error evaluating this value?"}
        click node5 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:599:611"
        node5 -->|"No"| node6["Add property value to order list"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:601:602"
        node5 -->|"Yes"| node7["Add error placeholder"]
        click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:610:611"
        node6 --> node8["Continue to next property value"]
        node7 --> node8
        node8 --> node4
    end

    node4 --> node10["Mark results as comparable and return with property values"]
    click node10 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:614:615"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Retrieving Property Values from Input"
node2:::HeadingStyle
```

This section describes the process of evaluating sorting expressions by retrieving property values from input objects, handling errors, and preparing values for sorting.

| Category       | Rule Name                 | Description                                                                                                                                           |
| -------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Add valid property values | Only property values without evaluation errors are added to the order list used for sorting.                                                          |
| Business logic | Mark results comparable   | After processing all property values, the results must be marked as comparable if no errors prevent comparison, enabling consistent sorting behavior. |

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="572">

---

In `EvaluateSortingExpression` we get the property expression from p and call GetValues on it to fetch the values from the input object for sorting.

```c#
        private static void EvaluateSortingExpression(
            MshParameter p,
            PSObject inputObject,
            List<ObjectCommandPropertyValue> orderValues,
            List<ErrorRecord> errors,
            out string propertyNotFoundMsg,
            ref bool comparable)
        {
            // NOTE: we assume globbing was not allowed in input
            PSPropertyExpression ex = p.GetEntry(FormatParameterDefinitionKeys.ExpressionEntryKey) as PSPropertyExpression;

            // get the values, but do not expand aliases
            List<PSPropertyExpressionResult> expressionResults = ex.GetValues(inputObject, false, true);

```

---

</SwmSnippet>

## Retrieving Property Values from Input

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is there a script expression?"}
    node1 -->|"Yes"| node2["Evaluate script expression with error handling and return single result"]
    node1 -->|"No"| node3["Resolve property names with expand option"]
    
    subgraph loop1["For each resolved property name"]
        node3 --> node4["Evaluate property value with error handling"]
        node4 --> node5["Add result to return list"]
        node5 --> node7{"More resolved names?"}
        node7 -->|"Yes"| node3
        node7 -->|"No"| node6["Return list of results"]
    end
    
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:289:295"
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:291:294"
    click node3 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:297:301"
    click node4 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:299:300"
    click node5 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:300:301"
    click node6 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:303:304"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of retrieving property values from an input object, either by evaluating a script expression or by resolving property names with an option to expand.

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="284">

---

`GetValues` either evaluates a script expression or resolves property names on the target to get their values.

```c#
        public List<PSPropertyExpressionResult> GetValues(PSObject target, bool expand, bool eatExceptions)
        {
            List<PSPropertyExpressionResult> retVal = new List<PSPropertyExpressionResult>();

            // process the script case
            if (Script != null)
            {
                PSPropertyExpression scriptExpression = new PSPropertyExpression(Script);
                PSPropertyExpressionResult r = scriptExpression.GetValue(target, eatExceptions);
                retVal.Add(r);
                return retVal;
            }

            foreach (PSPropertyExpression resolvedName in ResolveNames(target, expand))
            {
                PSPropertyExpressionResult result = resolvedName.GetValue(target, eatExceptions);
                retVal.Add(result);
            }

            return retVal;
        }
```

---

</SwmSnippet>

## Resolving Property Names to Expressions

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is expression already resolved?"}
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:145:149"
    node1 -->|"Yes"| node2["Return expression"]
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:147:148"
    node1 -->|"No"| node3{"Is expression a script block?"}
    click node3 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:151:159"
    node3 -->|"Yes"| node4["Wrap and return script block"]
    click node4 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:154:158"
    node3 -->|"No"| node5["Matching and Expanding Property Members"]
    
    subgraph loop1["For each matched member"]
        node5 --> node6["Matching and Expanding Property Members"]
        
        node6 --> node5
    end
    node5 --> node7["Matching and Expanding Property Members"]
    
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node5 goToHeading "Matching and Expanding Property Members"
node5:::HeadingStyle
click node6 goToHeading "Matching and Expanding Property Members"
node6:::HeadingStyle
click node7 goToHeading "Matching and Expanding Property Members"
node7:::HeadingStyle
```

This section describes the process of resolving property names to expressions in PowerShell, handling different types of expressions and target objects to ensure uniform property access.

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="141">

---

In `ResolveNames` we first check if the expression is already resolved or is a script, returning early if so. Then we check if the target is a hashtable and wrap it as a PSCustomObject to allow property expressions to work uniformly. This wrapping is done by calling `IfHashtableWrapAsPSCustomObject`. We call this next to handle the differences in property access between hashtables and PSCustomObjects.

```c#
        public List<PSPropertyExpression> ResolveNames(PSObject target, bool expand)
        {
            List<PSPropertyExpression> retVal = new List<PSPropertyExpression>();

            if (_isResolved)
            {
                retVal.Add(this);
                return retVal;
            }

            if (Script != null)
            {
                // script block, just add it to the list and be done
                PSPropertyExpression ex = new PSPropertyExpression(Script);

                ex._isResolved = true;
                retVal.Add(ex);
                return retVal;
            }

            // If the object passed in is a hashtable, then turn it into a PSCustomObject so
            // that property expressions can work on it.
            var wrappedTarget = IfHashtableWrapAsPSCustomObject(target, out bool wasHashtable);

```

---

</SwmSnippet>

### Wrapping Hashtables for Property Access

This section describes the behavior of wrapping hashtables as PSCustomObjects to enable property access in PowerShell.

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="353">

---

`IfHashtableWrapAsPSCustomObject` checks if the target's base object is a hashtable. If so, it converts it to a PSCustomObject using `LanguagePrimitives.ConvertPSObjectToType`. This conversion enables property expressions to work on hashtables by treating them as objects with properties. We call the conversion next to create this PSCustomObject wrapper.

```c#
        private static PSObject IfHashtableWrapAsPSCustomObject(PSObject target, out bool wrapped)
        {
            wrapped = false;

            // If the object passed in is a hashtable, then turn it into a PSCustomObject so
            // that property expressions can work on it.
            if (PSObject.Base(target) is Hashtable targetAsHash)
            {
                wrapped = true;
                return (PSObject)(LanguagePrimitives.ConvertPSObjectToType(
                    targetAsHash,
                    typeof(PSObject),
                    recursion: false,
                    formatProvider: null,
                    ignoreUnknownMembers: true));
            }

            return target;
        }
```

---

</SwmSnippet>

### Converting Objects via Parameterless Constructor

This section describes the process of converting a PSObject to a target type using a parameterless constructor.

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="1740">

---

`ConvertPSObjectToType` uses reflection to find a parameterless constructor of the target type. It then creates a `ConvertViaNoArgumentConstructor` instance to handle the conversion of the base object of the PSObject to the target type. This step is necessary to create a PSCustomObject wrapper for hashtables. We call the converter's Convert method next to perform the actual conversion.

```c#
        public static object ConvertPSObjectToType(PSObject valueToConvert, Type resultType, bool recursion, IFormatProvider formatProvider, bool ignoreUnknownMembers)
        {
            if (valueToConvert != null)
            {
                ConstructorInfo toConstructor = resultType.GetConstructor(Type.EmptyTypes);
                ConvertViaNoArgumentConstructor noArgumentConstructorConverter = new ConvertViaNoArgumentConstructor(toConstructor, resultType);
                return noArgumentConstructorConverter.Convert(PSObject.Base(valueToConvert), resultType, recursion, (PSObject)valueToConvert, formatProvider, null, ignoreUnknownMembers);
            }

            return null;
        }
```

---

</SwmSnippet>

### Converting Objects Using No-Argument Constructor

This section explains the process and rules for converting objects using a no-argument constructor in PowerShell.

See <SwmLink doc-title="Object conversion flow">[Object conversion flow](\.swm\object-conversion-flow.hs8g9y9o.sw.md)</SwmLink>

### Matching and Expanding Property Members

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Property name contains wildcard?"}
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:167:182"
    node1 -->|"Yes"| node2["Match members with wildcard"]
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:170:174"
    node2 --> node3{"Is target a hashtable and no members found?"}
    click node3 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:175:180"
    node3 -->|"Yes"| node4["Fallback match members"]
    click node4 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:177:180"
    node3 -->|"No"| node5["Use matched members"]
    node1 -->|"No"| node6["Try exact match"]
    click node6 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:184:209"
    node6 --> node7{"Member found?"}
    click node7 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:187:203"
    node7 -->|"No"| node8["Try fallback or create dynamic member"]
    click node8 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:189:200"
    node7 -->|"Yes"| node5
    node4 --> node5

    subgraph loop1["Process each matched member"]
        node5 --> node9{"Is property set?"}
        click node9 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:217:237"
        node9 -->|"Yes"| node10["Expand property set if requested"]
        click node10 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:220:236"
        node10 --> node11["Add expanded properties to list"]
        click node11 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:229:235"
        node9 -->|"No"| node12["Add property or dynamic member to list"]
        click node12 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:238:247"
    end

    node11 --> node13["Initialize unique names set"]
    click node13 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:250:254"

    subgraph loop2["Remove duplicates and build final list"]
        node13 --> node14{"Is member name unique?"}
        click node14 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:255:263"
        node14 -->|"Yes"| node15["Add to final list"]
        click node15 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:258:262"
        node14 -->|"No"| node16["Skip duplicate"]
    end

    node15 --> node17["Return resolved property expressions"]
    click node17 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:261:263"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="165">

---

After wrapping, we match member names with or without wildcards, expand property sets if needed, and handle dynamic members.

```c#
            // we have a string value
            IEnumerable<PSMemberInfo> members;
            if (HasWildCardCharacters)
            {
                // get the members first: this will expand the globbing on each parameter
                members = wrappedTarget.Members.Match(
                    _stringValue,
                    PSMemberTypes.Properties | PSMemberTypes.PropertySet | PSMemberTypes.Dynamic);

                // if target was a hashtable and no result is found from the keys, then use property value if available
                if (wasHashtable && !members.Any())
                {
                    members = target.Members.Match(
                        _stringValue,
                        PSMemberTypes.Properties | PSMemberTypes.PropertySet | PSMemberTypes.Dynamic);
                }
            }
            else
            {
                // we have no globbing: try an exact match, because this is quicker.
                PSMemberInfo x = wrappedTarget.Members[_stringValue];

                if (x == null)
                {
                    if (wasHashtable)
                    {
                        x = target.Members[_stringValue];
                    }
                    else if (wrappedTarget.BaseObject is System.Dynamic.IDynamicMetaObjectProvider)
                    {
                        // We could check if GetDynamicMemberNames includes the name...  but
                        // GetDynamicMemberNames is only a hint, not a contract, so we'd want
                        // to attempt the binding whether it's in there or not.
                        x = new PSDynamicMember(_stringValue);
                    }
                }

                List<PSMemberInfo> temp = new List<PSMemberInfo>();
                if (x != null)
                {
                    temp.Add(x);
                }

                members = temp;
            }

            // we now have a list of members, we have to expand property sets
            // and remove duplicates
            List<PSMemberInfo> temporaryMemberList = new List<PSMemberInfo>();

            foreach (PSMemberInfo member in members)
            {
                // it can be a property set
                if (member is PSPropertySet propertySet)
                {
                    if (expand)
                    {
                        // NOTE: we expand the property set under the
                        // assumption that it contains property names that
                        // do not require any further expansion
                        Collection<string> references = propertySet.ReferencedPropertyNames;

                        for (int j = 0; j < references.Count; j++)
                        {
                            ReadOnlyPSMemberInfoCollection<PSPropertyInfo> propertyMembers =
                                                target.Properties.Match(references[j]);
                            for (int jj = 0; jj < propertyMembers.Count; jj++)
                            {
                                temporaryMemberList.Add(propertyMembers[jj]);
                            }
                        }
                    }
                }
                // it can be a property
                else if (member is PSPropertyInfo)
                {
                    temporaryMemberList.Add(member);
                }
                // it can be a dynamic member
                else if (member is PSDynamicMember)
                {
                    temporaryMemberList.Add(member);
                }
            }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="250">

---

We remove duplicate property names and return a list of unique, resolved property expressions.

```c#
            var allMembers = new HashSet<string>();

            // build the list of unique values: remove the possible duplicates
            // from property set expansion
            foreach (PSMemberInfo m in temporaryMemberList)
            {
                if (!allMembers.Contains(m.Name))
                {
                    PSPropertyExpression ex = new PSPropertyExpression(m.Name);

                    ex._isResolved = true;
                    retVal.Add(ex);
                    allMembers.Add(m.Name);
                }
            }
```

---

</SwmSnippet>

## Processing Evaluated Property Values

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there any results from the sorting expression?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:586:588"
    node1 -- No --> node2["Add placeholder for non-existing property"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:590:591"
    node2 --> node3["Set property not found message"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:591:592"

    node1 -- Yes --> subgraph loop1["For each result in expressionResults"]
        node4{"Did evaluation succeed without exception?"}
        click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:599:600"
        node4 -- Yes --> node5["Add result to order values"]
        click node5 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:601:602"
        node4 -- No --> node6["Add placeholder for null property and record error"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:605:611"
    end

    loop1 --> node7["Mark values as comparable"]
    click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:614:615"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="586">

---

Back in `EvaluateSortingExpression` after getting results from `GetValues`, we check if there are no results. If so, we add a placeholder for a non-existing property and set an error message. Otherwise, we iterate over results, adding valid ones wrapped in ObjectCommandPropertyValue and logging errors for exceptions, adding a null placeholder. We also mark the values as comparable.

```c#
            if (expressionResults.Count == 0)
            {
                // we did not get any result out of the expression:
                // we enter a null as a place holder
                orderValues.Add(ObjectCommandPropertyValue.NonExistingProperty);
                propertyNotFoundMsg = StringUtil.Format(SortObjectStrings.PropertyNotFound, ex.ToString());
                return;
            }

            propertyNotFoundMsg = null;
            // we obtained some results, enter them into the list
            foreach (PSPropertyExpressionResult r in expressionResults)
            {
                if (r.Exception == null)
                {
                    orderValues.Add(new ObjectCommandPropertyValue(r.Result));
                }
                else
                {
                    ErrorRecord errorRecord = new(
                        r.Exception,
                        "ExpressionEvaluation",
                        ErrorCategory.InvalidResult,
                        inputObject);
                    errors.Add(errorRecord);
                    orderValues.Add(ObjectCommandPropertyValue.ExistingNullProperty);
                }

                comparable = true;
            }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
