---
uid: ExcelFont.CreateFont
description: ExcelFont.CreateFont
---

# ExcelFont\.CreateFont Method

## Overloads

* [ExcelFont\.CreateFont\(String, Double, TUIFontStyle\)](#excelfontcreatefontstring-double-tuifontstyle)
* [ExcelFont\.CreateFont\(TUIFont, TUIColor, TUITextDecoration, Double\)](#excelfontcreatefonttuifont-tuicolor-tuitextdecoration-double)

# ExcelFont\.CreateFont\(String, Double, TUIFontStyle\)
Tries to create a new font given the Excel data\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIFont/index.md">TUIFont</a> CreateFont(String FontName, Double FontSize, <a href="../TUIFontStyle.md">TUIFontStyle</a> Style)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**FontName**|String|Name of the font we want to create\.|
||**FontSize**|Double|Size of the font\.|
||**Style**|[TUIFontStyle](../TUIFontStyle.md)|Style of the font\.|


## Returns

A new font with the desired parameters\.

## See also

* [ExcelFont](../ExcelFont/index.md)

# ExcelFont\.CreateFont\(TUIFont, TUIColor, TUITextDecoration, Double\)
Creates a font given another font, with a different color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TFlxFont/index.md">TFlxFont</a> CreateFont(<a href="../TUIFont/index.md">TUIFont</a> aFont, <a href="../TUIColor/index.md">TUIColor</a> aFontColor, <a href="../TUITextDecoration/index.md">TUITextDecoration</a> aTextDecoration, Double aScale)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFont**|[TUIFont](../TUIFont/index.md)|Font to be used as base\.|
||**aFontColor**|[TUIColor](../TUIColor/index.md)|New font color\.|
||**aTextDecoration**|[TUITextDecoration](../TUITextDecoration/index.md)|Underline/strikeout|
||**aScale**|Double|Scale for the font\. For normal uses, specify 1\. A value of 2 would mean to create a file with twice the size\.|


## See also

* [ExcelFont](../ExcelFont/index.md)

