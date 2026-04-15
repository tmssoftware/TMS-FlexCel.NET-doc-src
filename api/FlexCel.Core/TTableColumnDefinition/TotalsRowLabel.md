---
uid: TTableColumnDefinition.TotalsRowLabel
description: TTableColumnDefinition.TotalsRowLabel
---

# TTableColumnDefinition\.TotalsRowLabel Property

A String to show in the totals row cell for this column\.
This is ignored unless [TotalsRowFunction](TotalsRowFunction.md) is none\.
Additionally, FlexCel will ignore this value when adding a table with totals and read the formula from the cell itself\.
If the table doesn't have a total row, then this value will be used\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String TotalsRowLabel { get; }</code></pre>

## See also

* [TTableColumnDefinition](../TTableColumnDefinition/index.md)

