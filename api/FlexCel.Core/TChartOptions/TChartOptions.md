---
uid: TChartOptions.TChartOptions
description: TChartOptions.TChartOptions
---

# TChartOptions\.TChartOptions Constructor

Creates a new TChartOptions instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TChartOptions(<a href="../TChartType.md">TChartType</a> aChartType, Boolean aChangeColorsOnEachSeries, Int32 aZOrder, Int32 aAxisNumber, <a href="../ChartSeriesOptions/index.md">ChartSeriesOptions</a> aSeriesOptions, <a href="../TDataLabel/index.md">TDataLabel</a> aDefaultLabel)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aChartType**|[TChartType](../TChartType.md)|Type of the chart\.|
||**aChangeColorsOnEachSeries**|Boolean|If false, all series will be the same color\.|
||**aZOrder**|Int32|Z\-Order of this chart group, with 0 being the bottom\. Chart groups with lower z\-Order are drawn below the ones with higher ones\.|
||**aAxisNumber**|Int32|Axis where this chart group belongs, 0 is primary, 1 is secondary\.|
||**aSeriesOptions**|[ChartSeriesOptions](../ChartSeriesOptions/index.md)|Global options that apply to all the series on this group\. This instance will be copied\.|
||**aDefaultLabel**|[TDataLabel](../TDataLabel/index.md)|Default label properties for labels on this series group\.|


## See also

* [TChartOptions](../TChartOptions/index.md)

