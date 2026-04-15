---
uid: TLinqDataTable_T_.GetDetail
description: TLinqDataTable<T>.GetDetail
---

# TLinqDataTable\<T>\.GetDetail Method

Override this method if the table has linked tables that you can use for master detail relationships instead of normal relationships\. This is the case for example in Entity Framework\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../VirtualDataTable/index.md">VirtualDataTable</a> GetDetail(String dataTableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> dataTable)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**dataTableName**|String|Name of the detail dataset we are looking for\.|
||**dataTable**|[VirtualDataTable](../VirtualDataTable/index.md)|Detail dataset that we are looking for\.|


## Returns

The dataset if it is a detail dataset, null otherwise\.

## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

