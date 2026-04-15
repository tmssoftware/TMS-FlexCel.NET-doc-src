---
uid: PdfWriter.TagContentBegin
description: PdfWriter.TagContentBegin
---

# PdfWriter\.TagContentBegin Method

Marks the start of a content tag inside a stream\. Must be finished with a call to [TagContentEnd](TagContentEnd.md)

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void TagContentBegin(String tag, Int32 mcid, String atts)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tag**|String|Name of the tag\. It might be "P", "Clip", "Artifact", etc\.|
||**mcid**|Int32|Identifier for the tag\. MCID must be unique in each page\. If negative, no MCID will be written: This can be used in artifacts for example\.|
||**atts**|String|Attributes other than mcid\. If null or empty, no attributes will be written|


## See also

* [PdfWriter](../PdfWriter/index.md)

