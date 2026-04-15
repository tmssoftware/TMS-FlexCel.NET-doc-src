---
uid: XlsFile.OptionsRecalcMode
description: XlsFile.OptionsRecalcMode
---

# XlsFile\.OptionsRecalcMode Property

Reads and writes the recalculating options in the file\.
**Note that this only affects the file and how Excel will recalculate, not how FlexCel does its recalculation\.** FlexCel ignores this setting and uses [ExcelFile.RecalcMode](../../FlexCel.Core/ExcelFile/RecalcMode.md) instead\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TSheetCalcMode.md">TSheetCalcMode</a> OptionsRecalcMode { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

