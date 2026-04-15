---
uid: XlsFile.AddChart
description: XlsFile.AddChart
---

# XlsFile\.AddChart Method

This method will add a chart to the active sheet\. You can then add series and customize the returned ExcelChart object\.

**Important:** This method only works in xlsx files\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/ExcelChart/index.md">ExcelChart</a> AddChart(<a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> objProps, <a href="../../FlexCel.Core/TChartType.md">TChartType</a> chartType, <a href="../../FlexCel.Core/ChartStyle/index.md">ChartStyle</a> aChartStyle, Boolean roundedCorners)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objProps**|[TShapeProperties](../../FlexCel.Core/TShapeProperties/index.md)|Place where the chart will be placed and characteristics like if it is printable or not\.|
||**chartType**|[TChartType](../../FlexCel.Core/TChartType.md)|Kind of chart created\. Note that you can have more than one type of chart in the same chart, so this just sets the base chart type\. You can add other chart types over it\.|
||**aChartStyle**|[ChartStyle](../../FlexCel.Core/ChartStyle/index.md)|Theme of the chart\.<br /><br />This is a number between 1 and 48 which defines many standard properties for the chart, like the default line width for the series or the legend\.<br />The default style is 2\.<br />|
||**roundedCorners**|Boolean|If true, the chart will have rounded corners\.|


## See also

* [XlsFile](../XlsFile/index.md)

