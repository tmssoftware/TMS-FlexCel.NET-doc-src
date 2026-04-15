---
uid: TZippyReader.GetFileInfo
description: TZippyReader.GetFileInfo
---

# TZippyReader\.GetFileInfo Method

## Overloads

* [TZippyReader\.GetFileInfo\(Int32\)](#tzippyreadergetfileinfoint32)
* [TZippyReader\.GetFileInfo\(String\)](#tzippyreadergetfileinfostring)

# TZippyReader\.GetFileInfo\(Int32\)
Returns the information for the file at position "Index" in the zip file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TZippyFileInfo/index.md">TZippyFileInfo</a> GetFileInfo(Int32 Index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Index**|Int32|Index \(0 based\) of the file\. Must be between 0 and [FileCount](FileCount.md) \- 1\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

# TZippyReader\.GetFileInfo\(String\)
Returns the information for file "aFileName" in the zip file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TZippyFileInfo/index.md">TZippyFileInfo</a> GetFileInfo(String aFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|Full Name and path of the file\. See description and remarks at [FileExists](FileExists.md)\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

