---
uid: PdfWriter.ClipPolygon
description: PdfWriter.ClipPolygon
---

# PdfWriter\.ClipPolygon Method

Intersects the clipping area with a polygon\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void ClipPolygon(<a href="../../FlexCel.Core/TPointF/index.md">TPointF</a>[] aPoints, Boolean exclude)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPoints**|[TPointF](../../FlexCel.Core/TPointF/index.md)\[\]|Array of points for the polygon\.|
||**exclude**|Boolean|When true, all region OUTSIDE the polygon will be intersected with the current clipping region\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

