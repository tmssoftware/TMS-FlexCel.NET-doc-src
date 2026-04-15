---
uid: TShapeLine.TShapeLine
description: TShapeLine.TShapeLine
---

# TShapeLine\.TShapeLine Constructor

## Overloads

* [TShapeLine\.TShapeLine](#tshapelinetshapeline)
* [TShapeLine\.TShapeLine\(Boolean, TLineStyle\)](#tshapelinetshapelineboolean-tlinestyle)
* [TShapeLine\.TShapeLine\(Boolean, TLineStyle, Nullable\<TDrawingColor>, TFormattingType\)](#tshapelinetshapelineboolean-tlinestyle-nullabletdrawingcolor-tformattingtype)

# TShapeLine\.TShapeLine
Creates a black simple line\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TShapeLine()</code></pre>

## See also

* [TShapeLine](../TShapeLine/index.md)

# TShapeLine\.TShapeLine\(Boolean, TLineStyle\)
Creates a line with a line style and no theme\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TShapeLine(Boolean aHasLine, <a href="../TLineStyle/index.md">TLineStyle</a> aLineStyle)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aHasLine**|Boolean|True if the shape has a line\.|
||**aLineStyle**|[TLineStyle](../TLineStyle/index.md)|Custom line style\. If null, the theme line style will be used\.|


## See also

* [TShapeLine](../TShapeLine/index.md)

# TShapeLine\.TShapeLine\(Boolean, TLineStyle, Nullable\<TDrawingColor>, TFormattingType\)
Creates a line with all the options\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TShapeLine(Boolean aHasLine, <a href="../TLineStyle/index.md">TLineStyle</a> aLineStyle, Nullable&lt;<a href="../TDrawingColor/index.md">TDrawingColor</a>&gt; aThemeColor, <a href="../TFormattingType.md">TFormattingType</a> aThemeStyle)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aHasLine**|Boolean|True if the shape has a line\.|
||**aLineStyle**|[TLineStyle](../TLineStyle/index.md)|Custom line style\. If null, the theme line style will be used\.|
||**aThemeColor**|Nullable\<[TDrawingColor](../TDrawingColor/index.md)>|Color to use in a theme line style\. Will be used only if aLineStyle is null\.<br />It has the color that will be used instead of the one in the theme\. All other line properties come from the theme\.|
||**aThemeStyle**|[TFormattingType](../TFormattingType.md)|Theme that will be used for the line\. This only affects the line if aLineStyle is null\.|


## See also

* [TShapeLine](../TShapeLine/index.md)

