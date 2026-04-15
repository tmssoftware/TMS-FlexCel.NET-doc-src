---
uid: PdfWriter.Hyperlink
description: PdfWriter.Hyperlink
---

# PdfWriter\.Hyperlink Method

## Overloads

* [PdfWriter\.Hyperlink\(Double, Double, Double, Double, String\)](#pdfwriterhyperlinkdouble-double-double-double-string)
* [PdfWriter\.Hyperlink\(Double, Double, Double, Double, Uri\)](#pdfwriterhyperlinkdouble-double-double-double-uri)
* [PdfWriter\.Hyperlink\(Double, Double, Double, Double, Int32, Double, Double\)](#pdfwriterhyperlinkdouble-double-double-double-int32-double-double)

# PdfWriter\.Hyperlink\(Double, Double, Double, Double, String\)
Creates a Hyperlink on the selected region with the specified Url\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Hyperlink(Double x, Double y, Double width, Double height, String url)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**x**|Double|x coord\.|
||**y**|Double|y coord\.|
||**width**|Double|Width of the region\.|
||**height**|Double|Height of the region\.|
||**url**|String|Url where to navigate to\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.Hyperlink\(Double, Double, Double, Double, Uri\)
Creates a Hyperlink on the selected region with the specified Url\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Hyperlink(Double x, Double y, Double width, Double height, Uri url)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**x**|Double|x coord\.|
||**y**|Double|y coord\.|
||**width**|Double|Width of the region\.|
||**height**|Double|Height of the region\.|
||**url**|Uri|Url where to navigate to\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.Hyperlink\(Double, Double, Double, Double, Int32, Double, Double\)
Creates a local Hyperlink on the selected region to another page of the pdf document\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Hyperlink(Double x, Double y, Double width, Double height, Int32 pageDest, Double xDest, Double yDest)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**x**|Double|x coord\.|
||**y**|Double|y coord\.|
||**width**|Double|Width of the region\.|
||**height**|Double|Height of the region\.|
||**pageDest**|Int32|Page where the hyperlink will go\.|
||**xDest**|Double|X offset from the start of the page for the destination\.|
||**yDest**|Double|Y offset from the start of the page for the destination\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

