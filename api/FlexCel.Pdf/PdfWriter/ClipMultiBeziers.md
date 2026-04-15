---
uid: PdfWriter.ClipMultiBeziers
description: PdfWriter.ClipMultiBeziers
---

# PdfWriter\.ClipMultiBeziers Method

Intersects the clipping area with multiple bezier regions\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void ClipMultiBeziers(Boolean exclude, params <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a>[][] aPoints)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**exclude**|Boolean|When true, all region OUTSIDE the region will be intersected with the current clipping region\.|
|params|**aPoints**|[TPointF](../../FlexCel.Core/TPointF/index.md)\[\]\[\]|Array of points for the curve\. See GDI\+ DrawBeziers function for more information\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

