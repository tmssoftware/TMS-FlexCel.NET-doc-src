---
uid: VirtualDataTable.VirtualDataTable
description: VirtualDataTable.VirtualDataTable
---

# VirtualDataTable\.VirtualDataTable Constructor

Creates a new virtual datatable instance and assigns a name to it\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">protected VirtualDataTable(String aTableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> aCreatedBy)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTableName**|String|Name for the virtual data table\. Note that this name is \*not\* used anywhere in FlexCel code, except to report errors\.<br />The Table names that are used on reports are the ones in [VirtualDataTableState](../VirtualDataTableState/index.md)|
||**aCreatedBy**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that created this table \(via a filter, distinct, etc\), or null if this table wasn't created from another VirtualDataTable\.|


## See also

* [VirtualDataTable](../VirtualDataTable/index.md)

