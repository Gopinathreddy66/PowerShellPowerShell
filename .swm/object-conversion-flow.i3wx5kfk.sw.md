---
title: Object conversion flow
---
This document explains the process of converting an input object or dictionary into an instance of a specified target type. It starts by verifying security conditions to ensure safe conversion, then sets the properties of the new object based on the input data. Finally, it manages the outcome of the conversion, either returning the constructed object or handling errors if the conversion fails.

# Starting conversion with security checks and property initialization

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="3974">

---

Here the function first checks if the current execution context allows property conversion based on language mode and system policy to avoid unsafe operations. Then it creates an instance of the target type and sets its properties from the input, which can be a PSObject or a dictionary. Calling SetObjectProperties next lets it handle the actual property assignment flexibly depending on the input type.

```c#
            internal object Convert(object valueToConvert,
                        Type resultType,
                        bool recursion,
                        PSObject originalValueToConvert,
                        IFormatProvider formatProvider,
                        TypeTable backupTable, bool ignoreUnknownMembers)
            {
                try
                {
                    ExecutionContext ecFromTLS = LocalPipeline.GetExecutionContextFromTLS();
                    object result = null;

                    // Setting arbitrary properties is dangerous, so we allow this only if
                    //  - It's running on a thread without Runspace; Or
                    //  - It's in FullLanguage but not because it's part of a parameter binding that is transitioning from ConstrainedLanguage to FullLanguage
                    // When this is invoked from a parameter binding in transition from ConstrainedLanguage environment to FullLanguage command, we disallow
                    // the property conversion because it's dangerous.
                    bool canProceedWithConversion = ecFromTLS == null || (ecFromTLS.LanguageMode == PSLanguageMode.FullLanguage && !ecFromTLS.LanguageModeTransitionInParameterBinding);
                    if (!canProceedWithConversion)
                    {
                        if (SystemPolicy.GetSystemLockdownPolicy() != SystemEnforcementMode.Audit)
                        {
                            throw InterpreterError.NewInterpreterException(
                                valueToConvert,
                                typeof(RuntimeException),
                                errorPosition: null,
                                "HashtableToObjectConversionNotSupportedInDataSection",
                                ParserStrings.HashtableToObjectConversionNotSupportedInDataSection,
                                resultType.ToString());
                        }

                        // When in audit mode, we report but don't enforce, so we will proceed with the conversion.
                        SystemPolicy.LogWDACAuditMessage(
                                context: ecFromTLS,
                                title: ExtendedTypeSystem.WDACHashTypeLogTitle,
                                message: StringUtil.Format(ExtendedTypeSystem.WDACHashTypeLogMessage, resultType.FullName),
                                fqid: "LanguageHashtableConversionNotAllowed",
                                dropIntoDebugger: true);
                    }

                    result = _constructor();
                    var psobject = valueToConvert as PSObject;
                    if (psobject != null)
                    {
                        // Use PSObject properties to perform conversion.
                        SetObjectProperties(result, psobject, resultType, CreateMemberNotFoundError, CreateMemberSetValueError, formatProvider, recursion, ignoreUnknownMembers);
                    }
                    else
                    {
                        // Use provided property dictionary to perform conversion.
                        // The method invocation is disabled for "Hashtable to Object conversion" (Win8:649519), but we need to keep it enabled for New-Object for compatibility to PSv2
                        IDictionary properties = valueToConvert as IDictionary;
                        SetObjectProperties(result, properties, resultType, CreateMemberNotFoundError, CreateMemberSetValueError, enableMethodCall: false);
                    }

```

---

</SwmSnippet>

