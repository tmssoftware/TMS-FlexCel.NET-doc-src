---
uid: XlsFile.ColCountOnlyData
description: XlsFile.ColCountOnlyData
---

# XlsFile\.ColCountOnlyData Property

While [ExcelFile.ColCount](../../FlexCel.Core/ExcelFile/ColCount.md) will return the maximum column including both data and formatted columns, this method doesn't include formatted columns, only cells with data, and it is normally what you need to use\.

**Important:** This method includes blank formatted cells\. See [The Maximum Used Column On A Sheet](xref:TheMaximumUsedColumnOnASheet)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 ColCountOnlyData { get; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

