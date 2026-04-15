---
uid: ExcelChart.SetChartOptions
description: ExcelChart.SetChartOptions
---

# ExcelChart\.SetChartOptions Method

Sets the chart options of a specific subchart inside the chart\. Note that while a chart can have multiple subcharts inside \(for example one pie subchart and one line subchart\), normally there is only one subchart and so the SubchartPos parameter is normally 1\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetChartOptions(Int32 subchartPos, <a href="../TChartOptions/index.md">TChartOptions</a> options)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**subchartPos**|Int32|Position of the subchart \(1 based\)|
||**options**|[TChartOptions](../TChartOptions/index.md)|Options to set in the subchart\.|


## See also

* [ExcelChart](../ExcelChart/index.md)