## Handling property setting from PSObject and type name extraction

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is PSObject a deserialized instance of the target type?"}
    click node1 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4603:4604"
    node1 -->|"Yes"| subgraph loop1["Enumerate PSObject properties"]
        node2["Collect property names and values into dictionary"]
        click node2 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4608:4614"
    end
    node2 --> node3{"Is base object a dictionary?"}
    click node3 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4626:4628"
    node3 -->|"Yes"| node4["Set object properties from dictionary"]
    click node4 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4631:4631"
    node3 -->|"No"| node5{"Is base object a PSObject?"}
    click node5 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4636:4638"
    node5 -->|"Yes"| subgraph loop2["Enumerate base PSObject properties"]
        node6["Collect property names and values into dictionary"]
        click node6 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4639:4643"
    end
    node6 --> node7["Set object properties from collected dictionary"]
    click node7 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4647:4647"
    node5 -->|"No"| node8["Throw invalid cast exception and return null"]
    click node8 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4660:4661"
    node1 -->|"No"| node8
    node4 --> node9["Return set object"]
    click node9 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4631:4631"
    node7 --> node9
    node9 --> end["End"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4600">

---

Here the function checks if the PSObject is a deserialized instance of the target type. If so, it pulls out its properties into a dictionary and calls itself again with that dictionary to set properties properly. This handles deserialized objects differently from live ones.

```c#
        internal static PSObject SetObjectProperties(object o, PSObject psObject, Type resultType, MemberNotFoundError memberNotFoundErrorAction, MemberSetValueError memberSetValueErrorAction, IFormatProvider formatProvider, bool recursion = false, bool ignoreUnknownMembers = false)
        {
            // Type conversion from object properties only supported for deserialized types.
            if (Deserializer.IsDeserializedInstanceOfType(psObject, resultType))
            {
                try
                {
                    Dictionary<string, object> properties = new Dictionary<string, object>();
                    foreach (var item in psObject.Properties)
                    {
                        if (item is PSProperty)
                        {
                            properties.Add(item.Name, item.Value);
                        }
                    }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4626">

---

Next the function looks at the PSObject's base object. If it's a dictionary, it sets properties from it directly. If it's another PSObject, it extracts its properties into a dictionary and calls itself again. This lets it handle nested or dictionary-backed objects flexibly.

```c#
                object baseObj = PSObject.Base(psObject);
                var dictionary = baseObj as IDictionary;
                if (dictionary != null)
                {
                    // Win8:649519
                    return SetObjectProperties(o, dictionary, resultType, memberNotFoundErrorAction, memberSetValueErrorAction, enableMethodCall: false);
                }
                else
                {
                    // Support PSObject to Strong type conversion.
                    PSObject psBaseObject = baseObj as PSObject;
                    if (psBaseObject != null)
                    {
                        Dictionary<string, object> properties = new Dictionary<string, object>();
                        foreach (var item in psBaseObject.Properties)
                        {
                            properties.Add(item.Name, item.Value);
                        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4645">

---

Here the function calls itself recursively with the dictionary of properties extracted from a nested PSObject. This flattens the object and sets properties correctly. If something goes wrong, it throws a detailed exception.

```c#
                        try
                        {
                            return SetObjectProperties(o, properties, resultType, memberNotFoundErrorAction, memberSetValueErrorAction, false, formatProvider, recursion, ignoreUnknownMembers);
                        }
                        catch (InvalidOperationException exception)
                        {
                            throw new PSInvalidCastException("ConvertToFinalInvalidCastException", exception,
                                 ExtendedTypeSystem.InvalidCastException,
                                 psObject.ToString(), ObjectToTypeNameString(psObject),
                                 resultType.ToString());
                        }
                    }
                }
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="5850">

---

This function wraps the input as a PSObject to access its extended type names. It returns the first type name if available, otherwise falls back to the CLR type name. If the input is null, it returns "null".

```c#
        internal static string ObjectToTypeNameString(object o)
        {
            if (o == null)
            {
                return "null";
            }

            PSObject pso = PSObject.AsPSObject(o);
            var typeNames = pso.InternalTypeNames;
            if ((typeNames != null) && (typeNames.Count > 0))
            {
                return typeNames[0];
            }

            return Microsoft.PowerShell.ToStringCodeMethods.Type(o.GetType());
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4660">

---

After calling ObjectToTypeNameString to get the PSObject's type name, the function throws an invalid cast exception if conversion isn't possible. The null return is just formal since the exception stops execution.

```c#
            ThrowInvalidCastException(psObject, resultType);
            return null;
        }
```

---

</SwmSnippet>

## Handling conversion result and exceptions after property setting

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4029">

---

After setting properties, the function logs the created object and returns it. It catches various exceptions during construction or property setting and throws detailed PSInvalidCastExceptions with context.

```c#
                    typeConversion.WriteLine("Constructor result: \"{0}\".", result);

                    return result;
                }
                catch (TargetInvocationException ex)
                {
                    Exception inner = ex.InnerException ?? ex;
                    typeConversion.WriteLine("Exception invoking Constructor: \"{0}\".", inner.Message);
                    throw new PSInvalidCastException("InvalidCastConstructorTargetInvocationException", inner,
                        ExtendedTypeSystem.InvalidCastExceptionWithInnerException,
                        valueToConvert.ToString(), resultType.ToString(), inner.Message);
                }
                catch (InvalidOperationException e)
                {
                    Exception inner = e.InnerException ?? e;
                    throw new PSInvalidCastException("ObjectCreationError", e,
                        ExtendedTypeSystem.ObjectCreationError, resultType.ToString(), inner.Message);
                }
                catch (SetValueException e)
                {
                    Exception inner = e.InnerException ?? e;
                    throw new PSInvalidCastException("ObjectCreationError", inner,
                        ExtendedTypeSystem.ObjectCreationError, resultType.ToString(), inner.Message);
                }
                catch (RuntimeException ex)
                {
                    Exception inner = ex.InnerException ?? ex;
                    typeConversion.WriteLine("Exception invoking Constructor: \"{0}\".", inner.Message);
                    throw new PSInvalidCastException("InvalidCastConstructorException", inner,
                        ExtendedTypeSystem.InvalidCastExceptionWithInnerException,
                        valueToConvert.ToString(), resultType.ToString(), inner.Message);
                }
                catch (Exception e)
                {
                    typeConversion.WriteLine("Exception invoking Constructor: \"{0}\".", e.Message);
                    throw new PSInvalidCastException("InvalidCastConstructorException", e,
                        ExtendedTypeSystem.InvalidCastExceptionWithInnerException,
                        valueToConvert.ToString(), resultType.ToString(), e.Message);
                }
            }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
