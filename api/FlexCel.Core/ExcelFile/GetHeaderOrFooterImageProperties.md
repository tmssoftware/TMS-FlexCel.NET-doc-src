---
uid: ExcelFile.GetHeaderOrFooterImageProperties
description: ExcelFile.GetHeaderOrFooterImageProperties
---

# ExcelFile\.GetHeaderOrFooterImageProperties Method

Returns the image position and size\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../THeaderOrFooterImageProperties/index.md">THeaderOrFooterImageProperties</a> GetHeaderOrFooterImageProperties(<a href="../THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../THeaderAndFooterPos.md">THeaderAndFooterPos</a> section)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../THeaderAndFooterKind.md)|Type of page for which we want to retrieve the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../THeaderAndFooterPos.md)|Section of the header or footer for which we want to retrieve the image properties\.|


## Returns

Image properties\. Null if there is no image on this section\.

## See also

* [ExcelFile](../ExcelFile/index.md)

