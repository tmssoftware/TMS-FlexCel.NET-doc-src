---
uid: ExcelChart.SetTrendline
description: ExcelChart.SetTrendline
---

# ExcelChart\.SetTrendline Method

Gets a trendline for a chart\. This method is only implemented for xlsx charts\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetTrendline(Int32 chartIndex, Int32 seriesIndex, <a href="../TChartTrendline/index.md">TChartTrendline</a> trendline)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**chartIndex**|Int32|Index of the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [SubchartCount](SubchartCount.md)|
||**seriesIndex**|Int32|Index of the series in the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [SeriesInSubchart](SeriesInSubchart.md)|
||**trendline**|[TChartTrendline](../TChartTrendline/index.md)|Trendline definition\.|


## See also

* [ExcelChart](../ExcelChart/index.md)

