---
uid: XlsFile.AddChartSheet
description: XlsFile.AddChartSheet
---

# XlsFile\.AddChartSheet Method

Adds a chart sheet to the file\. You can then add series and customize the returned ExcelChart object\.
Note that as this is a chart sheet, the anchor is ignored\.
The ActiveSheet after adding the chart will be set to the newly inserted chart\.

**Important:** This method only works in xlsx files\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/ExcelChart/index.md">ExcelChart</a> AddChartSheet(Int32 insertBefore, <a href="../../FlexCel.Core/TChartType.md">TChartType</a> chartType, <a href="../../FlexCel.Core/ChartStyle/index.md">ChartStyle</a> aChartStyle, Boolean roundedCorners, Boolean print, Boolean isLocked)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**insertBefore**|Int32|The sheet before which we will insert \(1 based\)\. This might be SheetCount \+ 1, to insert at the end of the Workbook\.|
||**chartType**|[TChartType](../../FlexCel.Core/TChartType.md)|Kind of chart created\. Note that you can have more than one type of chart in the same chart, so this just sets the base chart type\. You can add other chart types over it\.|
||**aChartStyle**|[ChartStyle](../../FlexCel.Core/ChartStyle/index.md)|Theme of the chart\.<br /><br />This is a number between 1 and 48 which defines many standard properties for the chart, like the default line width for the series or the legend\.<br />The default style is 2\.<br />|
||**roundedCorners**|Boolean|If true, the chart will have rounded corners\.|
||**print**|Boolean|True if the chart should be printed\.|
||**isLocked**|Boolean|True if the chart is locked\.|


## See also

* [XlsFile](../XlsFile/index.md)

