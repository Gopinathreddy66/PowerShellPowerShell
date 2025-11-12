---
title: Retrieving analysis cache data flow
---
This document describes the flow of retrieving analysis cache data from a file to optimize module loading and command availability. The flow attempts to read and validate the cache file, safely extracts module and command information, and returns the reconstructed cache data. If the cache file is corrupted or unreadable after retries, the flow returns a new empty cache to maintain system stability.

```mermaid
flowchart TD
 node1["Starting the cache retrieval with retry logic
(Starting the cache retrieval with retry logic)"]:::HeadingStyle --> node2{"Is cache file present and valid?
(Starting the cache retrieval with retry logic)"}:::HeadingStyle
 node2 -- Yes --> node3["Parsing the cache file header and preparing to read entries"]:::HeadingStyle
 node3 --> node4["Reading commands and building the commands dictionary"]:::HeadingStyle
 node4 --> node5["Finalizing cache retrieval with fallback on failure"]:::HeadingStyle
 node2 -- No --> node5
 click node1 goToHeading "Starting the cache retrieval with retry logic"
 click node2 goToHeading "Starting the cache retrieval with retry logic"
 click node3 goToHeading "Parsing the cache file header and preparing to read entries"
 click node4 goToHeading "Reading commands and building the commands dictionary"
 click node5 goToHeading "Finalizing cache retrieval with fallback on failure"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Starting the cache retrieval with retry logic

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="1040">

---

Here we start trying to get the cached data by checking if the cache file exists and then calling Deserialize to read it. We retry up to three times, but if we hit known corruption or signature errors, we stop retrying early to avoid pointless attempts.

```c#
        internal static AnalysisCacheData Get()
        {
            int retryCount = 3;

            do
            {
                try
                {
                    if (File.Exists(s_cacheStoreLocation))
                    {
                        return Deserialize(s_cacheStoreLocation);
                    }
                }
```

---

</SwmSnippet>

## Parsing the cache file header and preparing to read entries

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start deserialization: open file and validate header"] --> node2{"Is entry count valid?"}
    click node1 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:936:947"
    
    node2 -->|"No"| node3["Abort due to corrupted cache"]
    click node3 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:951:952"
    node2 -->|"Yes"| loop1["For each module entry: read metadata, commands, and types"]

    subgraph loop1["For each module entry"]
        node4["Reading length-prefixed UTF-8 strings safely"]
        node4 --> loop2
        node4 --> node7["Store module entry in cache"]

        subgraph loop2["For each type in module entry"]
            node5["Check if types analyzed"]
            node5 -->|"Yes"| node6["Read and store types"]
            node5 -->|"No"| node7
        end
    end

    node7 --> node8["Schedule cleanup if allowed"]
    click node8 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1031:1034"
    node8 --> node9["Return reconstructed cache data"]
    click node9 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1036:1037"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
click node2 goToHeading "Validating the cache file signature"
node2:::HeadingStyle
click node4 goToHeading "Reading length-prefixed UTF-8 strings safely"
node4:::HeadingStyle
```

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="936">

---

We verify the file format by reading a fixed header and version byte before processing the cache data.

```c#
        public static AnalysisCacheData Deserialize(string filename)
        {
            using (var stream = File.OpenRead(filename))
            {
                var result = new AnalysisCacheData { LastReadTime = DateTime.Now };

                var bytes = new byte[1024];

                // Header
                // "PSMODULECACHE"     -> 13 bytes
                // byte     ( 1 byte)  -> version
                ReadHeader(stream, bytes);

```

---

</SwmSnippet>

### Validating the cache file signature

See <SwmLink doc-title="Verifying file signature flow">[Verifying file signature flow](\.swm\verifying-file-signature-flow.hv982ory.sw.md)</SwmLink>

### Validating entry count to detect corruption

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start deserialization"] --> node2["Read number of entries"]
    node2 --> node3{"Entries count valid?"}
    node3 -->|"No"| node4["Stop - data corrupted"]
    node3 -->|"Yes"| node5["Initialize cache dictionary"]
    subgraph loop1["For each entry in entries"]
        node5 --> node6["Read last write time"]
        node6 --> node7["Read module path"]
        node7 --> node8["Add entry to cache dictionary"]
        node8 --> node9["Process next entry"]
        node9 --> node6
    end
    node5 --> node10["Return deserialized cache"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="949">

---

ReadInt reads exactly 4 bytes from the stream into the provided byte array and converts those bytes into an integer using unsafe pointers. It requires the array to be at least 4 bytes to avoid memory issues.

```c#
                // int      ( 4 bytes) -> count of entries
                int entries = ReadInt(stream, bytes);
                if (entries > 20 * 1024)
                    throw new Exception(PossibleCorruptionErrorMessage);

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="897">

---

After reading the entries count, we loop through each entry and read its last write time as a long integer representing ticks, which we convert to a DateTime.

```c#
        private static unsafe int ReadInt(FileStream stream, byte[] bytes)
        {
            Diagnostics.Assert(bytes.Length >= 4, "Must pass a large enough byte array");
            if (stream.Read(bytes, 0, 4) != 4)
                throw new Exception(TruncatedErrorMessage);
            fixed (byte* b = bytes)
                return *(int*)b;
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="954">

---

After reading the last write time, we read the module path as a length-prefixed UTF-8 string to identify the module file for this cache entry.

```c#
                result.Entries = new ConcurrentDictionary<string, ModuleCacheEntry>(/*concurrency*/3, entries, StringComparer.OrdinalIgnoreCase);

                // entries  (?? bytes) -> all entries
                while (entries > 0)
                {
                    //   DateTime ( 8 bytes) -> last write time for module file
                    var lastWriteTime = new DateTime(ReadLong(stream, bytes));

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="888">

---

ReadLong reads exactly 8 bytes from the stream into the provided byte array and converts those bytes into a long integer using unsafe pointers. It requires the array to be at least 8 bytes to avoid memory issues.

```c#
        private static unsafe long ReadLong(FileStream stream, byte[] bytes)
        {
            Diagnostics.Assert(bytes.Length >= 8, "Must pass a large enough byte array");
            if (stream.Read(bytes, 0, 8) != 8)
                throw new Exception(TruncatedErrorMessage);
            fixed (byte* b = bytes)
                return *(long*)b;
        }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="962">

---

ReadString starts by reading the length of the string in bytes using ReadInt, then checks if it exceeds 10,240 bytes to catch possible corruption before reading the string data.

```c#
                    //   int      ( 4 bytes) -> path length
                    //   string   (?? bytes) -> utf8 encoded path
                    var path = ReadString(stream, ref bytes);

```

---

</SwmSnippet>

### Reading length-prefixed UTF-8 strings safely

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start reading string from stream"] --> node2["Read length of string"]
    click node1 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:906:907"
    node2 --> node3{"Is length > 10 KB?"}
    click node2 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:908:908"
    node3 -->|"Yes"| node4["Throw corruption error"]
    click node3 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:909:910"
    node3 -->|"No"| node5{"Is buffer size smaller than length?"}
    click node5 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:911:912"
    node5 -->|"Yes"| node6["Resize buffer"]
    click node6 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:912:912"
    node5 -->|"No"| node7["Read bytes from stream"]
    click node7 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:913:913"
    node7 --> node8{"Did read length match expected?"}
    click node8 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:913:913"
    node8 -->|"No"| node9["Throw truncated error"]
    click node9 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:914:914"
    node8 -->|"Yes"| node10["Decode bytes to UTF8 string"]
    click node10 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:915:915"
    node10 --> node11["Return decoded string"]
    click node11 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:916:916"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="906">

---

ReadString starts by reading the length of the string in bytes using ReadInt, then checks if it exceeds 10,240 bytes to catch possible corruption before reading the string data.

```c#
        private static string ReadString(FileStream stream, ref byte[] bytes)
        {
            int length = ReadInt(stream, bytes);
            if (length > 10 * 1024)
                throw new Exception(PossibleCorruptionErrorMessage);
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="911">

---

After reading the module path, we read the number of commands and check if it exceeds 20,480 to catch corruption before reading individual commands.

```c#
            if (length > bytes.Length)
                bytes = new byte[length];
            if (stream.Read(bytes, 0, length) != length)
                throw new Exception(TruncatedErrorMessage);
            return Encoding.UTF8.GetString(bytes, 0, length);
        }
```

---

</SwmSnippet>

### Reading commands and building the commands dictionary

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start deserialization"] --> node2{"Is command count within valid range?"}
    click node1 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:966:967"
    node2 -->|"No"| node3["Stop due to invalid data"]
    click node2 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:968:969"
    node2 -->|"Yes"| subgraph loop1["For each command"]
        node4["Read command name and type"] --> node5{"Is command name valid?"}
        click node4 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:976:981"
        node5 -->|"No"| node6["Skip command"]
        click node5 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:984:985"
        node5 -->|"Yes"| node7["Add command to cache"]
        click node7 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:985:985"
        node7 --> node8["Decrease command count"]
        click node8 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:987:987"
        node8 --> node4
    end
    node8 --> node9["Adjust type count if types not analyzed"]
    click node9 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:991:995"
    node9 --> node10{"Is adjusted type count within valid range?"}
    click node10 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:996:997"
    node10 -->|"No"| node11["Stop due to invalid data"]
    node10 -->|"Yes"| subgraph loop2["For each type"]
        node12["Read type name and attributes"] --> node13{"Is type name valid?"}
        click node12 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1004:1009"
        node13 -->|"No"| node14["Skip type"]
        click node13 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1012:1013"
        node13 -->|"Yes"| node15["Add type to cache"]
        click node15 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1013:1013"
        node15 --> node16["Decrease type count"]
        click node16 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1015:1015"
        node16 --> node12
    end
    node16 --> node17["Create module cache entry"]
    click node17 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1018:1025"
    node17 --> node18["Add entry to result"]
    click node18 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1026:1026"
    node18 --> node19["Return deserialized data"]
    click node19 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1036:1036"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="966">

---

We read the count of types, treating -1 as zero to handle un-analyzed modules, and validate the count against the corruption threshold before reading types.

```c#
                    //   int      ( 4 bytes) -> count of commands
                    var countItems = ReadInt(stream, bytes);
                    if (countItems > 20 * 1024)
                        throw new Exception(PossibleCorruptionErrorMessage);

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="971">

---

We loop through each type, reading its name as a string and attributes as an int enum. We skip empty or whitespace names to avoid corrupted entries.

```c#
                    var commands = new ConcurrentDictionary<string, CommandTypes>(/*concurrency*/3, countItems, StringComparer.OrdinalIgnoreCase);

                    //   commands (?? bytes) -> all commands
                    while (countItems > 0)
                    {
                        //   int      ( 4 bytes) -> command name length
                        //   string   (?? bytes) -> utf8 encoded command name
                        var commandName = ReadString(stream, ref bytes);

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="980">

---

After reading all entries, we schedule a cleanup task to run after 10 seconds unless disabled by an environment variable, to clean stale cache data.

```c#
                        //   int      ( 4 bytes) -> CommandTypes enum
                        var commandTypes = (CommandTypes)ReadInt(stream, bytes);

                        // Ignore empty entries (possible corruption in the cache or bug?)
                        if (!string.IsNullOrWhiteSpace(commandName))
                            commands[commandName] = commandTypes;

                        countItems -= 1;
                    }

                    //   int      ( 4 bytes) -> count of types
                    countItems = ReadInt(stream, bytes);

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="993">

---

After reading all entries, we schedule a cleanup task to run after 10 seconds unless disabled by an environment variable, to clean stale cache data.

```c#
                    bool typesAnalyzed = countItems != -1;
                    if (!typesAnalyzed)
                        countItems = 0;
                    if (countItems > 20 * 1024)
                        throw new Exception(PossibleCorruptionErrorMessage);

                    var types = new ConcurrentDictionary<string, TypeAttributes>(1, countItems, StringComparer.OrdinalIgnoreCase);

                    //   types    (?? bytes) -> all types
                    while (countItems > 0)
                    {
                        //   int     ( 4 bytes) -> type name length
                        //   string  (?? bytes) -> utf8 encoded type name
                        var typeName = ReadString(stream, ref bytes);

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="1008">

---

If Deserialize throws known corruption errors, we stop retrying. After retries, if we still fail, we return a new AnalysisCacheData with default concurrency and capacity to keep things running.

```c#
                        //   int     ( 4 bytes) -> type attributes
                        var typeAttributes = (TypeAttributes)ReadInt(stream, bytes);

                        // Ignore empty entries (possible corruption in the cache or bug?)
                        if (!string.IsNullOrWhiteSpace(typeName))
                            types[typeName] = typeAttributes;

                        countItems -= 1;
                    }

```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="1018">

---

After reading all entries and types, we schedule a cleanup task to run after 10 seconds unless disabled by an environment variable, to clean stale cache data and then return the reconstructed cache object.

```c#
                    var entry = new ModuleCacheEntry
                    {
                        ModulePath = path,
                        LastWriteTime = lastWriteTime,
                        Commands = commands,
                        TypesAnalyzed = typesAnalyzed,
                        Types = types
                    };
                    result.Entries[path] = entry;

                    entries -= 1;
                }

                if (Environment.GetEnvironmentVariable("PSDisableModuleAnalysisCacheCleanup") == null)
                {
                    Task.Delay(10000).ContinueWith(_ => result.Cleanup());
                }

                return result;
            }
        }
