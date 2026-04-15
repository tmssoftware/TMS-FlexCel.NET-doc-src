---
uid: TZippyFileInfo
description: TZippyFileInfo
---

# TZippyFileInfo Structure

Stores information for a single file inside the zip file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TZippyFileInfo</code></pre>

## Fields

|Name|Description|
|---|---|
|[CompressedSize](CompressedSize.md)|Size of the compressed file\.<br />|
|[CompressionMode](CompressionMode.md)|How the file was stored in the zip file\.<br />|
|[FileDateTime](FileDateTime.md)|Date and time the file was stored\.<br />|
|[FileName](FileName.md)|Full name for the file, as explained in [TZippyReader.&#8203;Get&#8203;File&#8203;Name](../TZippyReader/GetFileName.md)\. You can use [TZippyReader.&#8203;Extract&#8203;File&#8203;Name](../TZippyReader/ExtractFileName.md) to get the filename without the path\.<br />|
|[UncompressedSize](UncompressedSize.md)|Size of the file uncompressed\.<br />|


