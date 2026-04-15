---
uid: TXlsCellRange.CalcTopCell
description: TXlsCellRange.CalcTopCell
---

# TXlsCellRange\.CalcTopCell Method

Returns the minimum top and left coordinates for an array of ranges\. If for example you have C7 and D5, this method will return C5

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TCellAddress/index.md">TCellAddress</a> CalcTopCell(<a href="../TXlsCellRange/index.md">TXlsCellRange</a>[] ranges, Boolean ResultBase1)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ranges**|[TXlsCellRange](../TXlsCellRange/index.md)\[\]|An array of ranges, 1 based\.|
||**ResultBase1**|Boolean|If true, the address will be in base 1 \(1, 1 is the top cell\)\. If false, \(0, 0\) will be the top cell for the returned address\.|


## See also

* [TXlsCellRange](../TXlsCellRange/index.md)

