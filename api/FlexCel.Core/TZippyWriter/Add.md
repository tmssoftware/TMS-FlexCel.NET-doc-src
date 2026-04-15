---
uid: TZippyWriter.Add
description: TZippyWriter.Add
---

# TZippyWriter\.Add Method

## Overloads

* [TZippyWriter\.Add\(String\)](#tzippywriteraddstring)
* [TZippyWriter\.Add\(String, TCompressionMode\)](#tzippywriteraddstring-tcompressionmode)
* [TZippyWriter\.Add\(String, DateTime, TCompressionMode\)](#tzippywriteraddstring-datetime-tcompressionmode)

# TZippyWriter\.Add\(String\)
Creates a new file in the zip file, and returns a new stream where you can write data to it on the fly\. If you just want to add an existing stream or file to the zip file, use [AddFile](AddFile.md) or [AddStream](AddStream.md) instead\.
**Important: The stream returned is owned by this TZippyWriter object, and you shouldn't destroy it\.**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Stream Add(String aFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|FileName for the new file inside the zip file\. For information and remarks about it, see [TZippyReader.GetFileName](../TZippyReader/GetFileName.md)|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

# TZippyWriter\.Add\(String, TCompressionMode\)
Creates a new file in the zip file, and returns a new stream where you can write data to it on the fly\. If you just want to add an existing stream or file to the zip file, use [AddFile](AddFile.md) or [AddStream](AddStream.md) instead\.
**Important: The stream returned is owned by this TZippyWriter object, and you shouldn't destroy it\.**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Stream Add(String aFileName, <a href="../TCompressionMode.md">TCompressionMode</a> CompressionMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|FileName for the new file inside the zip file\. For information and remarks about it, see [TZippyReader.GetFileName](../TZippyReader/GetFileName.md)|
||**CompressionMode**|[TCompressionMode](../TCompressionMode.md)|How the file will be stored\. We support deflated and stored modes\.<br />You can use stored to store files that are already compressed \(like a png image\), and deflated for the rest\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

# TZippyWriter\.Add\(String, DateTime, TCompressionMode\)
Creates a new file in the zip file, and returns a new stream where you can write data to it on the fly\. If you just want to add an existing stream or file to the zip file, use [AddFile](AddFile.md) or [AddStream](AddStream.md) instead\.
**Important: The stream returned is owned by  this TZippyWriter object, and you shouldn't destroy it\.**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Stream Add(String aFileName, DateTime aFileDateTime, <a href="../TCompressionMode.md">TCompressionMode</a> CompressionMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|FileName for the new file inside the zip file\. For information and remarks about it, see [TZippyReader.GetFileName](../TZippyReader/GetFileName.md)|
||**aFileDateTime**|DateTime|Date and time for the file that will be created inside the zip file\.<br />|
||**CompressionMode**|[TCompressionMode](../TCompressionMode.md)|How the file will be stored\. We support deflated and stored modes\.<br />You can use stored to store files that are already compressed \(like a png image\), and deflated for the rest\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

