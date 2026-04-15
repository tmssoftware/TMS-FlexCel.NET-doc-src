---
uid: PdfWriter.ClipBeziers
description: PdfWriter.ClipBeziers
---

# PdfWriter\.ClipBeziers Method

Intersects the clipping area with a bezier region\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void ClipBeziers(<a href="../../FlexCel.Core/TPointF/index.md">TPointF</a>[] aPoints, Boolean exclude)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPoints**|[TPointF](../../FlexCel.Core/TPointF/index.md)\[\]|Array of points for the curve\. See GDI\+ DrawBeziers function for more information\.|
||**exclude**|Boolean|When true, all region OUTSIDE the region will be intersected with the current clipping region\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

