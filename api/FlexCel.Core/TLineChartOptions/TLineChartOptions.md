---
uid: TLineChartOptions.TLineChartOptions
description: TLineChartOptions.TLineChartOptions
---

# TLineChartOptions\.TLineChartOptions Constructor

## Overloads

* [TLineChartOptions\.TLineChartOptions\(Boolean, TStackedMode, TChartDropBars\)](#tlinechartoptionstlinechartoptionsboolean-tstackedmode-tchartdropbars)
* [TLineChartOptions\.TLineChartOptions\(Int32, Boolean, Int32, TStackedMode, Boolean, ChartSeriesOptions, TChartDropBars, TDataLabel\)](#tlinechartoptionstlinechartoptionsint32-boolean-int32-tstackedmode-boolean-chartseriesoptions-tchartdropbars-tdatalabel)

# TLineChartOptions\.TLineChartOptions\(Boolean, TStackedMode, TChartDropBars\)
Creates a new TLineChartOptions instance\. This overload is simplified for the values that make sense when setting the chart options\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineChartOptions(Boolean aChangeColorsOnEachSeries, <a href="../TStackedMode.md">TStackedMode</a> aStackedMode, <a href="../TChartDropBars/index.md">TChartDropBars</a> aDropBars)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aChangeColorsOnEachSeries**|Boolean|If false, all series will be the same color\.|
||**aStackedMode**|[TStackedMode](../TStackedMode.md)|[TStackedMode](../TStackedMode.md) of the chart\.|
||**aDropBars**|[TChartDropBars](../TChartDropBars/index.md)|Drop bars and lines information\. This value will be copied\.|


## See also

* [TLineChartOptions](../TLineChartOptions/index.md)

# TLineChartOptions\.TLineChartOptions\(Int32, Boolean, Int32, TStackedMode, Boolean, ChartSeriesOptions, TChartDropBars, TDataLabel\)
Creates a new TLineChartOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TLineChartOptions(Int32 aAxisNumber, Boolean aChangeColorsOnEachSeries, Int32 aZOrder, <a href="../TStackedMode.md">TStackedMode</a> aStackedMode, Boolean aHasShadow, <a href="../ChartSeriesOptions/index.md">ChartSeriesOptions</a> aSeriesOptions, <a href="../TChartDropBars/index.md">TChartDropBars</a> aDropBars, <a href="../TDataLabel/index.md">TDataLabel</a> aDefaultLabel)</code></pre>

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

* [TLineChartOptions](../TLineChartOptions/index.md)

