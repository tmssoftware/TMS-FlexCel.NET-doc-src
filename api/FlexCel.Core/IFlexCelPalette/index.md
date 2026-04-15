---
uid: IFlexCelPalette
description: IFlexCelPalette
---

# IFlexCelPalette Interface

Interface for passing palette and theme information\.
XlsFile implements IFlexCelPalette, so you can pass any XlsFile object whenever you need to use this interface\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public interface IFlexCelPalette;</code></pre>

## Methods

|Name|Description|
|---|---|
|[GetColorPalette](GetColorPalette.md)|Returns a color from the color palette\. This method will throw an exception if its "index" parameter is bigger than [ExcelFile.&#8203;Color&#8203;Palette&#8203;Count](../ExcelFile/ColorPaletteCount.md), \(for example, for an automatic color\)\.<br />To get the real color, use [ExcelFile.&#8203;Get&#8203;Color&#8203;Palette\(&#8203;&#8203;Int32, TUIColor\)](../ExcelFile/GetColorPalette.md#excelfilegetcolorpaletteint32-tuicolor)|
|[GetColorPalette&#8203;Version](GetColorPaletteVersion.md)|Internal use\. Every time the palette changes, the number returned is incremented\.<br />|
|[GetColorTheme](GetColorTheme.md)|Returns a color from the active theme palette, including semantic colors\.<br />Only has effect in Excel 2007\.<br /><br />To get the full theme, look at [ExcelFile.GetTheme](../ExcelFile/GetTheme.md)|
|[GetTheme](GetTheme.md)|This is an advanced method, that allows you to get the full theme in use\. Normally you will just want to replace colors, and you can do this with [ExcelFile.&#8203;Set&#8203;Color&#8203;Theme\(&#8203;&#8203;TPrimary&#8203;Theme&#8203;Color, TDrawingColor\)](../ExcelFile/SetColorTheme.md#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor) and [ExcelFile.&#8203;Get&#8203;Color&#8203;Theme\(&#8203;&#8203;TPrimary&#8203;Theme&#8203;Color\)](../ExcelFile/GetColorTheme.md#excelfilegetcolorthemetprimarythemecolor)[...[more]](GetTheme.md)|
|[GetThemeNoClone](GetThemeNoClone.md)|Internal use\. This won't clone the internal structure for more performance\.<br />|
|[NearestColorIndex](NearestColorIndex.md)|Returns the most similar entry on the excel palette for a given color\.<br />|
|[NearestColorTheme](NearestColorTheme.md)|Returns the most similar entry on the theme palette for a given color\.<br />|
|[PaletteContainsColor](PaletteContainsColor.md)|Returns true if the internal color palette contains the exact specified color\. Note that Excel 2007 doesn't use the color palette, so this method is not needed there\.<br />|


## Properties

|Name|Description|
|---|---|
|[ColorPaletteCount](ColorPaletteCount.md)|The number of entries on an Excel color palette\. This is  always 56\.<br />|


