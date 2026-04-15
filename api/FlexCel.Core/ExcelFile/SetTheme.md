---
uid: ExcelFile.SetTheme
description: ExcelFile.SetTheme
---

# ExcelFile\.SetTheme Method

This is an advanced method, that allows you to set the full theme in use\. Normally you will just want to replace colors, and you can do this with [SetColorTheme\(TPrimaryThemeColor, TDrawingColor\)](SetColorTheme.md#excelfilesetcolorthemetprimarythemecolor-tdrawingcolor) and [GetColorTheme\(TPrimaryThemeColor\)](GetColorTheme.md#excelfilegetcolorthemetprimarythemecolor) methods\.



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetTheme(<a href="../TTheme/index.md">TTheme</a> aTheme)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTheme**|[TTheme](../TTheme/index.md)|Theme to set\. You would normally use the result from [GetTheme](GetTheme.md) here, or you might load a method from a "\.tmx" file\.<br />There are many standard tmx files available in an Office installation under the "Document Themes Version" folder|


## See also

* [ExcelFile](../ExcelFile/index.md)

