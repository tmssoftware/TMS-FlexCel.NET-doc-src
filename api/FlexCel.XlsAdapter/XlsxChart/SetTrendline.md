---
uid: XlsxChart.SetTrendline
description: XlsxChart.SetTrendline
---

# XlsxChart\.SetTrendline Method

Gets a trendline for a chart\. This method is only implemented for xlsx charts\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetTrendline(Int32 chartIndex, Int32 seriesIndex, <a href="../../FlexCel.Core/TChartTrendline/index.md">TChartTrendline</a> trendline)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**chartIndex**|Int32|Index of the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SubchartCount](../../FlexCel.Core/ExcelChart/SubchartCount.md)|
||**seriesIndex**|Int32|Index of the series in the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SeriesInSubchart](../../FlexCel.Core/ExcelChart/SeriesInSubchart.md)|
||**trendline**|[TChartTrendline](../../FlexCel.Core/TChartTrendline/index.md)|Trendline definition\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

