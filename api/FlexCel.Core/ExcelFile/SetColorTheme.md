---
uid: ExcelFile.SetColorTheme
description: ExcelFile.SetColorTheme
---

# ExcelFile\.SetColorTheme Method

## Overloads

* [ExcelFile\.SetColorTheme\(TThemeColor, TDrawingColor\)](#excelfilesetcolorthemetthemecolor-tdrawingcolor)
* [ExcelFile\.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor)

# ExcelFile\.SetColorTheme\(TThemeColor, TDrawingColor\)
Changes a color on the Excel theme\. Only has effect in Excel 2007\.

**This method is provided to not break compatibility with older FlexCel versions\.
In newer code, you should use [SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](SetColorTheme.md#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor) instead\.**
If you want to change the full theme, use [GetTheme](GetTheme.md) and [SetTheme](SetTheme.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetColorTheme(<a href="../TThemeColor.md">TThemeColor</a> themeColor, <a href="../TDrawingColor/index.md">TDrawingColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../TThemeColor.md)|Color of the theme to change\. The only values that make sense are those included in [TPrimaryThemeColor](../TPrimaryThemeColor.md)\. Colors outside that range will be mapped to the nearest color: For example  Background1 will be mapped to Light1 and ForeGround1 will be mapped to Dark1\.|
||**value**|[TDrawingColor](../TDrawingColor/index.md)|Color to set\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)
Changes a color on the Excel theme\. Only has effect in Excel 2007\.

If you want to change the full theme, use [GetTheme](GetTheme.md) and [SetTheme](SetTheme.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetColorTheme(<a href="../TPrimaryThemeColor.md">TPrimaryThemeColor</a> themeColor, <a href="../TDrawingColor/index.md">TDrawingColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TPrimaryThemeColor](../TPrimaryThemeColor.md)|Color of the theme to change\.|
||**value**|[TDrawingColor](../TDrawingColor/index.md)|Color to set\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

