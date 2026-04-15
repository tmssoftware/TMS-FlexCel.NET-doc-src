---
uid: VirtualDataTable.GetColumnCaption
description: VirtualDataTable.GetColumnCaption
---

# VirtualDataTable\.GetColumnCaption Method

Returns the column caption for a column identifier\. This method is used on generic dataset to write the header column\.
For most uses, [GetColumnName](GetColumnName.md) will be used\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetColumnCaption(Int32 columnIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnIndex**|Int32|Column index returned by [GetColumn](GetColumn.md)|


## Returns

The name of the column at columnIndex\. If the columnIndex is not valid it should throw an Exception, since this method will only be called for columnIndexes returned by [GetColumn](GetColumn.md)

## See also

* [VirtualDataTable](../VirtualDataTable/index.md)

