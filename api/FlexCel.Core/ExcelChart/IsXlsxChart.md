---
uid: ExcelChart.IsXlsxChart
description: ExcelChart.IsXlsxChart
---

# ExcelChart\.IsXlsxChart Property

Returns true if the chart is defined inside an xlsx file instead of xls\. While both charts in xls and xlsx files are mostly compatible, some behaviors can change depending on what type of chart this is\. For example, if the first series in an xls chart is pie, it won't draw gridlines even if the second isn't\. In xlsx charts, if another series is not pie, Excel will draw the gridlines\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean IsXlsxChart { get; }</code></pre>

## See also

* [ExcelChart](../ExcelChart/index.md)

