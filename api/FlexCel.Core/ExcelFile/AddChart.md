---
uid: ExcelFile.AddChart
description: ExcelFile.AddChart
---

# ExcelFile\.AddChart Method

This method will add a chart to the active sheet\. You can then add series and customize the returned ExcelChart object\.

**Important:** This method only works in xlsx files\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../ExcelChart/index.md">ExcelChart</a> AddChart(<a href="../TShapeProperties/index.md">TShapeProperties</a> objProps, <a href="../TChartType.md">TChartType</a> chartType, <a href="../ChartStyle/index.md">ChartStyle</a> aChartStyle, Boolean roundedCorners)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objProps**|[TShapeProperties](../TShapeProperties/index.md)|Place where the chart will be placed and characteristics like if it is printable or not\.|
||**chartType**|[TChartType](../TChartType.md)|Kind of chart created\. Note that you can have more than one type of chart in the same chart, so this just sets the base chart type\. You can add other chart types over it\.|
||**aChartStyle**|[ChartStyle](../ChartStyle/index.md)|Theme of the chart\.<br /><br />This is a number between 1 and 48 which defines many standard properties for the chart, like the default line width for the series or the legend\.<br />The default style is 2\.<br />|
||**roundedCorners**|Boolean|If true, the chart will have rounded corners\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

