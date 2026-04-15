---
uid: TChartFrameOptions.TChartFrameOptions
description: TChartFrameOptions.TChartFrameOptions
---

# TChartFrameOptions\.TChartFrameOptions Constructor

## Overloads

* [TChartFrameOptions\.TChartFrameOptions\(ChartLineOptions, ChartFillOptions, Boolean\)](#tchartframeoptionstchartframeoptionschartlineoptions-chartfilloptions-boolean)
* [TChartFrameOptions\.TChartFrameOptions\(Nullable\<TDrawingColor>, Nullable\<Int32>, Nullable\<TDrawingColor>, Boolean\)](#tchartframeoptionstchartframeoptionsnullabletdrawingcolor-nullableint32-nullabletdrawingcolor-boolean)

# TChartFrameOptions\.TChartFrameOptions\(ChartLineOptions, ChartFillOptions, Boolean\)
Creates a new TChartFrameOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TChartFrameOptions(<a href="../ChartLineOptions/index.md">ChartLineOptions</a> aLineOptions, <a href="../ChartFillOptions/index.md">ChartFillOptions</a> aFillOptions, Boolean aRoundedCorners)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aLineOptions**|[ChartLineOptions](../ChartLineOptions/index.md)|See [LineOptions](LineOptions.md)|
||**aFillOptions**|[ChartFillOptions](../ChartFillOptions/index.md)|See [FillOptions](FillOptions.md)|
||**aRoundedCorners**|Boolean|See [RoundedCorners](RoundedCorners.md)|


## See also

* [TChartFrameOptions](../TChartFrameOptions/index.md)

# TChartFrameOptions\.TChartFrameOptions\(Nullable\<TDrawingColor>, Nullable\<Int32>, Nullable\<TDrawingColor>, Boolean\)
This is a convenience constructor to easily create the most common options which are a solid fill and line\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TChartFrameOptions(Nullable&lt;<a href="../TDrawingColor/index.md">TDrawingColor</a>&gt; aLineColor, Nullable&lt;Int32&gt; aLineWidth, Nullable&lt;<a href="../TDrawingColor/index.md">TDrawingColor</a>&gt; aFillColor, Boolean aRoundedCorners)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aLineColor**|Nullable\<[TDrawingColor](../TDrawingColor/index.md)>|Color for the line\. If null, no line will be used\.|
||**aLineWidth**|Nullable\<Int32>|Width of the line in EMUs \(1 pt = 12700 EMUs\)\. If null, width of the theme will be used\.|
||**aFillColor**|Nullable\<[TDrawingColor](../TDrawingColor/index.md)>|Color for the fill\. If null, no fill will be used\.|
||**aRoundedCorners**|Boolean||


## See also

* [TChartFrameOptions](../TChartFrameOptions/index.md)

