---
uid: ExcelChart.GetBubbleSeries
description: ExcelChart.GetBubbleSeries
---

# ExcelChart\.GetBubbleSeries Method

Returns the bubble definition for a series when in a bubble chart\.



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../ChartBubbleSeries/index.md">ChartBubbleSeries</a> GetBubbleSeries(Int32 index, Boolean getDefinitions, Boolean getValues)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series with the bubbles you want to return\. \(1 based\)|
||**getDefinitions**|Boolean|If false, this method will not return the bubble formulas, so it will be a little faster\.|
||**getValues**|Boolean|If false, this method will not return the bubble values, so it will be a little faster and use less memory\.|


## Returns

Bubble descriptions\.

## See also

* [ExcelChart](../ExcelChart/index.md)

