---
uid: TZippyWriter.AddStream
description: TZippyWriter.AddStream
---

# TZippyWriter\.AddStream Method

Adds an existing stream to the zip file\. Note that this method will add the data of an existing stream,  if you want to get a stream where you can write data and it will be added on the fly to the zip file, use [Add\(String\)](Add.md#tzippywriteraddstring) instead\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddStream(Stream aDataStream, String aNameOnZip, DateTime aFileDateTime, <a href="../TCompressionMode.md">TCompressionMode</a> CompressionMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aDataStream**|Stream|Stream with the data that you want to add to the zip file\.<br />|
||**aNameOnZip**|String|FileName for the new file inside the zip file\. For information and remarks about it, see [TZippyReader.GetFileName](../TZippyReader/GetFileName.md)|
||**aFileDateTime**|DateTime|Date and time for the file that will be created inside the zip file\.<br />|
||**CompressionMode**|[TCompressionMode](../TCompressionMode.md)|How the file will be stored\. We support deflated and stored modes\.<br />You can use stored to store files that are already compressed \(like a png image\), and deflated for the rest\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

