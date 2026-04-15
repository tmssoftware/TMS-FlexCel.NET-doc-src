---
uid: TDataLabel.PositionZeroBased
description: TDataLabel.PositionZeroBased
---

# TDataLabel\.PositionZeroBased Property

Coordinates in percent of the chart area\. Different from [PositionXls](PositionXls.md) this value has no margin attached\.
In old xls files, this value might not be set\. If set, it should always be used instead of [PositionXls](PositionXls.md)\.
Note that for titles and axis titles the height and width is always automatic\. For data labels in xlsx files, you can specify a size\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Nullable&lt;<a href="../TChartRelativeRectangle/index.md">TChartRelativeRectangle</a>&gt; PositionZeroBased { get; set; }</code></pre>

## See also

* [TDataLabel](../TDataLabel/index.md)

