---
uid: ChartLineOptions.ChartLineOptions
description: ChartLineOptions.ChartLineOptions
---

# ChartLineOptions\.ChartLineOptions Constructor

## Overloads

* [ChartLineOptions\.ChartLineOptions\(TShapeLine\)](#chartlineoptionschartlineoptionstshapeline)
* [ChartLineOptions\.ChartLineOptions\(TDrawingColor, Nullable\<Int32>\)](#chartlineoptionschartlineoptionstdrawingcolor-nullableint32)

# ChartLineOptions\.ChartLineOptions\(TShapeLine\)
Creates a new ChartSeriesLineOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartLineOptions(<a href="../TShapeLine/index.md">TShapeLine</a> aShapeLine)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aShapeLine**|[TShapeLine](../TShapeLine/index.md)|Line fill definition\.|


## See also

* [ChartLineOptions](../ChartLineOptions/index.md)

# ChartLineOptions\.ChartLineOptions\(TDrawingColor, Nullable\<Int32>\)
This is a convenience constructor to create the most common line which is just a solid line with a color and width\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartLineOptions(<a href="../TDrawingColor/index.md">TDrawingColor</a> aColor, Nullable&lt;Int32&gt; aWidth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aColor**|[TDrawingColor](../TDrawingColor/index.md)|Color of the line\.|
||**aWidth**|Nullable\<Int32>|Width of the line in EMUs \(1 pt = 12700 EMUs\)\. If null, width of the theme will be used\.|


## See also

* [ChartLineOptions](../ChartLineOptions/index.md)

