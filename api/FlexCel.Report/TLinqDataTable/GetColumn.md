---
uid: TLinqDataTable_T_.GetColumn
description: TLinqDataTable<T>.GetColumn
---

# TLinqDataTable\<T>\.GetColumn Method

Returns a column identifier that you can later use on [VirtualDataTableState.GetValue\(Int32\)](../VirtualDataTableState/GetValue.md#virtualdatatablestategetvalueint32)\.
Return \-1 if the column does not exist, and make sure this search is case insensitive\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetColumn(String columnName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnName**|String|Name of the column to search\.|


## Returns

Column identifier if found, \-1 if not found\.

## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

