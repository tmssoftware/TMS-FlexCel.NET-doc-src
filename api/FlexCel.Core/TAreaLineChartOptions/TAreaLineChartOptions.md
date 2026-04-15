---
uid: TAreaLineChartOptions.TAreaLineChartOptions
description: TAreaLineChartOptions.TAreaLineChartOptions
---

# TAreaLineChartOptions\.TAreaLineChartOptions Constructor

Creates a new TAreaLineChartOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TAreaLineChartOptions(<a href="../TChartType.md">TChartType</a> aChartType, Int32 aAxisNumber, Boolean aChangeColorsOnEachSeries, Int32 aZOrder, <a href="../TStackedMode.md">TStackedMode</a> aStackedMode, Boolean aHasShadow, <a href="../ChartSeriesOptions/index.md">ChartSeriesOptions</a> aSeriesOptions, <a href="../TChartDropBars/index.md">TChartDropBars</a> aDropBars, <a href="../TDataLabel/index.md">TDataLabel</a> aDefaultLabel)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aChartType**|[TChartType](../TChartType.md)|Type of chart\. Must be Area or line\.|
||**aAxisNumber**|Int32|Axis where this chart group belongs, 0 is primary, 1 is secondary\.|
||**aChangeColorsOnEachSeries**|Boolean|If false, all series will be the same color\.|
||**aZOrder**|Int32|Z\-Order of this chart group, with 0 being the bottom\. Chart groups with lower z\-Order are drawn below the ones with higher ones\.|
||**aStackedMode**|[TStackedMode](../TStackedMode.md)|[TStackedMode](../TStackedMode.md) of the chart\.|
||**aHasShadow**|Boolean|True if the chart lines have shadows\.|
||**aSeriesOptions**|[ChartSeriesOptions](../ChartSeriesOptions/index.md)|Global options that apply to all the series on this group\. This instance will be copied\.|
||**aDropBars**|[TChartDropBars](../TChartDropBars/index.md)|Drop Bars, lines and Hi/lo information\. This value will be copied\.|
||**aDefaultLabel**|[TDataLabel](../TDataLabel/index.md)|Default label properties for labels in this group\.|


## See also

* [TAreaLineChartOptions](../TAreaLineChartOptions/index.md)

