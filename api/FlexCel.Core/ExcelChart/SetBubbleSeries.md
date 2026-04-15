---
uid: ExcelChart.SetBubbleSeries
description: ExcelChart.SetBubbleSeries
---

# ExcelChart\.SetBubbleSeries Method

Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetBubbleSeries(Int32 index, <a href="../ChartBubbleSeries/index.md">ChartBubbleSeries</a> bubbleSeries)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series with the bubbles you want to set\. \(1 based\)|
||**bubbleSeries**|[ChartBubbleSeries](../ChartBubbleSeries/index.md)|The bubble series definition\.|


## See also

* [ExcelChart](../ExcelChart/index.md)

