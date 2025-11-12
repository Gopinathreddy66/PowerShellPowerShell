---
title: Verifying file signature flow
---
This document describes the flow of verifying a file's header signature to confirm its format. The flow receives a file stream and a buffer as input, reads the header bytes, and compares them to the expected signature. If the signature matches, the file is validated for further processing in the cache analysis module.

# Verifying File Signature in Cache Header

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="918">

---

We check that the byte array can hold the header, read the header bytes from the stream, and verify they match the expected signature before continuing.

```c#
        private static void ReadHeader(FileStream stream, byte[] bytes)
        {
            var headerBytes = GetHeader();
            var length = headerBytes.Length;
            Diagnostics.Assert(bytes.Length >= length, "must pass a large enough byte array");
            if (stream.Read(bytes, 0, length) != length)
                throw new Exception(TruncatedErrorMessage);

            for (int i = 0; i < length; i++)
            {
                if (bytes[i] != headerBytes[i])
                {
                    throw new Exception(InvalidSignatureErrorMessage);
                }
            }
```

---

</SwmSnippet>

## Sequential Reading from Multiple Memory Streams

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is stream disposed?"}
    click node1 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:681:698"
    node1 -->|"Yes"| node2["Return 0"]
    click node2 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:697:698"
    node1 -->|"No"| loop1

    subgraph loop1["Read data until requested count is met"]
        node3{"Is there a valid read stream available?"}
        click node3 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:700:703"
        node3 -->|"No"| node4{"Are there queued streams?"}
        click node4 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:704:715"
        node4 -->|"Yes"| node5["Get next stream from queue"]
        click node5 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:706:707"
        node5 --> node6{"Is stream valid for reading?"}
        click node6 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:707:713"
        node6 -->|"No"| node3
        node6 -->|"Yes"| node7["Reset read offset"]
        click node7 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:722:723"
        node4 -->|"No"| node8["Use write stream as read stream"]
        click node8 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:718:719"
        node3 -->|"Yes"| node7

        node7 --> node9["Read data from current stream"]
        click node9 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:725:730"
        node9 --> node10["Update read progress"]
        click node10 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:730:731"
        node10 --> node11{"Is current stream fully read and disposable?"}
        click node11 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:734:740"
        node11 -->|"Yes"| node12["Mark stream for disposal"]
        click node12 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:736:739"
        node12 --> node3
        node11 -->|"No"| node3
    end

    node3 -->|"dataWritten >= count"| node13["Return total data read"]
    click node13 openCode "src/System.Management.Automation/engine/remoting/common/fragmentor.cs:728:732"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/System.Management.Automation/engine/remoting/common/fragmentor.cs" line="681">

---

In `Read` we handle reading data from multiple MemoryStream objects queued up. We lock to prevent race conditions, pick the next stream to read from if needed, read data into the buffer, and track how much we've read. When a stream is fully read and it's not the current write stream, we mark it for disposal after releasing the lock to avoid locking during cleanup.

```c#
        public override int Read(byte[] buffer, int offset, int count)
        {
            int offSetToWriteTo = offset;
            int dataWritten = 0;
            Collection<MemoryStream> memoryStreamsToDispose = new Collection<MemoryStream>();
            MemoryStream prevReadStream = null;

            lock (_syncObject)
            {
                // technically this should throw an exception..but remoting callstack
                // is optimized ie., we are not locking in every layer (in powershell)
                // to save on performance..as a result there may be cases where
                // upper layer is trying to add stuff and stream is disposed while
                // adding stuff.
                if (_isDisposed)
                {
                    return 0;
                }

                while (dataWritten < count)
                {
                    if (_readStream == null)
                    {
                        if (_queuedStreams.Count > 0)
                        {
                            _readStream = _queuedStreams.Dequeue();
                            if ((!_readStream.CanRead) || (prevReadStream == _readStream))
                            {
                                // if the stream is disposed CanRead returns false
                                // this will happen if a Write enqueues the stream
                                // and a Read reads the data without dequeuing
                                _readStream = null;
                                continue;
                            }
                        }
                        else
                        {
                            _readStream = _writeStream;
                        }

                        Dbg.Assert(_readStream.Length > 0, "Not enough data to read.");
                        _readOffSet = 0;
                    }

                    _readStream.Position = _readOffSet;
                    int result = _readStream.Read(buffer, offSetToWriteTo, count - dataWritten);
                    s_trace.WriteLine("Read {0} data from readstream: {1}", result, _readStream.GetHashCode());
                    dataWritten += result;
                    offSetToWriteTo += result;
                    _readOffSet += result;
                    _length -= result;

                    // dispose only if we dont read from the current write stream.
                    if ((_readStream.Capacity == _readOffSet) && (_readStream != _writeStream))
                    {
                        s_trace.WriteLine("Adding readstream {0} to dispose collection.", _readStream.GetHashCode());
                        memoryStreamsToDispose.Add(_readStream);
                        prevReadStream = _readStream;
                        _readStream = null;
                    }
                }
```

---

</SwmSnippet>

<SwmSnippet path="/src/System.Management.Automation/engine/remoting/common/fragmentor.cs" line="744">

---

After reading, we dispose any fully read MemoryStreams that aren't the current write stream. We do this outside the lock to avoid blocking other threads while cleaning up resources.

```c#
            // Dispose the memory streams outside of the lock
            foreach (MemoryStream streamToDispose in memoryStreamsToDispose)
            {
                s_trace.WriteLine("Disposing stream: {0}", streamToDispose.GetHashCode());
                streamToDispose.Dispose();
            }
```

---

</SwmSnippet>

## Completing Header Verification After Stream Read

<SwmSnippet path="/src/System.Management.Automation/engine/Modules/AnalysisCache.cs" line="933">

---

Back in `ReadHeader`, after returning from the stream read, we don't do anything else with the read data. The read was just to confirm the file format, so the function ends here without returning a value.

```c#
            // No need to return - we don't use it other than to detect the correct file format
        }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBUG93ZXJTaGVsbFBvd2VyU2hlbGwlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="PowerShellPowerShell"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
