---
uid: XlsFile.SetTheme
description: XlsFile.SetTheme
---

# XlsFile\.SetTheme Method

This is an advanced method, that allows you to set the full theme in use\. Normally you will just want to replace colors, and you can do this with [ExcelFile.SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](../../FlexCel.Core/ExcelFile/SetColorTheme.md#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor) and [ExcelFile.GetColorTheme\(TPrimaryThemeColor\)](../../FlexCel.Core/ExcelFile/GetColorTheme.md#excelfilegetcolorthemetprimarythemecolor) methods\.



## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetTheme(<a href="../../FlexCel.Core/TTheme/index.md">TTheme</a> aTheme)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTheme**|[TTheme](../../FlexCel.Core/TTheme/index.md)|Theme to set\. You would normally use the result from [ExcelFile.GetTheme](../../FlexCel.Core/ExcelFile/GetTheme.md) here, or you might load a method from a "\.tmx" file\.<br />There are many standard tmx files available in an Office installation under the "Document Themes Version" folder|


## See also

* [XlsFile](../XlsFile/index.md)

