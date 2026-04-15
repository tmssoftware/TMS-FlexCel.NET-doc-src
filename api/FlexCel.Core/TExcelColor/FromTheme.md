---
uid: TExcelColor.FromTheme
description: TExcelColor.FromTheme
---

# TExcelColor\.FromTheme Method

## Overloads

* [TExcelColor\.FromTheme\(TThemeColor\)](#texcelcolorfromthemetthemecolor)
* [TExcelColor\.FromTheme\(TThemeColor, Double\)](#texcelcolorfromthemetthemecolor-double)

# TExcelColor\.FromTheme\(TThemeColor\)
Returns a color class with a specified theme color and tint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromTheme(<a href="../TThemeColor.md">TThemeColor</a> themeColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../TThemeColor.md)|Theme color index\.|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.FromTheme\(TThemeColor, Double\)
Returns a color class with a specified theme color and tint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromTheme(<a href="../TThemeColor.md">TThemeColor</a> themeColor, Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**themeColor**|[TThemeColor](../TThemeColor.md)|Theme color index\.|
||**tint**|Double|Tint for the color\.<br /><br /><br /><br /><br />If you try to set a value less than \-1 it will be stored as \-1, and values bigger than 1 as 1\. No exceptions will be raised\.<br />|


## See also

* [TExcelColor](../TExcelColor/index.md)

