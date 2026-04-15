---
uid: TLinqDataTable_T_.GetColumnName
description: TLinqDataTable<T>.GetColumnName
---

# TLinqDataTable\<T>\.GetColumnName Method

Returns the column name for a column identifier\. This method is the reverse of [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override String GetColumnName(Int32 columnIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnIndex**|Int32|Column index returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## Returns

The name of the column at columnIndex\. If the columnIndex is not valid it should throw an Exception, since this method will only be called for columnIndexes returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)

## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

