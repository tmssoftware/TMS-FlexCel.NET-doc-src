---
uid: TLinqDataTableState_T_.SimpleFilter
description: TLinqDataTableState<T>.SimpleFilter
---

# TLinqDataTableState\<T>\.SimpleFilter Method

This method is called by [GetFilterAction](GetFilterAction.md) when the rowFilter doesn't start with "@"\.
It will do a simple parse of the rowFilter string, allowing "AND" "OR" "\(\)" and equality comparisons\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public Func&lt;IQueryable, IQueryable&gt; SimpleFilter(String rowFilter)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**rowFilter**|String||


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

