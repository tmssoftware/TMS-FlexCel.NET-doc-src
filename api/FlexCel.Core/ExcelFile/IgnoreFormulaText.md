---
uid: ExcelFile.IgnoreFormulaText
description: ExcelFile.IgnoreFormulaText
---

# ExcelFile\.IgnoreFormulaText Property

This is an optimization property\. If you set it to true, methods like GetCellValue or GetNamedRange won't return the formula text, just the formula results\. If you don't care about formula texts, setting this property to true can speed up the processing of huge files\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean IgnoreFormulaText { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

