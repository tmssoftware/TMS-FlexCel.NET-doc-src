---
uid: XlsFile.CellMergedNext
description: XlsFile.CellMergedNext
---

# XlsFile\.CellMergedNext Method

Use this method to enumerate all merged cells in a sheet\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> CellMergedNext(ref <a href="../../FlexCel.Core/TCellMergedState/index.md">TCellMergedState</a> state)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
|ref|**state**|[TCellMergedState](../../FlexCel.Core/TCellMergedState/index.md)|This struct holds the current merged cell being enumerated and is used by the method to return the next cell in the enumeration\. To get the first value, create it with TCellMergedState\.Init\(\)|


## Returns

The next merged cell in the sheet\.

## See also

* [XlsFile](../XlsFile/index.md)

