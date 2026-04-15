---
uid: XlsFile.GetColorTheme
description: XlsFile.GetColorTheme
---

# XlsFile\.GetColorTheme Method

## Overloads

* [XlsFile\.GetColorTheme\(TThemeColor\)](#xlsfilegetcolorthemetthemecolor)
* [XlsFile\.GetColorTheme\(TPrimaryThemeColor\)](#xlsfilegetcolorthemetprimarythemecolor)

# XlsFile\.GetColorTheme\(TThemeColor\)
Returns a color from the active theme palette, including semantic colors\.
Only has effect in Excel 2007\.

To get the full theme, look at [ExcelFile.GetTheme](../../FlexCel.Core/ExcelFile/GetTheme.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TDrawingColor/index.md">TDrawingColor</a> GetColorTheme(<a href="../../FlexCel.Core/TThemeColor.md">TThemeColor</a> themeColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../../FlexCel.Core/TThemeColor.md)|Color of the theme to get\.|


## Returns

Color for the given theme\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.GetColorTheme\(TPrimaryThemeColor\)
Returns a color from the active theme palette, without including semantic colors\.
Only has effect in Excel 2007\.

To get the full theme, look at [ExcelFile.GetTheme](../../FlexCel.Core/ExcelFile/GetTheme.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TDrawingColor/index.md">TDrawingColor</a> GetColorTheme(<a href="../../FlexCel.Core/TPrimaryThemeColor.md">TPrimaryThemeColor</a> themeColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TPrimaryThemeColor](../../FlexCel.Core/TPrimaryThemeColor.md)|Color of the theme to get\.|


## Returns

Color for the given theme\.

## See also

* [XlsFile](../XlsFile/index.md)

