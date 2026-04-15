---
uid: XlsFile.GetColorPalette
description: XlsFile.GetColorPalette
---

# XlsFile\.GetColorPalette Method

Returns a color from the color palette\. This method will throw an exception if its "index" parameter is bigger than [ExcelFile.ColorPaletteCount](../../FlexCel.Core/ExcelFile/ColorPaletteCount.md), \(for example, for an automatic color\)\.
To get the real color, use [ExcelFile.GetColorPalette\(Int32, TUIColor\)](../../FlexCel.Core/ExcelFile/GetColorPalette.md#excelfilegetcolorpaletteint32-tuicolor)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> GetColorPalette(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the entry to return\. Must be 1\<=index\<=[ExcelFile.ColorPaletteCount](../../FlexCel.Core/ExcelFile/ColorPaletteCount.md)|


## Returns

Color at position index\.

## See also

* [XlsFile](../XlsFile/index.md)

