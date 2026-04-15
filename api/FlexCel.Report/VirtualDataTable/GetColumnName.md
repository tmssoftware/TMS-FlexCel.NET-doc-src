---
uid: VirtualDataTable.GetColumnName
description: VirtualDataTable.GetColumnName
---

# VirtualDataTable\.GetColumnName Method

Returns the column name for a column identifier\. This method is the reverse of [GetColumn](GetColumn.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetColumnName(Int32 columnIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnIndex**|Int32|Column index returned by [GetColumn](GetColumn.md)|


## Returns

The name of the column at columnIndex\. If the columnIndex is not valid it should throw an Exception, since this method will only be called for columnIndexes returned by [GetColumn](GetColumn.md)

## See also

* [VirtualDataTable](../VirtualDataTable/index.md)

