---
uid: XlsxChart.SetSeriesInSubchart
description: XlsxChart.SetSeriesInSubchart
---

# XlsxChart\.SetSeriesInSubchart Method

Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetSeriesInSubchart(Int32 subchart, Int32 indexInSubchart, <a href="../../FlexCel.Core/ChartSeries/index.md">ChartSeries</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**subchart**|Int32|Subchart where we want to set the series\. \(1 based\)|
||**indexInSubchart**|Int32|Index of the series to set inside the subchart\.\(1 based\)|
||**value**|[ChartSeries](../../FlexCel.Core/ChartSeries/index.md)|Series definition\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

