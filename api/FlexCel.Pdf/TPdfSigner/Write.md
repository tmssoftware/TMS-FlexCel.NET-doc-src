---
uid: TPdfSigner.Write
description: TPdfSigner.Write
---

# TPdfSigner\.Write Method

This method is called each time new data is added to the pdf\. When overwriting this method, use it to incrementally calculate the hash of the data\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public abstract void Write(Byte[] buffer, Int32 offset, Int32 count)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**buffer**|Byte\[\]|Data written to the pdf\.|
||**offset**|Int32|Offset in buffer where to start writing data\.|
||**count**|Int32|Number of bytes from buffer that will be written\.|


## See also

* [TPdfSigner](../TPdfSigner/index.md)

