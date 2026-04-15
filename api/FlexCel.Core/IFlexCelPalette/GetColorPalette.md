---
uid: IFlexCelPalette.GetColorPalette
description: IFlexCelPalette.GetColorPalette
---

# IFlexCelPalette\.GetColorPalette Method

Returns a color from the color palette\. This method will throw an exception if its "index" parameter is bigger than [ExcelFile.ColorPaletteCount](../ExcelFile/ColorPaletteCount.md), \(for example, for an automatic color\)\.
To get the real color, use [ExcelFile.GetColorPalette\(Int32, TUIColor\)](../ExcelFile/GetColorPalette.md#excelfilegetcolorpaletteint32-tuicolor)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TUIColor/index.md">TUIColor</a> GetColorPalette(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the entry to return\. Must be 1\<=index\<=[ExcelFile.ColorPaletteCount](../ExcelFile/ColorPaletteCount.md)|


## Returns

Color at position index\.

## See also

* [IFlexCelPalette](../IFlexCelPalette/index.md)

