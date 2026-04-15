---
uid: VirtualDataTable.GetFullDataSetColumn
description: VirtualDataTable.GetFullDataSetColumn
---

# VirtualDataTable\.GetFullDataSetColumn Method

Maps a normal column to a Full Dataset column, in case you aren't outputting the same fields for full datasets as the fields available for a report\. If you are outputting all the fields, then this returns Column\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public virtual Int32 GetFullDataSetColumn(Int32 Column, Int32 ColumnMapIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Column**|Int32|Column we want to map\.|
||**ColumnMapIndex**|Int32|An id that you can use to map the column\. This value will be the one returned by [GetFullDataSetMapId](GetFullDataSetMapId.md)|


## See also

* [VirtualDataTable](../VirtualDataTable/index.md)

