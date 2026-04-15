---
uid: XlsFile.GetHeaderOrFooterImageProperties
description: XlsFile.GetHeaderOrFooterImageProperties
---

# XlsFile\.GetHeaderOrFooterImageProperties Method

Returns the image position and size\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/THeaderOrFooterImageProperties/index.md">THeaderOrFooterImageProperties</a> GetHeaderOrFooterImageProperties(<a href="../../FlexCel.Core/THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../../FlexCel.Core/THeaderAndFooterPos.md">THeaderAndFooterPos</a> section)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooterKind.md)|Type of page for which we want to retrieve the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../../FlexCel.Core/THeaderAndFooterPos.md)|Section of the header or footer for which we want to retrieve the image properties\.|


## Returns

Image properties\. Null if there is no image on this section\.

## See also

* [XlsFile](../XlsFile/index.md)

