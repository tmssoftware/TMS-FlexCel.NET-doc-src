---
uid: TZippyReader.ExtractFile
description: TZippyReader.ExtractFile
---

# TZippyReader\.ExtractFile Method

## Overloads

* [TZippyReader\.ExtractFile\(String, String\)](#tzippyreaderextractfilestring-string)
* [TZippyReader\.ExtractFile\(Int32, String\)](#tzippyreaderextractfileint32-string)

# TZippyReader\.ExtractFile\(String, String\)
Extracts a file from the zip file into the disk\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void ExtractFile(String aFileName, String aNameOnDisk)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|Name of the file on the zip file\. See description and remarks at [FileExists](FileExists.md)\.<br />|
||**aNameOnDisk**|String|Name of the extracted file on the disk\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

# TZippyReader\.ExtractFile\(Int32, String\)
Extracts a file from the zip file into the disk\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void ExtractFile(Int32 Index, String aNameOnDisk)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Index**|Int32|Index \(0 based\) of the file\. Must be between 0 and [FileCount](FileCount.md) \- 1\.<br />|
||**aNameOnDisk**|String|Name of the extracted file on the disk\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

