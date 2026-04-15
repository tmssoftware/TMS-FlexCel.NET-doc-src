---
uid: XlsFile.SetColorTheme
description: XlsFile.SetColorTheme
---

# XlsFile\.SetColorTheme Method

## Overloads

* [XlsFile\.SetColorTheme\(TThemeColor, TDrawingColor\)](#xlsfilesetcolorthemetthemecolor-tdrawingcolor)
* [XlsFile\.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](#xlsfilesetcolorthemetprimarythemecolor-tdrawingcolor)

# XlsFile\.SetColorTheme\(TThemeColor, TDrawingColor\)
Changes a color on the Excel theme\. Only has effect in Excel 2007\.

**This method is provided to not break compatibility with older FlexCel versions\.
In newer code, you should use [ExcelFile.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](../../FlexCel.Core/ExcelFile/SetColorTheme.md#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor) instead\.**
If you want to change the full theme, use [ExcelFile.GetTheme](../../FlexCel.Core/ExcelFile/GetTheme.md) and [ExcelFile.SetTheme](../../FlexCel.Core/ExcelFile/SetTheme.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColorTheme(<a href="../../FlexCel.Core/TThemeColor.md">TThemeColor</a> themeColor, <a href="../../FlexCel.Core/TDrawingColor/index.md">TDrawingColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../../FlexCel.Core/TThemeColor.md)|Color of the theme to change\. The only values that make sense are those included in [TPrimaryThemeColor](../../FlexCel.Core/TPrimaryThemeColor.md)\. Colors outside that range will be mapped to the nearest color: For example  Background1 will be mapped to Light1 and ForeGround1 will be mapped to Dark1\.|
||**value**|[TDrawingColor](../../FlexCel.Core/TDrawingColor/index.md)|Color to set\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)
Changes a color on the Excel theme\. Only has effect in Excel 2007\.

If you want to change the full theme, use [ExcelFile.GetTheme](../../FlexCel.Core/ExcelFile/GetTheme.md) and [ExcelFile.SetTheme](../../FlexCel.Core/ExcelFile/SetTheme.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColorTheme(<a href="../../FlexCel.Core/TPrimaryThemeColor.md">TPrimaryThemeColor</a> themeColor, <a href="../../FlexCel.Core/TDrawingColor/index.md">TDrawingColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TPrimaryThemeColor](../../FlexCel.Core/TPrimaryThemeColor.md)|Color of the theme to change\.|
||**value**|[TDrawingColor](../../FlexCel.Core/TDrawingColor/index.md)|Color to set\.|


## See also

* [XlsFile](../XlsFile/index.md)

