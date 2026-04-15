---
uid: XlsxChart.SetBubbleSeries
description: XlsxChart.SetBubbleSeries
---

# XlsxChart\.SetBubbleSeries Method

Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetBubbleSeries(Int32 index, <a href="../../FlexCel.Core/ChartBubbleSeries/index.md">ChartBubbleSeries</a> bubbleSeries)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series with the bubbles you want to set\. \(1 based\)|
||**bubbleSeries**|[ChartBubbleSeries](../../FlexCel.Core/ChartBubbleSeries/index.md)|The bubble series definition\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

