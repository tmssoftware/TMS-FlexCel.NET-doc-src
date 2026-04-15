---
uid: XlsFile.SetTable
description: XlsFile.SetTable
---

# XlsFile\.SetTable Method

Changes an existing table\. The table to change is given by the table name in aTable\.
Note that this method won't change the name of the table\. To do so, you need to call [ExcelFile.RenameTable](../../FlexCel.Core/ExcelFile/RenameTable.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetTable(<a href="../../FlexCel.Core/TTableDefinition/index.md">TTableDefinition</a> aTable)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTable**|[TTableDefinition](../../FlexCel.Core/TTableDefinition/index.md)|Table to modify\.|


## See also

* [XlsFile](../XlsFile/index.md)

