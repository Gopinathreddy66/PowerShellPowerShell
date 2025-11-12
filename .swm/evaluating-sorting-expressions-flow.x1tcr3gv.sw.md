---
title: Evaluating sorting expressions flow
---
This document describes the flow of evaluating a sorting expression on an input object to extract values used for sorting. It resolves property names including handling hashtables and collects the corresponding values. It also manages missing properties and errors to ensure valid sorting data.

```mermaid
flowchart TD
 node1["Starting the sorting expression evaluation"]:::HeadingStyle
 click node1 goToHeading "Starting the sorting expression evaluation"
 node1 --> node2{"Is a script provided?
(Extracting values from the property expression)"}:::HeadingStyle
 click node2 goToHeading "Extracting values from the property expression"
 node2 -->|"Yes"| node3["Run script on target and get result
(Extracting values from the property expression)"]:::HeadingStyle
 click node3 goToHeading "Extracting values from the property expression"
 node2 -->|"No"| node4{"Match members on target
(Matching members and expanding property sets after wrapping)"}:::HeadingStyle
 click node4 goToHeading "Matching members and expanding property sets after wrapping"
 node4 -->|"Contains wildcard or exact match"| node5["Get final list of resolved members
(Matching members and expanding property sets after wrapping)"]:::HeadingStyle
 click node5 goToHeading "Matching members and expanding property sets after wrapping"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the sorting expression evaluation

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Evaluate sorting expression on input object"]
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:572:584"
    node1 --> node2{"Are there any results from the expression? (Count > 0)"}
    
    node2 -->|"No"| node3["Handling expression results and errors in sorting evaluation"]
    
    node2 -->|"Yes"| node8["Handling expression results and errors in sorting evaluation"]
    
    node8 --> loop1

    subgraph loop1["For each result in expressionResults"]
        node4{"Is there an exception in the result?"}
        
        node4 -->|"No"| node5["Handling expression results and errors in sorting evaluation"]
        
        node4 -->|"Yes"| node6["Handling expression results and errors in sorting evaluation"]
        
        node5 --> node4
        node6 --> node4
    end

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Handling expression results and errors in sorting evaluation"
node2:::HeadingStyle
click node3 goToHeading "Handling expression results and errors in sorting evaluation"
node3:::HeadingStyle
click node4 goToHeading "Handling expression results and errors in sorting evaluation"
node4:::HeadingStyle
click node5 goToHeading "Handling expression results and errors in sorting evaluation"
node5:::HeadingStyle
click node6 goToHeading "Handling expression results and errors in sorting evaluation"
node6:::HeadingStyle
click node8 goToHeading "Handling expression results and errors in sorting evaluation"
node8:::HeadingStyle
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="572">

---

We start by getting a property expression from the parameters, then call its `GetValues` method to fetch values from the input object, setting us up for the next steps.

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

## Extracting values from the property expression

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start retrieving values"]
    node1 --> node2{"Is a script provided?"}
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:284:285"
    node2 -->|"Yes"| node3["Run script on target and get result"]
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:289:295"
    node3 --> node4["Return result list with one item"]
    click node3 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:291:294"
    node4 --> end
    node2 -->|"No"| node5["Find properties on target"]
    click node5 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:297:298"
    node5 --> loop1
    subgraph loop1["For each property found"]
        node6["Get property value"]
        click node6 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:299:300"
        node7["Add value to results"]
        click node7 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:300:301"
        node6 --> node7
    end
    loop1 --> node8["Return list of all values"]
    click node8 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:303:304"
    node8 --> end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="284">

---

`GetValues` checks if the expression is a script block or a property name. If it's a script, it evaluates it once and returns the result. Otherwise, it resolves all matching property names on the target object and collects their values. This step breaks down the expression into concrete property accesses, which we need to evaluate sorting.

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

## Resolving property names on the target object

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is expression already resolved?"}
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:145:149"
    node1 -->|"Yes"| node2["Return expression"]
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:147:148"
    node1 -->|"No"| node3{"Is expression a script block?"}
    
    node3 -->|"Yes"| node4["Converting via parameterless constructor"]
    
    node3 -->|"No"| node5["Wrapping hashtables as PSCustomObjects"]
    
    node5 --> node6{"Property name has wildcards?"}
    click node6 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:167:210"
    node6 -->|"Yes"| node7["Find matching members with globbing"]
    click node7 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:170:180"
    node6 -->|"No"| node8["Find exact matching member"]
    click node8 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:185:209"
    node7 --> node9{"Members found?"}
    click node9 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:175:180"
    node9 -->|"No and was hashtable"| node10["Try matching on original hashtable"]
    click node10 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:177:179"
    node9 -->|"Yes"| node11["Use matched members"]
    node10 --> node11
    subgraph loop1["Expand property sets if requested"]
        node11 --> node12{"Member is property set and expand is true?"}
        click node12 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:217:237"
        node12 -->|"Yes"| node13["Expand property set members"]
        click node13 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:225:235"
        node12 -->|"No"| node14["Add member to list"]
        click node14 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:239:247"
        node13 --> node14
    end
    subgraph loop2["Remove duplicates and build final list"]
        node14 --> node15{"Member name unique?"}
        click node15 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:250:260"
        node15 -->|"Yes"| node16["Add to final resolved list"]
        click node16 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:258:262"
        node15 -->|"No"| node17["Skip duplicate"]
        node16 --> node18["Return resolved list"]
        node17 --> node18
    end
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node5 goToHeading "Wrapping hashtables as PSCustomObjects"
node5:::HeadingStyle
click node3 goToHeading "Converting hashtables to PSCustomObjects"
node3:::HeadingStyle
click node4 goToHeading "Converting via parameterless constructor"
node4:::HeadingStyle
```

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="141">

