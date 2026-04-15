---
uid: PdfWriter.DrawAndFillBeziers
description: PdfWriter.DrawAndFillBeziers
---

# PdfWriter\.DrawAndFillBeziers Method

Draws and/or fills a bezier path\. If Brush is not null, the shape will be closed for filling\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawAndFillBeziers(<a href="../../FlexCel.Core/TUIPen/index.md">TUIPen</a> aPen, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a>[] aPoints, Boolean aClosePath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPen**|[TUIPen](../../FlexCel.Core/TUIPen/index.md)|Pen for the outline\. If null, no outline will be drawn\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush for filling\. If null, the shape will not be filled\.|
||**aPoints**|[TPointF](../../FlexCel.Core/TPointF/index.md)\[\]|Array of points for the curve\. See GDI\+ DrawBeziers function for more information\.|
||**aClosePath**|Boolean|If true, the path will be closed\. Note that a closed path is different from an open path with same start and end points, because the closed path won't have linecaps at the end\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

