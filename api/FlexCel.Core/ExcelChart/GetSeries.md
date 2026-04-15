---
uid: ExcelChart.GetSeries
description: ExcelChart.GetSeries
---

# ExcelChart\.GetSeries Method

Returns a series definition\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../ChartSeries/index.md">ChartSeries</a> GetSeries(Int32 index, Boolean getDefinitions, Boolean getValues, Boolean getOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series you want to return\. \(1 based\)|
||**getDefinitions**|Boolean|If false, this method will not return the series formulas, so it will be a little faster\.|
||**getValues**|Boolean|If false, this method will not return the series values, so it will be a little faster and use less memory\.|
||**getOptions**|Boolean|If false, this method will not return the series options\.|


## Returns

series description\.

## See also

* [ExcelChart](../ExcelChart/index.md)

