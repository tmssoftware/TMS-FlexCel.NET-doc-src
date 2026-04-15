---
uid: PdfWriter.IntersectClipRegion
description: PdfWriter.IntersectClipRegion
---

# PdfWriter\.IntersectClipRegion Method

Intersects the current clipping region with the new one\.
There is no command to reset or expand a clipping region, you need to use [SaveState](SaveState.md) and [RestoreState](RestoreState.md)

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void IntersectClipRegion(<a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> Rect)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Rect**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)||


## See also

* [PdfWriter](../PdfWriter/index.md)

