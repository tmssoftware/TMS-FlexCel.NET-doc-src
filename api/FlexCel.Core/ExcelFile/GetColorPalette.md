---
uid: ExcelFile.GetColorPalette
description: ExcelFile.GetColorPalette
---

# ExcelFile\.GetColorPalette Method

## Overloads

* [ExcelFile\.GetColorPalette\(Int32\)](#excelfilegetcolorpaletteint32)
* [ExcelFile\.GetColorPalette\(Int32, TUIColor\)](#excelfilegetcolorpaletteint32-tuicolor)

# ExcelFile\.GetColorPalette\(Int32\)
Returns a color from the color palette\. This method will throw an exception if its "index" parameter is bigger than [ColorPaletteCount](ColorPaletteCount.md), \(for example, for an automatic color\)\.
To get the real color, use [GetColorPalette\(Int32, TUIColor\)](GetColorPalette.md#excelfilegetcolorpaletteint32-tuicolor)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TUIColor/index.md">TUIColor</a> GetColorPalette(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the entry to return\. Must be 1\<=index\<=[ColorPaletteCount](ColorPaletteCount.md)|


## Returns

Color at position index\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetColorPalette\(Int32, TUIColor\)
Returns a color from the color palette\. If the index is not into the range 1\<=index\<=[ColorPaletteCount](ColorPaletteCount.md) this method will return the automaticColor\.


## Remarks

ColorIndexes returned by FlexCel might be \<=0 or >[ColorPaletteCount](ColorPaletteCount.md) if the color is set to Automatic\.

Automatic color is white for backgrounds, black for foregrounds and gray for gridlines\.



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIColor/index.md">TUIColor</a> GetColorPalette(Int32 index, <a href="../TUIColor/index.md">TUIColor</a> automaticColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32||
||**automaticColor**|[TUIColor](../TUIColor/index.md)||


## See also

* [ExcelFile](../ExcelFile/index.md)

