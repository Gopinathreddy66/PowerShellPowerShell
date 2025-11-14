---
title: Object conversion flow
---
This document explains the process of converting an input object into a new instance of a specified target type. It includes security checks, object creation, property extraction from deserialized objects or dictionaries, and setting those properties on the new instance. The flow concludes by returning the converted object or handling errors during creation.

```mermaid
flowchart TD
  node1["Starting the conversion with security checks and object creation"]:::HeadingStyle
  node2{"Is input a deserialized instance of target type?
(Extracting properties from deserialized objects for setting)"}:::HeadingStyle
  node3["Extract properties from deserialized object
(Extracting properties from deserialized objects for setting)"]:::HeadingStyle
  node4{"Is base object a dictionary or PSObject?
(Extracting properties from deserialized objects for setting)"}:::HeadingStyle
  node5["Extract properties from dictionary or PSObject
(Extracting properties from deserialized objects for setting)"]:::HeadingStyle
  node6["Set extracted properties on new instance
(Extracting properties from deserialized objects for setting)"]:::HeadingStyle
  node1 --> node2
  node2 -->|"Yes"| node3
  node2 -->|"No"| node4
  node4 -->|"Yes"| node5
  node4 -->|"No"| node6
  node3 --> node6
  node5 --> node6
  click node1 goToHeading "Starting the conversion with security checks and object creation"
  click node2 goToHeading "Extracting properties from deserialized objects for setting"
  click node3 goToHeading "Extracting properties from deserialized objects for setting"
  click node4 goToHeading "Extracting properties from deserialized objects for setting"
  click node5 goToHeading "Extracting properties from deserialized objects for setting"
  click node6 goToHeading "Extracting properties from deserialized objects for setting"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the conversion with security checks and object creation

This section handles the conversion of input objects to a target type with security checks and property mapping.

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="3974">

---

In `ConvertViaNoArgumentConstructor.Convert` we start by checking if the current execution context and language mode allow property conversion, which is a security measure. If not allowed, we enforce system lockdown policies by either throwing or logging. Then, we create the target object using a constructor delegate. Next, we call `SetObjectProperties` to map properties from the source (either a PSObject or IDictionary) to the target object, enabling flexible conversion.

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

## Extracting properties from deserialized objects for setting

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is psObject a deserialized instance of resultType?"}
    click node1 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4603:4604"
    node1 -->|"Yes"| node2["Collect properties from psObject"]
    click node2 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4608:4614"
    subgraph loop1["For each property in psObject"]
        node2 --> node3["Add property name and value to dictionary"]
        click node3 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4608:4614"
        node3 --> node2
    end
    node2 --> node4["Return SetObjectProperties with dictionary"]
    click node4 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4630:4631"
    node1 -->|"No"| node5{"Is baseObj a dictionary?"}
    click node5 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4627:4628"
    node5 -->|"Yes"| node6["Call SetObjectProperties with dictionary"]
    click node6 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4630:4631"
    node5 -->|"No"| node7{"Is baseObj a PSObject?"}
    click node7 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4636:4637"
    node7 -->|"Yes"| node8["Collect properties from base PSObject"]
    click node8 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4639:4643"
    subgraph loop2["For each property in base PSObject"]
        node8 --> node9["Add property name and value to dictionary"]
        click node9 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4639:4643"
        node9 --> node8
    end
    node8 --> node10["Call SetObjectProperties with dictionary"]
    click node10 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4647:4648"
    node7 -->|"No"| node11["Throw invalid cast exception"]
    click node11 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4660:4661"
    node11 --> node12["Return null"]
    click node12 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4661:4662"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the business logic for extracting properties from deserialized PSObject instances or their base objects to set properties on a target object.

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4600">

---

In `SetObjectProperties` we first check if the PSObject is a deserialized instance of the target type. If it is, we extract its properties into a dictionary and call another `SetObjectProperties` overload with that dictionary. This handles deserialized objects by normalizing their properties for setting.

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

After checking for deserialized instances, `SetObjectProperties` looks at the PSObject's base object. If it's a dictionary, it sets properties from it. If it's another PSObject, it extracts properties and recursively sets them, catching invalid cast exceptions to throw detailed errors.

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

`SetObjectProperties` returns the PSObject after setting its properties from the extracted dictionary. If an invalid operation happens during recursive setting, it throws a detailed PSInvalidCastException. The function depends on assumptions about psObject's structure to work correctly.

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

            ThrowInvalidCastException(psObject, resultType);
            return null;
        }
```

---

</SwmSnippet>

## Finalizing conversion and handling exceptions

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start conversion"]
    node2["Attempt to create new instance using no-argument constructor"]
    node3{"Was instance creation successful?"}
    node3 -->|"Yes"| node4["Return new instance"]
    node3 -->|"No"| node5["Return conversion error"]
    click node1 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4029:4032"
    click node2 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4029:4032"
    click node3 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4029:4032"
    click node4 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4031:4032"
    click node5 openCode "src/System.Management.Automation/engine/LanguagePrimitives.cs:4033:4068"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/LanguagePrimitives.cs" line="4029">

---

In `ConvertViaNoArgumentConstructor.Convert` after returning from `SetObjectProperties`, we log the constructed object and return it. The snippet also handles various exceptions by wrapping them into PSInvalidCastException with detailed info for debugging.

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
