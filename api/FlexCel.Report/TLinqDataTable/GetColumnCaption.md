---
uid: TLinqDataTable_T_.GetColumnCaption
description: TLinqDataTable<T>.GetColumnCaption
---

# TLinqDataTable\<T>\.GetColumnCaption Method

Returns the column caption for a column identifier\. This method is used on generic dataset to write the header column\.
For most uses, [VirtualDataTable.GetColumnName](../VirtualDataTable/GetColumnName.md) will be used\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override String GetColumnCaption(Int32 columnIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnIndex**|Int32|Column index returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## Returns

The name of the column at columnIndex\. If the columnIndex is not valid it should throw an Exception, since this method will only be called for columnIndexes returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)

## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

