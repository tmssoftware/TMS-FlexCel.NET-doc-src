---
uid: TAreaChartOptions.TAreaChartOptions
description: TAreaChartOptions.TAreaChartOptions
---

# TAreaChartOptions\.TAreaChartOptions Constructor

## Overloads

* [TAreaChartOptions\.TAreaChartOptions\(Boolean, TStackedMode, TChartDropBars\)](#tareachartoptionstareachartoptionsboolean-tstackedmode-tchartdropbars)
* [TAreaChartOptions\.TAreaChartOptions\(Int32, Boolean, Int32, TStackedMode, Boolean, ChartSeriesOptions, TChartDropBars, TDataLabel\)](#tareachartoptionstareachartoptionsint32-boolean-int32-tstackedmode-boolean-chartseriesoptions-tchartdropbars-tdatalabel)

# TAreaChartOptions\.TAreaChartOptions\(Boolean, TStackedMode, TChartDropBars\)
Creates a new TAreaChartOptions instance simplified with the data used in an xlsx chart\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TAreaChartOptions(Boolean aChangeColorsOnEachSeries, <a href="../TStackedMode.md">TStackedMode</a> aStackedMode, <a href="../TChartDropBars/index.md">TChartDropBars</a> aDropBars)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aChangeColorsOnEachSeries**|Boolean|If false, all series will be the same color\.|
||**aStackedMode**|[TStackedMode](../TStackedMode.md)|[TStackedMode](../TStackedMode.md) of the chart\.|
||**aDropBars**|[TChartDropBars](../TChartDropBars/index.md)|Drop bars and lines information\. This value will be copied\.|


## See also

* [TAreaChartOptions](../TAreaChartOptions/index.md)

# TAreaChartOptions\.TAreaChartOptions\(Int32, Boolean, Int32, TStackedMode, Boolean, ChartSeriesOptions, TChartDropBars, TDataLabel\)
Creates a new TAreaChartOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TAreaChartOptions(Int32 aAxisNumber, Boolean aChangeColorsOnEachSeries, Int32 aZOrder, <a href="../TStackedMode.md">TStackedMode</a> aStackedMode, Boolean aHasShadow, <a href="../ChartSeriesOptions/index.md">ChartSeriesOptions</a> aSeriesOptions, <a href="../TChartDropBars/index.md">TChartDropBars</a> aDropBars, <a href="../TDataLabel/index.md">TDataLabel</a> aDefaultLabel)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAxisNumber**|Int32|Axis where this chart group belongs, 0 is primary, 1 is secondary\.|
||**aChangeColorsOnEachSeries**|Boolean|If false, all series will be the same color\.|
||**aZOrder**|Int32|Z\-Order of this chart group, with 0 being the bottom\. Chart groups with lower z\-Order are drawn below the ones with higher ones\.|
||**aStackedMode**|[TStackedMode](../TStackedMode.md)|[TStackedMode](../TStackedMode.md) of the chart\.|
||**aHasShadow**|Boolean|True if the chart lines have shadows\.|
||**aSeriesOptions**|[ChartSeriesOptions](../ChartSeriesOptions/index.md)|Global options that apply to all the series on this group\. This instance will be copied\.|
||**aDropBars**|[TChartDropBars](../TChartDropBars/index.md)|Drop bars and lines information\. This value will be copied\.|
||**aDefaultLabel**|[TDataLabel](../TDataLabel/index.md)|Default label properties for labels in this group\.|


## See also

* [TAreaChartOptions](../TAreaChartOptions/index.md)

