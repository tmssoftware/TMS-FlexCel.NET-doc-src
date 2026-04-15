---
uid: TZippyWriter.AddFile
description: TZippyWriter.AddFile
---

# TZippyWriter\.AddFile Method

Adds an existing file to the zip file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddFile(String aNameOnDisk, String aNameOnZip, DateTime aFileDateTime, <a href="../TCompressionMode.md">TCompressionMode</a> CompressionMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aNameOnDisk**|String|File on the disk that you want to add to the zip file\.<br />|
||**aNameOnZip**|String|FileName for the new file inside the zip file\. For information and remarks about it, see [TZippyReader.GetFileName](../TZippyReader/GetFileName.md)|
||**aFileDateTime**|DateTime|Date and time for the file that will be created inside the zip file\.<br />|
||**CompressionMode**|[TCompressionMode](../TCompressionMode.md)|How the file will be stored\. We support deflated and stored modes\.<br />You can use stored to store files that are already compressed \(like a png image\), and deflated for the rest\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

