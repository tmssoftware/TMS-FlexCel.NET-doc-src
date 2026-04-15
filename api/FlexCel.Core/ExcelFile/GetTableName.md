---
uid: ExcelFile.GetTableName
description: ExcelFile.GetTableName
---

# ExcelFile\.GetTableName Method

If there is a table in the cell at \(row, col\) then this method will return the name of the table\. If not it will return an empty string\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetTableName(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where to find the table \(1 based\)|
||**row**|Int32|Row, 1 based\.|
||**col**|Int32|Column, 1 based\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

