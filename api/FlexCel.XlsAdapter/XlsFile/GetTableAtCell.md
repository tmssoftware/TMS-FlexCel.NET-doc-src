---
uid: XlsFile.GetTableAtCell
description: XlsFile.GetTableAtCell
---

# XlsFile\.GetTableAtCell Method

If there is a table in the cell at \(row, col\) then this method will return the table definition\. If not it will return null\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TTableDefinition/index.md">TTableDefinition</a> GetTableAtCell(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where to find the table \(1 based\)|
||**row**|Int32|Row, 1 based\.|
||**col**|Int32|Column, 1 based\.|


## See also

* [XlsFile](../XlsFile/index.md)

