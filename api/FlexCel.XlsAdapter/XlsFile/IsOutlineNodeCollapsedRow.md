---
uid: XlsFile.IsOutlineNodeCollapsedRow
description: XlsFile.IsOutlineNodeCollapsedRow
---

# XlsFile\.IsOutlineNodeCollapsedRow Method

Returns true when the row is an outline node \(it has a "\+" at the left\) and it is closed \(all children are hidden\)\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean IsOutlineNodeCollapsedRow(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row to test \(1 based\)|


## Returns

True if the row contains a node and it is collapsed, false otherwise\.

## See also

* [XlsFile](../XlsFile/index.md)

