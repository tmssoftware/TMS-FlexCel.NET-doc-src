---
uid: PdfWriter.DrawString
description: PdfWriter.DrawString
---

# PdfWriter\.DrawString Method

## Overloads

* [PdfWriter\.DrawString\(String, TUIFont, TUIBrush, Double, Double\)](#pdfwriterdrawstringstring-tuifont-tuibrush-double-double)
* [PdfWriter\.DrawString\(String, TUIFont, TUITextDecoration, TUIBrush, Double, Double\)](#pdfwriterdrawstringstring-tuifont-tuitextdecoration-tuibrush-double-double)
* [PdfWriter\.DrawString\(String, TUIFont, TUIPen, TUIBrush, Double, Double\)](#pdfwriterdrawstringstring-tuifont-tuipen-tuibrush-double-double)
* [PdfWriter\.DrawString\(String, TUIFont, TUITextDecoration, TUIPen, TUIBrush, Double, Double\)](#pdfwriterdrawstringstring-tuifont-tuitextdecoration-tuipen-tuibrush-double-double)

# PdfWriter\.DrawString\(String, TUIFont, TUIBrush, Double, Double\)
Writes a string to the current page\. This overload doesn't do text decorations like underline or strike\-through\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawString(String s, <a href="../../FlexCel.Core/TUIFont/index.md">TUIFont</a> aFont, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, Double x, Double y)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s**|String|String to write\.|
||**aFont**|[TUIFont](../../FlexCel.Core/TUIFont/index.md)|Font to draw the text\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush used for Color\.|
||**x**|Double|X coord\. \(default from bottom left\)|
||**y**|Double|Y coord\. \(default from bottom left\. Might change with [YAxisGrowsDown](YAxisGrowsDown.md) value\)|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.DrawString\(String, TUIFont, TUITextDecoration, TUIBrush, Double, Double\)
Writes a string to the current page\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawString(String s, <a href="../../FlexCel.Core/TUIFont/index.md">TUIFont</a> aFont, <a href="../../FlexCel.Core/TUITextDecoration/index.md">TUITextDecoration</a> aTextDecoration, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, Double x, Double y)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s**|String|String to write\.|
||**aFont**|[TUIFont](../../FlexCel.Core/TUIFont/index.md)|Font to draw the text\.|
||**aTextDecoration**|[TUITextDecoration](../../FlexCel.Core/TUITextDecoration/index.md)|Text decorations, like underline or strikeout\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush used for Color\.|
||**x**|Double|X coord\. \(default from bottom left\)|
||**y**|Double|Y coord\. \(default from bottom left\. Might change with [YAxisGrowsDown](YAxisGrowsDown.md) value\)|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.DrawString\(String, TUIFont, TUIPen, TUIBrush, Double, Double\)
Writes a string to the current page\. \. This overload doesn't do text decorations like underline or strike\-through\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawString(String s, <a href="../../FlexCel.Core/TUIFont/index.md">TUIFont</a> aFont, <a href="../../FlexCel.Core/TUIPen/index.md">TUIPen</a> aPen, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, Double x, Double y)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s**|String|String to write\.|
||**aFont**|[TUIFont](../../FlexCel.Core/TUIFont/index.md)|Font to draw the text\.|
||**aPen**|[TUIPen](../../FlexCel.Core/TUIPen/index.md)|Pen to draw the text outline\. If null, no outline will be drawn\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush used for Color\. If null, only the outline will be drawn\.|
||**x**|Double|X coord\. \(default from bottom left\)|
||**y**|Double|Y coord\. \(default from bottom left\. Might change with [YAxisGrowsDown](YAxisGrowsDown.md) value\)|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.DrawString\(String, TUIFont, TUITextDecoration, TUIPen, TUIBrush, Double, Double\)
Writes a string to the current page\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawString(String s, <a href="../../FlexCel.Core/TUIFont/index.md">TUIFont</a> aFont, <a href="../../FlexCel.Core/TUITextDecoration/index.md">TUITextDecoration</a> aTextDecoration, <a href="../../FlexCel.Core/TUIPen/index.md">TUIPen</a> aPen, <a href="../../FlexCel.Core/TUIBrush/index.md">TUIBrush</a> aBrush, Double x, Double y)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s**|String|String to write\.|
||**aFont**|[TUIFont](../../FlexCel.Core/TUIFont/index.md)|Font to draw the text\.|
||**aTextDecoration**|[TUITextDecoration](../../FlexCel.Core/TUITextDecoration/index.md)|Underlines and strikeouts of the text\.|
||**aPen**|[TUIPen](../../FlexCel.Core/TUIPen/index.md)|Pen to draw the text outline\. If null, no outline will be drawn\.|
||**aBrush**|[TUIBrush](../../FlexCel.Core/TUIBrush/index.md)|Brush used for Color\. If null, only the outline will be drawn\.|
||**x**|Double|X coord\. \(default from bottom left\)|
||**y**|Double|Y coord\. \(default from bottom left\. Might change with [YAxisGrowsDown](YAxisGrowsDown.md) value\)|


## See also

* [PdfWriter](../PdfWriter/index.md)

