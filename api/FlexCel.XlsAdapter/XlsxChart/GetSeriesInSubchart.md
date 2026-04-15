---
uid: XlsxChart.GetSeriesInSubchart
description: XlsxChart.GetSeriesInSubchart
---

# XlsxChart\.GetSeriesInSubchart Method

Returns a series definition for a given subchart\. Note: This method only works in xlsx files\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/ChartSeries/index.md">ChartSeries</a> GetSeriesInSubchart(Int32 subchart, Int32 indexInSubchart, Boolean getDefinitions, Boolean getValues, Boolean getOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**subchart**|Int32|Subchart where we want to get the series from\. \(1 based\)|
||**indexInSubchart**|Int32|Index of the series you want to return in the given subchart\. \(1 based\)|
||**getDefinitions**|Boolean|If false, this method will not return the series formulas, so it will be a little faster\.|
||**getValues**|Boolean|If false, this method will not return the series values, so it will be a little faster and use less memory\.|
||**getOptions**|Boolean|If false, this method will not return the series options\.|


## Returns

series description\.

## See also

* [XlsxChart](../XlsxChart/index.md)

