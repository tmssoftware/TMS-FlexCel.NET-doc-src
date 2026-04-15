---
uid: PdfWriter.ScaleBy
description: PdfWriter.ScaleBy
---

# PdfWriter\.ScaleBy Method

## Overloads

* [PdfWriter\.ScaleBy\(Double, Double\)](#pdfwriterscalebydouble-double)
* [PdfWriter\.ScaleBy\(Double, Double, Double, Double\)](#pdfwriterscalebydouble-double-double-double)

# PdfWriter\.ScaleBy\(Double, Double\)
Scales the canvas\. It premultiplies the matrix, to keep the correct order\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void ScaleBy(Double xScale, Double yScale)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xScale**|Double|X Scale|
||**yScale**|Double|Y Scale|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.ScaleBy\(Double, Double, Double, Double\)
Scales the canvas around a point\. This is necessary when using negative scales to flip the image\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void ScaleBy(Double x, Double y, Double xScale, Double yScale)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**x**|Double|Point where the canvas is scaled\.|
||**y**|Double|Point where the canvas is scaled\.|
||**xScale**|Double|X Scale|
||**yScale**|Double|Y Scale|


## See also

* [PdfWriter](../PdfWriter/index.md)

