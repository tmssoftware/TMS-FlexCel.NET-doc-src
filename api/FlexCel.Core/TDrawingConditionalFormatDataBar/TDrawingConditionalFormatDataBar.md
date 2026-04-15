---
uid: TDrawingConditionalFormatDataBar.TDrawingConditionalFormatDataBar
description: TDrawingConditionalFormatDataBar.TDrawingConditionalFormatDataBar
---

# TDrawingConditionalFormatDataBar\.TDrawingConditionalFormatDataBar Constructor

Creates a new struct and initialized the data\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TDrawingConditionalFormatDataBar(Boolean aHasDataBar, Boolean aHideValues, <a href="../TUIRectangle/index.md">TUIRectangle</a> aRectangle, <a href="../TUIColor/index.md">TUIColor</a> aFillColor, <a href="../TUIColor/index.md">TUIColor</a> aBorderColor, <a href="../TUIColor/index.md">TUIColor</a> aAxisColor, Boolean aIsGradient, Boolean aIsRightToLeft)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aHasDataBar**|Boolean|If true, the format has a databar\.|
||**aHideValues**|Boolean|If true, the cell text won't be displayed\.|
||**aRectangle**|[TUIRectangle](../TUIRectangle/index.md)|Rectangle of the databar in coordinates relative to the cell\. 0 means Left and Top, 1 right and bottom\.|
||**aFillColor**|[TUIColor](../TUIColor/index.md)|Color for the fill of the databar\.|
||**aBorderColor**|[TUIColor](../TUIColor/index.md)|Color for the border of the DataBar\. TUIColor\.Empty means no border\.|
||**aAxisColor**|[TUIColor](../TUIColor/index.md)|Color for the axis where the databar crosses 0\. If this is TUIColor\.Empty, no axis should be drawn\.<br />If not empty the position depends in the value of [IsRightToLeft](IsRightToLeft.md) parameter\.|
||**aIsGradient**|Boolean|If true, this databar has a gradient fill\.|
||**aIsRightToLeft**|Boolean|If true, the databar goes right to left and the gradient must go right to left too\.|


## See also

* [TDrawingConditionalFormatDataBar](../TDrawingConditionalFormatDataBar/index.md)

