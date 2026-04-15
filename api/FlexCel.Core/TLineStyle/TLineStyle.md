---
uid: TLineStyle.TLineStyle
description: TLineStyle.TLineStyle
---

# TLineStyle\.TLineStyle Constructor

## Overloads

* [TLineStyle\.TLineStyle\(TFillStyle\)](#tlinestyletlinestyletfillstyle)
* [TLineStyle\.TLineStyle\(TFillStyle, Nullable\<Int32>\)](#tlinestyletlinestyletfillstyle-nullableint32)
* [TLineStyle\.TLineStyle\(TDrawingColor, Nullable\<Int32>\)](#tlinestyletlinestyletdrawingcolor-nullableint32)
* [TLineStyle\.TLineStyle\(TFillStyle, Nullable\<Int32>, Nullable\<TPenAlignment>, Nullable\<TLineCap>, Nullable\<TCompoundLineType>, Nullable\<TLineDashing>, Nullable\<TLineJoin>, Nullable\<Double>, Nullable\<TLineArrow>, Nullable\<TLineArrow>\)](#tlinestyletlinestyletfillstyle-nullableint32-nullabletpenalignment-nullabletlinecap-nullabletcompoundlinetype-nullabletlinedashing-nullabletlinejoin-nullabledouble-nullabletlinearrow-nullabletlinearrow)

# TLineStyle\.TLineStyle\(TFillStyle\)
Creates a simple line with most values by default, including default width\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineStyle(<a href="../TFillStyle/index.md">TFillStyle</a> aFill)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFill**|[TFillStyle](../TFillStyle/index.md)|Fill for the line\.|


## See also

* [TLineStyle](../TLineStyle/index.md)

# TLineStyle\.TLineStyle\(TFillStyle, Nullable\<Int32>\)
Creates a simple line with most values by default\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineStyle(<a href="../TFillStyle/index.md">TFillStyle</a> aFill, Nullable&lt;Int32&gt; aWidth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFill**|[TFillStyle](../TFillStyle/index.md)|Fill for the line\.|
||**aWidth**|Nullable\<Int32>|Width of the line in EMUs \(1 pt = 12700 EMUs\)\. If null, width of the theme will be used\.|


## See also

* [TLineStyle](../TLineStyle/index.md)

# TLineStyle\.TLineStyle\(TDrawingColor, Nullable\<Int32>\)
Creates a simple line with a solid color and most values by default\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineStyle(<a href="../TDrawingColor/index.md">TDrawingColor</a> aColor, Nullable&lt;Int32&gt; aWidth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aColor**|[TDrawingColor](../TDrawingColor/index.md)|Color for the line\.|
||**aWidth**|Nullable\<Int32>|Width of the line in EMUs \(1 pt = 12700 EMUs\)\. If null, width of the theme will be used\.|


## See also

* [TLineStyle](../TLineStyle/index.md)

# TLineStyle\.TLineStyle\(TFillStyle, Nullable\<Int32>, Nullable\<TPenAlignment>, Nullable\<TLineCap>, Nullable\<TCompoundLineType>, Nullable\<TLineDashing>, Nullable\<TLineJoin>, Nullable\<Double>, Nullable\<TLineArrow>, Nullable\<TLineArrow>\)
Initializes the line style\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineStyle(<a href="../TFillStyle/index.md">TFillStyle</a> aFill, Nullable&lt;Int32&gt; aWidth, Nullable&lt;<a href="../TPenAlignment.md">TPenAlignment</a>&gt; aPenAlign, Nullable&lt;<a href="../TLineCap.md">TLineCap</a>&gt; aLineCap, Nullable&lt;<a href="../TCompoundLineType.md">TCompoundLineType</a>&gt; aCompoundLineType, Nullable&lt;<a href="../TLineDashing.md">TLineDashing</a>&gt; aDashing, Nullable&lt;<a href="../TLineJoin.md">TLineJoin</a>&gt; aJoin, Nullable&lt;Double&gt; aMiterLim, Nullable&lt;<a href="../TLineArrow/index.md">TLineArrow</a>&gt; aHeadArrow, Nullable&lt;<a href="../TLineArrow/index.md">TLineArrow</a>&gt; aTailArrow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFill**|[TFillStyle](../TFillStyle/index.md)||
||**aWidth**|Nullable\<Int32>||
||**aPenAlign**|Nullable\<[TPenAlignment](../TPenAlignment.md)>||
||**aLineCap**|Nullable\<[TLineCap](../TLineCap.md)>||
||**aCompoundLineType**|Nullable\<[TCompoundLineType](../TCompoundLineType.md)>||
||**aDashing**|Nullable\<[TLineDashing](../TLineDashing.md)>||
||**aJoin**|Nullable\<[TLineJoin](../TLineJoin.md)>||
||**aMiterLim**|Nullable\<Double>||
||**aHeadArrow**|Nullable\<[TLineArrow](../TLineArrow/index.md)>||
||**aTailArrow**|Nullable\<[TLineArrow](../TLineArrow/index.md)>||


## See also

* [TLineStyle](../TLineStyle/index.md)

