---
uid: IFlexCelPalette.GetColorTheme
description: IFlexCelPalette.GetColorTheme
---

# IFlexCelPalette\.GetColorTheme Method

Returns a color from the active theme palette, including semantic colors\.
Only has effect in Excel 2007\.

To get the full theme, look at [ExcelFile.GetTheme](../ExcelFile/GetTheme.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TDrawingColor/index.md">TDrawingColor</a> GetColorTheme(<a href="../TThemeColor.md">TThemeColor</a> themeColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../TThemeColor.md)|Color of the theme to get\.|


## Returns

Color for the given theme\.

## See also

* [IFlexCelPalette](../IFlexCelPalette/index.md)

