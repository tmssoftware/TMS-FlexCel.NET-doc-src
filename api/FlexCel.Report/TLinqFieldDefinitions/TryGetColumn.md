---
uid: TLinqFieldDefinitions_T_.TryGetColumn
description: TLinqFieldDefinitions<T>.TryGetColumn
---

# TLinqFieldDefinitions\<T>\.TryGetColumn Method

Returns the index for a field given its name\. Note that for nested fields, this number might be  bigger than [ColumnCount](ColumnCount.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public Boolean TryGetColumn(String columnName, out Int32 ResultValue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**columnName**|String|Column we are searching for\.|
|out|**ResultValue**|Int32|Index for the column\.|


## Returns

True if the column exists\.

## See also

* [TLinqFieldDefinitions\<T>](../TLinqFieldDefinitions/index.md)

