---
uid: TTableDefinition.ColumnFromId
description: TTableDefinition.ColumnFromId
---

# TTableDefinition\.ColumnFromId Method

Returns the column definition for an id, or returns a column with Id = \-1 and name empty if the id doesn't exist\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TTableColumnDefinition/index.md">TTableColumnDefinition</a> ColumnFromId(Int32 aId, <a href="../ExcelFile/index.md">ExcelFile</a> xls, Int32 tableSheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aId**|Int32|Id for the column\.|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file where the table is\. you can set it to null to retrieve the actual value stored in the column\.<br />If not null, this method will try to get the actual name in the cell and return that as the column name\.|
||**tableSheet**|Int32|Sheet where the table is\.\(1 based\)|


## See also

* [TTableDefinition](../TTableDefinition/index.md)

