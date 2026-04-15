---
uid: XlsxChart.SetDataLabelsRange
description: XlsxChart.SetDataLabelsRange
---

# XlsxChart\.SetDataLabelsRange Method

Sets the range of cells for a "Label Contains: " "Value from Cells" option in the labels\.
Note that for this to work, you also need to use the string \[CELLRANGE\] in the label definition\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetDataLabelsRange(Int32 chartIndex, Int32 seriesIndex, <a href="../../FlexCel.Core/TDataLabelsRange/index.md">TDataLabelsRange</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**chartIndex**|Int32|Index of the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SubchartCount](../../FlexCel.Core/ExcelChart/SubchartCount.md)|
||**seriesIndex**|Int32|Index of the series in the chart \(1 based\)\. Must be bigger than 0 and less\-or\-equal than [ExcelChart.SeriesInSubchart](../../FlexCel.Core/ExcelChart/SeriesInSubchart.md)|
||**value**|[TDataLabelsRange](../../FlexCel.Core/TDataLabelsRange/index.md)|Value of the range for the series\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