---

In `ResolveNames` we handle whether the expression is already resolved or a script block. Then we wrap hashtable targets as PSCustomObjects to unify property access. Next, we match property names with or without wildcards against the target's members. This prepares a list of resolved property expressions for value extraction.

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

### Wrapping hashtables as PSCustomObjects

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="353">

---

`IfHashtableWrapAsPSCustomObject` checks if the target is a hashtable and converts it to a PSCustomObject using `ConvertPSObjectToType`. This wrapping allows property expressions to work uniformly on hashtables as if they were objects with properties.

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

### Converting hashtables to PSCustomObjects

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is input PSObject null?"}
    click node1 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:1742:1743"
    node1 -->|"No"| node2["Create converter with no-argument constructor"]
    click node2 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:1744:1745"
    node2 --> node3["Convert PSObject to target type using converter"]
    click node3 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:1746:1746"
    node3 --> node4["Return converted object"]
    click node4 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:1746:1746"
    node1 -->|"Yes"| node5["Return null"]
    click node5 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:1749:1749"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="1740">

---

`ConvertPSObjectToType` uses reflection to find a parameterless constructor of the target type and delegates conversion to `ConvertViaNoArgumentConstructor`. It unwraps the base object from the PSObject and performs the conversion, assuming the target type can be instantiated without arguments.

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

### Converting via parameterless constructor

See <SwmLink doc-title="Object conversion flow">[Object conversion flow](\.swm\object-conversion-flow.i3wx5kfk.sw.md)</SwmLink>

### Matching members and expanding property sets after wrapping

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start resolving property names"] --> node2{"Contains wildcard characters?"}
    click node1 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:165:170"
    node2 -->|"Yes"| node3["Match members using wildcard"]
    click node2 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:167:181"
    node3 --> node4{"Is target a hashtable and no members matched?"}
    click node3 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:170:180"
    node4 -->|"Yes"| node5["Match members on original target"]
    click node4 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:175:180"
    node4 -->|"No"| node6["Use matched members"]
    click node5 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:177:180"
    node2 -->|"No"| node7["Try exact member match"]
    click node7 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:184:190"
    node7 --> node8{"Exact match found?"}
    click node8 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:187:193"
    node8 -->|"No"| node9{"Is target a hashtable?"}
    click node9 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:189:192"
    node9 -->|"Yes"| node10["Try exact match on original target"]
    click node10 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:191:192"
    node9 -->|"No"| node11{"Is target dynamic?"}
    click node11 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:193:199"
    node11 -->|"Yes"| node12["Create dynamic member"]
    click node12 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:198:199"
    node11 -->|"No"| node6
    node8 -->|"Yes"| node14["Use exact match"]
    click node14 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:203:208"
    node6 --> node15["Initialize temporary member list"]
    click node6 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:209:215"
    node5 --> node15
    node14 --> node15

    subgraph loop1["For each matched member"]
        node15 --> node16{"Is member a property set?"}
        click node15 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:215:248"
        node16 -->|"Yes and expansion requested"| node17["Expand property set into individual properties"]
        click node16 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:218:236"
        node16 -->|"No"| node18["Add member to temporary list"]
        click node18 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:239:247"
        node17 --> node18
    end

    node18 --> node19["Initialize unique member name set"]
    click node19 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:250:260"

    subgraph loop2["For each member in temporary list"]
        node19 --> node20{"Is member name unique?"}
        click node20 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:254:260"
        node20 -->|"Yes"| node21["Create resolved property expression and add to results"]
        click node21 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:258:262"
        node20 -->|"No"| node22["Skip duplicate member"]
    end

    node22 --> node23["Return list of resolved property expressions"]
    click node23 openCode "src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs:261:263"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/FormatAndOutput/common/Utilities/Mshexpression.cs" line="165">

---

After returning from `IfHashtableWrapAsPSCustomObject`, we match members on the wrapped target. If the property name has wildcards, we use globbing to find all matching members. If no matches and the target was a hashtable, we try the original target. Without wildcards, we try exact matches and handle dynamic objects. We also expand property sets if requested, collecting all referenced properties.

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

This part removes duplicate members and returns a list of unique resolved property expressions.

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

## Handling expression results and errors in sorting evaluation

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Are there any expression results?"}
    click node1 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:586:588"
    node1 -->|"No"| node2["Add placeholder for non-existing property"]
    click node2 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:590:591"
    node2 --> node3["Set property not found error message"]
    click node3 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:591:592"
    node3 --> node9["Finish evaluation"]
    node1 -->|"Yes"| loop1
    subgraph loop1["For each expression result"]
        node4{"Is there an exception in the result?"}
        click node4 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:599:600"
        node4 -->|"No"| node5["Add actual result value to order values"]
        click node5 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:601:602"
        node4 -->|"Yes"| node6["Record error and add null placeholder"]
        click node6 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:605:611"
    end
    loop1 --> node7["Mark results as comparable"]
    click node7 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:614:615"
    node7 --> node9
    node9["End of sorting expression evaluation"]
    click node9 openCode "src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs:592:593"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/Microsoft.PowerShell.Commands.Utility/commands/utility/OrderObjectBase.cs" line="586">

---

Back in `EvaluateSortingExpression`, after getting values from `GetValues`, we check if any results were returned. If none, we add a placeholder for a non-existing property and set a not found message. Otherwise, we add each result to the order values, handling exceptions by logging errors and adding a placeholder for null properties. We also mark the results as comparable.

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
