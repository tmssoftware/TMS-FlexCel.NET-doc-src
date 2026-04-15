---
uid: TLinqDataTableState_T_.GetValue
description: TLinqDataTableState<T>.GetValue
---

# TLinqDataTableState\<T>\.GetValue Method

## Overloads

* [TLinqDataTableState\<T>\.GetValue\(Int32\)](#tlinqdatatablestatetgetvalueint32)
* [TLinqDataTableState\<T>\.GetValue\(Int32, Int32\)](#tlinqdatatablestatetgetvalueint32-int32)

# TLinqDataTableState\<T>\.GetValue\(Int32\)
Returns the value for row [VirtualDataTableState.Position](../VirtualDataTableState/Position.md), at the column "column"

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override Object GetValue(Int32 column)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**column**|Int32|Column identifier returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

# TLinqDataTableState\<T>\.GetValue\(Int32, Int32\)
Returns the value for row "row", at the column "column"\. You need to overload this method only if you want to support DBValue tag\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override Object GetValue(Int32 row, Int32 column)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row identifier \(0 based\)|
||**column**|Int32|Column identifier returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

