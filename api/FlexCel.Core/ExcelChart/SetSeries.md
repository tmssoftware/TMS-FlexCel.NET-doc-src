---
uid: ExcelChart.SetSeries
description: ExcelChart.SetSeries
---

# ExcelChart\.SetSeries Method

Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetSeries(Int32 index, <a href="../ChartSeries/index.md">ChartSeries</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the series to set\.\(1 based\)|
||**value**|[ChartSeries](../ChartSeries/index.md)|Series definition\.|


## See also

* [ExcelChart](../ExcelChart/index.md)

