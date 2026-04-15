---
uid: VirtualDataTableState.GetValue
description: VirtualDataTableState.GetValue
---

# VirtualDataTableState\.GetValue Method

## Overloads

* [VirtualDataTableState\.GetValue\(Int32\)](#virtualdatatablestategetvalueint32)
* [VirtualDataTableState\.GetValue\(Int32, Int32\)](#virtualdatatablestategetvalueint32-int32)

# VirtualDataTableState\.GetValue\(Int32\)
Returns the value for row [Position](Position.md), at the column "column"

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract Object GetValue(Int32 column)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**column**|Int32|Column identifier returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## See also

* [VirtualDataTableState](../VirtualDataTableState/index.md)

# VirtualDataTableState\.GetValue\(Int32, Int32\)
Returns the value for row "row", at the column "column"\. You need to overload this method only if you want to support DBValue tag\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract Object GetValue(Int32 row, Int32 column)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row identifier \(0 based\)|
||**column**|Int32|Column identifier returned by [VirtualDataTable.GetColumn](../VirtualDataTable/GetColumn.md)|


## See also

* [VirtualDataTableState](../VirtualDataTableState/index.md)

