---
uid: TZippyReader.Open
description: TZippyReader.Open
---

# TZippyReader\.Open Method

## Overloads

* [TZippyReader\.Open\(String\)](#tzippyreaderopenstring)
* [TZippyReader\.Open\(Stream, Boolean\)](#tzippyreaderopenstream-boolean)

# TZippyReader\.Open\(String\)
Opens an existing filename\. If the file isn't a supported zip file, an Exception will be raised\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Open(String aZipFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aZipFileName**|String|File to open\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

# TZippyReader\.Open\(Stream, Boolean\)
Opens an existing stream for reading\. If the file isn't a supported zip file, an exception will be raised\. If you prefer to not raise an exception, use [TryOpen](TryOpen.md) instead\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Open(Stream aStream, Boolean aOwnsStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream that contains the file to load\.<br />|
||**aOwnsStream**|Boolean|If true, aStream will be destroyed when you destroy this object\. If false, no attempt to free the Stream will be done\.<br />|


## See also

* [TZippyReader](../TZippyReader/index.md)

