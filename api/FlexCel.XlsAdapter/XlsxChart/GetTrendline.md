---
uid: XlsxChart.GetTrendline
description: XlsxChart.GetTrendline
---

# XlsxChart\.GetTrendline Method

Gets a trendline for a chart\. This method is only implemented for xlsx charts\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TChartTrendline/index.md">TChartTrendline</a> GetTrendline(Int32 chartIndex, Int32 seriesIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**chartIndex**|Int32|Index of the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SubchartCount](../../FlexCel.Core/ExcelChart/SubchartCount.md)|
||**seriesIndex**|Int32|Index of the series in the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SeriesInSubchart](../../FlexCel.Core/ExcelChart/SeriesInSubchart.md)|


## Returns

The trendline definition if there is one, null otherwise\. For xls charts this method will always return null\.

## See also

* [XlsxChart](../XlsxChart/index.md)

