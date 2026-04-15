---
uid: TDrawingColor.FromColor
description: TDrawingColor.FromColor
---

# TDrawingColor\.FromColor Method

## Overloads

* [TDrawingColor\.FromColor\(TUIColor\)](#tdrawingcolorfromcolortuicolor)
* [TDrawingColor\.FromColor\(TExcelColor, IFlexCelPalette\)](#tdrawingcolorfromcolortexcelcolor-iflexcelpalette)

# TDrawingColor\.FromColor\(TUIColor\)
Returns a color class with a specified color\. There is no real need to call this method, since conversion between  [TDrawingColor](../TDrawingColor/index.md) and [TUIColor](../TUIColor/index.md) is implicit\. You can just assign Color to this class and viceversa\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TDrawingColor/index.md">TDrawingColor</a> FromColor(<a href="../TUIColor/index.md">TUIColor</a> aColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aColor**|[TUIColor](../TUIColor/index.md)|Color that we want to set\.|


## Returns

The corresponding system color\.

## See also

* [TDrawingColor](../TDrawingColor/index.md)

# TDrawingColor\.FromColor\(TExcelColor, IFlexCelPalette\)
Returns a color class with a specified color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TDrawingColor/index.md">TDrawingColor</a> FromColor(<a href="../TExcelColor/index.md">TExcelColor</a> aColor, <a href="../IFlexCelPalette/index.md">IFlexCelPalette</a> xls)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aColor**|[TExcelColor](../TExcelColor/index.md)|Color that we want to set\.|
||**xls**|[IFlexCelPalette](../IFlexCelPalette/index.md)|Workbook with the color information\.|


## Returns

The corresponding system color\.

## See also

* [TDrawingColor](../TDrawingColor/index.md)

