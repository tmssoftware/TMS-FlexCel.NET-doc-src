---
uid: ExcelFile.ColCountOnlyData
description: ExcelFile.ColCountOnlyData
---

# ExcelFile\.ColCountOnlyData Property

While [ColCount](ColCount.md) will return the maximum column including both data and formatted columns, this method doesn't include formatted columns, only cells with data, and it is normally what you need to use\.

**Important:** This method includes blank formatted cells\. See [The Maximum Used Column On A Sheet](xref:TheMaximumUsedColumnOnASheet)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 ColCountOnlyData { get; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

