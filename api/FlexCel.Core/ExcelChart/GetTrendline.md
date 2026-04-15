---
uid: ExcelChart.GetTrendline
description: ExcelChart.GetTrendline
---

# ExcelChart\.GetTrendline Method

Gets a trendline for a chart\. This method is only implemented for xlsx charts\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TChartTrendline/index.md">TChartTrendline</a> GetTrendline(Int32 chartIndex, Int32 seriesIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**chartIndex**|Int32|Index of the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [SubchartCount](SubchartCount.md)|
||**seriesIndex**|Int32|Index of the series in the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [SeriesInSubchart](SeriesInSubchart.md)|


## Returns

The trendline definition if there is one, null otherwise\. For xls charts this method will always return null\.

## See also

* [ExcelChart](../ExcelChart/index.md)

