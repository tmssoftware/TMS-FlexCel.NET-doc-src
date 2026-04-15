---
uid: TLinqDataTableState_T_.GetDetail_Q_
description: TLinqDataTableState<T>.GetDetail<Q>
---

# TLinqDataTableState\<T>\.GetDetail\<Q> Method

Returns a detail table\. This is used in master\-detail relationships to get the nested table for the detail band\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public IEnumerable&lt;Q&gt; GetDetail&lt;Q&gt;(<a href="../TLinqDataTable/index.md">TLinqDataTable</a>&lt;Q&gt; Detail, out Boolean IsEmptyList)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Detail**|[TLinqDataTable](../TLinqDataTable/index.md)\<Q>|Detail data table calling this method\.|
|out|**IsEmptyList**|Boolean|Return true if the enumerator has 0 records\.|


## Type Parameters

|Type Parameter|Description|
|---|---|
|**Q**|Type of the parameter\.|


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

