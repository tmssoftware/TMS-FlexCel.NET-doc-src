---
uid: PdfWriter.Transform
description: PdfWriter.Transform
---

# PdfWriter\.Transform Method

## Overloads

* [PdfWriter\.Transform\(TPointF\)](#pdfwritertransformtpointf)
* [PdfWriter\.Transform\(TPointF, Double\[\]\)](#pdfwritertransformtpointf-double)

# PdfWriter\.Transform\(TPointF\)
Transforms the point according to the current transformation Matrix\. See [GetMatrix](GetMatrix.md) to get the actual matrix\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> Transform(<a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> p)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**p**|[TPointF](../../FlexCel.Core/TPointF/index.md)|Point you want to map to the user coordinates\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.Transform\(TPointF, Double\[\]\)
Transforms the point according to the given transformation Matrix\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> Transform(<a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> p, Double[] aDrawingMatrix)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**p**|[TPointF](../../FlexCel.Core/TPointF/index.md)|Point you want to map to the user coordinates\.|
||**aDrawingMatrix**|Double\[\]|Matrix to use\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