```

---

</SwmSnippet>

## Finalizing cache retrieval with fallback on failure

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start retrieving analysis cache"] --> loop1["Retry reading cache file"]
    subgraph loop1["Retry reading cache file"]
        node2{"Is cache file corrupted or invalid?"}
        node2 -->|"Yes"| node3["Stop retrying"]
        node2 -->|"No"| node4["Try again after short wait"]
        node4 --> node5{"Retries left?"}
        node5 -->|"Yes"| node2
        node5 -->|"No"| node3
    end
    node3 --> node6["Return new empty analysis cache"]

    click node1 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1053:1077"
    click node2 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1054:1064"
    click node3 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1062:1064"
    click node4 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1066:1068"
    click node5 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1066:1068"
    click node6 openCode "src/System.Management.Automation/engine/Modules/AnalysisCache.cs:1070:1077"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="1053">

---

If Deserialize throws known corruption errors, we stop retrying. After retries, if we still fail, we return a new AnalysisCacheData with default concurrency and capacity to keep things running.

```c#
                catch (Exception e)
                {
                    ModuleIntrinsics.Tracer.WriteLine("Exception checking module analysis cache: " + e.Message);
                    if ((object)e.Message == (object)TruncatedErrorMessage
                        || (object)e.Message == (object)InvalidSignatureErrorMessage
                        || (object)e.Message == (object)PossibleCorruptionErrorMessage)
                    {
                        // Don't retry if we detected something is wrong with the file
                        // (as opposed to the file being locked or something else)
                        break;
                    }
                }

                retryCount -= 1;
                Thread.Sleep(25); // Sleep a bit to give time for another process to finish writing the cache
            } while (retryCount > 0);

            return new AnalysisCacheData
            {
                LastReadTime = DateTime.Now,
                // Capacity set to 100 - a bit bigger than the # of modules on a default Win10 client machine
                // Concurrency=3 to not create too many locks, contention is unclear, but the old code had a single lock
                Entries = new ConcurrentDictionary<string, ModuleCacheEntry>(/*concurrency*/3, /*capacity*/100, StringComparer.OrdinalIgnoreCase)
            };
        }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
