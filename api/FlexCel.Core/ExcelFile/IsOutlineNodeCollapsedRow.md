---
uid: ExcelFile.IsOutlineNodeCollapsedRow
description: ExcelFile.IsOutlineNodeCollapsedRow
---

# ExcelFile\.IsOutlineNodeCollapsedRow Method

Returns true when the row is an outline node \(it has a "\+" at the left\) and it is closed \(all children are hidden\)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean IsOutlineNodeCollapsedRow(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row to test \(1 based\)|


## Returns

True if the row contains a node and it is collapsed, false otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

