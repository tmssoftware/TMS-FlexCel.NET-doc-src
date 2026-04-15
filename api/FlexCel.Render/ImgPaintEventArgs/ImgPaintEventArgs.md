---
uid: ImgPaintEventArgs.ImgPaintEventArgs
description: ImgPaintEventArgs.ImgPaintEventArgs
---

# ImgPaintEventArgs\.ImgPaintEventArgs Constructor

Creates a new Argument\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public ImgPaintEventArgs(<a href="../../FlexCel.Core/TUIGraphics/index.md">TUIGraphics</a> aGraphics, <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> aPageBounds, Int32 aCurrentPage, Int32 aCurrentPageInSheet, Int32 aTotalPages)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aGraphics**|[TUIGraphics](../../FlexCel.Core/TUIGraphics/index.md)|Gets the graphics used to paint\.|
||**aPageBounds**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Gets the rectangle in which to paint\.|
||**aCurrentPage**|Int32|The page we are printing\.|
||**aCurrentPageInSheet**|Int32|The page we are printing, relative to the current sheet\.|
||**aTotalPages**|Int32|The total number of pages we have available to export\.|


## See also

* [ImgPaintEventArgs](../ImgPaintEventArgs/index.md)

