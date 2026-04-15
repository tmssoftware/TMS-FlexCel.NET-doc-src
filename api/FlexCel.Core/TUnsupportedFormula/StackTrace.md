---
uid: TUnsupportedFormula.StackTrace
description: TUnsupportedFormula.StackTrace
---

# TUnsupportedFormula\.StackTrace Property

This property only has a value is the error is [TUnsupportedFormulaErrorType.CircularReference](../TUnsupportedFormulaErrorType.md)\. It contains a list of all the cells that lead to this cell having to recalculate itself\. Note that this stack is limited to the last [ExcelFile.CellStackTraceMaxSize](../ExcelFile/CellStackTraceMaxSize.md) elements to avoid consuming too much memory\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TCellAddressWithFileName/index.md">TCellAddressWithFileName</a>[] StackTrace { get; set; }</code></pre>

## See also

* [TUnsupportedFormula](../TUnsupportedFormula/index.md)

