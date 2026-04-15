---
uid: ExcelFile.CellStackTraceMaxSize
description: ExcelFile.CellStackTraceMaxSize
---

# ExcelFile\.CellStackTraceMaxSize Property

Defines what is the maximum number of entries returned in the stack trace when calling [RecalcAndVerify](RecalcAndVerify.md)\.
In order to keep the stack trace not too big this number is limited, but if you need a bigger stack trace to see the full loop of cells you can increase this number\. Note that if you want to calculate linked files, you need to set the property [TWorkspace.CellStackTraceMaxSize](../TWorkspace/CellStackTraceMaxSize.md) instead and it will affect all workbooks\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 CellStackTraceMaxSize { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

