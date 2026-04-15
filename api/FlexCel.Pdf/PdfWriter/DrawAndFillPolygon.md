---
uid: PdfWriter.DrawAndFillPolygon
description: PdfWriter.DrawAndFillPolygon
---

# PdfWriter\.DrawAndFillPolygon Method

Draws and/or fills a polygon\. The shape will be closed\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawAndFillPolygon(<a href="../../FlexCel.Core/TUIPen/index.md">TUIPen</a> aPen, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a>[] aPoints)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPen**|[TUIPen](../../FlexCel.Core/TUIPen/index.md)|Pen for the outline\. If null, no outline will be drawn\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush for filling\. If null, the shape will not be filled\.|
||**aPoints**|[TPointF](../../FlexCel.Core/TPointF/index.md)\[\]|Array of points for the polygon\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

