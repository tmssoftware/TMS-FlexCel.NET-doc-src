---
uid: ILinqDataTableState.GetDetail_Q_
description: ILinqDataTableState.GetDetail<Q>
---

# ILinqDataTableState\.GetDetail\<Q> Method

Returns a detail table\. This is used in master\-detail relationships to get the nested table for the detail band\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract IEnumerable&lt;Q&gt; GetDetail&lt;Q&gt;(<a href="../TLinqDataTable/index.md">TLinqDataTable</a>&lt;Q&gt; Detail, out Boolean IsEmptyList)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Detail**|[TLinqDataTable](../TLinqDataTable/index.md)\<Q>|Detail data table calling this method\.|
|out|**IsEmptyList**|Boolean|Return true if the enumerator has 0 records\.|


## Type Parameters

|Type Parameter|Description|
|---|---|
|**Q**||


## See also

* [ILinqDataTableState](../ILinqDataTableState/index.md)

