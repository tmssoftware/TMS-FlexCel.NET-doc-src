---
uid: VirtualDataTableState.Eof
description: VirtualDataTableState.Eof
---

# VirtualDataTableState\.Eof Method

This method returns if we have reached the last record in the table\. The default implementation just sees if [Position](Position.md) = [RowCount](RowCount.md)\. If RowCount is slow and you have a  faster way to know if you are at the end, override this method\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public virtual Boolean Eof()</code></pre>

## See also

* [VirtualDataTableState](../VirtualDataTableState/index.md)

