---
uid: TZippyWriter.CreateZip
description: TZippyWriter.CreateZip
---

# TZippyWriter\.CreateZip Method

## Overloads

* [TZippyWriter\.CreateZip\(String\)](#tzippywritercreatezipstring)
* [TZippyWriter\.CreateZip\(Stream, Boolean\)](#tzippywritercreatezipstream-boolean)

# TZippyWriter\.CreateZip\(String\)
Creates a zip file on disk\. After creating it, you can add new files with [Add\(String\)](Add.md#tzippywriteraddstring), [AddFile](AddFile.md) and [AddStream](AddStream.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CreateZip(String aZipFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aZipFileName**|String|Name of the file that will be created on disk\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

# TZippyWriter\.CreateZip\(Stream, Boolean\)
Creates a zip file in a stream\. After creating it, you can add new files with [Add\(String\)](Add.md#tzippywriteraddstring), [AddFile](AddFile.md) and [AddStream](AddStream.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CreateZip(Stream aStream, Boolean aOwnsStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where you want to create the file\.<br />|
||**aOwnsStream**|Boolean|If true, aStream will be freed when you destroy this object\. If false, you need to destroy the stream yourself\.<br />|


## See also

* [TZippyWriter](../TZippyWriter/index.md)

