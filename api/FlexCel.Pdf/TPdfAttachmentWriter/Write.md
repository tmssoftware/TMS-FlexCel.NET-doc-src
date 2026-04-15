---
uid: TPdfAttachmentWriter.Write
description: TPdfAttachmentWriter.Write
---

# TPdfAttachmentWriter\.Write Method

## Overloads

* [TPdfAttachmentWriter\.Write\(Byte\[\]\)](#tpdfattachmentwriterwritebyte)
* [TPdfAttachmentWriter\.Write\(Stream\)](#tpdfattachmentwriterwritestream)
* [TPdfAttachmentWriter\.Write\(Byte\[\], Int32, Int32\)](#tpdfattachmentwriterwritebyte-int32-int32)

# TPdfAttachmentWriter\.Write\(Byte\[\]\)
Writes a byte array into the file\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Write(Byte[] data)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|Data to be written\.|


## See also

* [TPdfAttachmentWriter](../TPdfAttachmentWriter/index.md)

# TPdfAttachmentWriter\.Write\(Stream\)
Writes an stream into the file\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Write(Stream data)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Stream|Stream with the data that will be written\. Make sure it is at the correct position\.|


## See also

* [TPdfAttachmentWriter](../TPdfAttachmentWriter/index.md)

# TPdfAttachmentWriter\.Write\(Byte\[\], Int32, Int32\)
Writes part of a byte array into the file\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Write(Byte[] data, Int32 offset, Int32 count)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|Data to be written\.|
||**offset**|Int32|Offset in Data of the first byte to be written\.|
||**count**|Int32|Numbers of bytes to be written\.|


## See also

* [TPdfAttachmentWriter](../TPdfAttachmentWriter/index.md)

