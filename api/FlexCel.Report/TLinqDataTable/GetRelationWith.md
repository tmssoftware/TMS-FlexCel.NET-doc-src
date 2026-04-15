---
uid: TLinqDataTable_T_.GetRelationWith
description: TLinqDataTable<T>.GetRelationWith
---

# TLinqDataTable\<T>\.GetRelationWith Method

Override this method if the datatable has intrinsic relationships that you want to use\.
For example DataSets have DataRelationships, or Entity Framework tables are related as properties from the  master to the detail\. All those relationships that are not explicitly defined in the report should be returned here\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../TRelation/index.md">TRelation</a> GetRelationWith(<a href="../VirtualDataTable/index.md">VirtualDataTable</a> aDetail)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aDetail**|[VirtualDataTable](../VirtualDataTable/index.md)|Detail table from where we want to get the relationship\.|


## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

