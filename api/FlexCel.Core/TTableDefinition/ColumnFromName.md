---
uid: TTableDefinition.ColumnFromName
description: TTableDefinition.ColumnFromName
---

# TTableDefinition\.ColumnFromName Method

Returns the column definition for a given column name\. If tableXls is null, then this method will return the stored column name\. If not null and the table has headers, this method will try to get the column name from the cell value of the table headers in the Excel file\.

If the column name doesn't exist, this method will return  a TTableColumnDefinition\(null, \-1\);

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TTableColumnDefinition/index.md">TTableColumnDefinition</a> ColumnFromName(String columnName, <a href="../ExcelFile/index.md">ExcelFile</a> tableXls, Int32 tableSheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnName**|String|Column name which we want to find\.|
||**tableXls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile which contains the table\. It can be null, and in this case the stored value of the header will be used\. If not null, we will read the actual cell value in the file for the header, and return that\.|
||**tableSheet**|Int32|Sheet where the table is inside tableXls \(1 based\)\.|


## See also

* [TTableDefinition](../TTableDefinition/index.md)

