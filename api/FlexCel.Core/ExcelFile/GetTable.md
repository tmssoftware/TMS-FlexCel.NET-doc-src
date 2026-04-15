---
uid: ExcelFile.GetTable
description: ExcelFile.GetTable
---

# ExcelFile\.GetTable Method

## Overloads

* [ExcelFile\.GetTable\(String\)](#excelfilegettablestring)
* [ExcelFile\.GetTable\(Int32\)](#excelfilegettableint32)
* [ExcelFile\.GetTable\(String, Boolean\)](#excelfilegettablestring-boolean)

# ExcelFile\.GetTable\(String\)
Returns the definition for a table in the file\. Note that this method will return any table in the file, not only in the active sheet, as table names are unique in the whole workbook\.
You can find which sheet the table is in with [GetTableSheet](GetTableSheet.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TTableDefinition/index.md">TTableDefinition</a> GetTable(String tableName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name of the table\.|


## Returns

Null if the table doesn't exist, or the table definition otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetTable\(Int32\)
Returns the table definition for the table at position tableIndex, for the active sheet\. \(1 based\)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TTableDefinition/index.md">TTableDefinition</a> GetTable(Int32 tableIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableIndex**|Int32|Position of the table in the active sheet\. \(1\-based\)|


## Returns

The table definition\. If tableIndex is out of range, then it will throw an Exception\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetTable\(String, Boolean\)
Returns the definition for a table in the file\. Note that this method will return any table in the file, not only in the active sheet, as table names are unique in the whole workbook\.
You can find which sheet the table is in with [GetTableSheet](GetTableSheet.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TTableDefinition/index.md">TTableDefinition</a> GetTable(String tableName, Boolean ignoreFormulas)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name of the table\.|
||**ignoreFormulas**|Boolean|If true, this method won't return the formulas for the totals and the column\.<br />This parameter allows to get the table a little faster, when you are not interested in the formulas\.|


## Returns

Null if the table doesn't exist, or the table definition otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

