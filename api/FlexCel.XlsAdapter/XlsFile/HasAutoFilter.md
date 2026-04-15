---
uid: XlsFile.HasAutoFilter
description: XlsFile.HasAutoFilter
---

# XlsFile\.HasAutoFilter Method

## Overloads

* [XlsFile\.HasAutoFilter](#xlsfilehasautofilter)
* [XlsFile\.HasAutoFilter\(Int32, Int32\)](#xlsfilehasautofilterint32-int32)

# XlsFile\.HasAutoFilter
Returns true if the active sheet has any AutoFilter defined\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean HasAutoFilter()</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.HasAutoFilter\(Int32, Int32\)
Returns true if a cell has an AutoFilter\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean HasAutoFilter(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row of the cell we want to find out\. \(1 based\)|
||**col**|Int32|Column of the cell we want to find out\. \(1 based\)|


## Returns

True if the cell has an AutoFilter, false otherwise\.

## See also

* [XlsFile](../XlsFile/index.md)

