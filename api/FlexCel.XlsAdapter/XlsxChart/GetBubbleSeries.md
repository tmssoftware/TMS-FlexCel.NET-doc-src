---
uid: XlsxChart.GetBubbleSeries
description: XlsxChart.GetBubbleSeries
---

# XlsxChart\.GetBubbleSeries Method

Returns the bubble definition for a series when in a bubble chart\.



## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/ChartBubbleSeries/index.md">ChartBubbleSeries</a> GetBubbleSeries(Int32 index, Boolean getDefinitions, Boolean getValues)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series with the bubbles you want to return\. \(1 based\)|
||**getDefinitions**|Boolean|If false, this method will not return the bubble formulas, so it will be a little faster\.|
||**getValues**|Boolean|If false, this method will not return the bubble values, so it will be a little faster and use less memory\.|


## Returns

Bubble descriptions\.

## See also

* [XlsxChart](../XlsxChart/index.md)

