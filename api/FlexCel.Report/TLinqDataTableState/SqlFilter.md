---
uid: TLinqDataTableState_T_.SqlFilter
description: TLinqDataTableState<T>.SqlFilter
---

# TLinqDataTableState\<T>\.SqlFilter Method

This method is called by [GetFilterAction](GetFilterAction.md) when the rowFilter starts with "@"\. When overriding [GetFilterAction](GetFilterAction.md) you might want to call this method if rowfilter starts with "@"\.


This implementation tries to find a "Where\(string\)" method in the data and call it\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public Func&lt;IQueryable, IQueryable&gt; SqlFilter(String rowFilter)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**rowFilter**|String||


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

