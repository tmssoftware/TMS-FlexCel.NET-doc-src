---
uid: ExcelFile.GetColorTheme
description: ExcelFile.GetColorTheme
---

# ExcelFile\.GetColorTheme Method

## Overloads

* [ExcelFile\.GetColorTheme\(TThemeColor\)](#excelfilegetcolorthemetthemecolor)
* [ExcelFile\.GetColorTheme\(TPrimaryThemeColor\)](#excelfilegetcolorthemetprimarythemecolor)

# ExcelFile\.GetColorTheme\(TThemeColor\)
Returns a color from the active theme palette, including semantic colors\.
Only has effect in Excel 2007\.

To get the full theme, look at [GetTheme](GetTheme.md)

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

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetColorTheme\(TPrimaryThemeColor\)
Returns a color from the active theme palette, without including semantic colors\.
Only has effect in Excel 2007\.

To get the full theme, look at [GetTheme](GetTheme.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TDrawingColor/index.md">TDrawingColor</a> GetColorTheme(<a href="../TPrimaryThemeColor.md">TPrimaryThemeColor</a> themeColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TPrimaryThemeColor](../TPrimaryThemeColor.md)|Color of the theme to get\.|


## Returns

Color for the given theme\.

## See also

* [ExcelFile](../ExcelFile/index.md)

