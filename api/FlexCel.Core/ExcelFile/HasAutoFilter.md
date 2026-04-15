---
uid: ExcelFile.HasAutoFilter
description: ExcelFile.HasAutoFilter
---

# ExcelFile\.HasAutoFilter Method

## Overloads

* [ExcelFile\.HasAutoFilter](#excelfilehasautofilter)
* [ExcelFile\.HasAutoFilter\(Int32, Int32\)](#excelfilehasautofilterint32-int32)

# ExcelFile\.HasAutoFilter
Returns true if the active sheet has any AutoFilter defined\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean HasAutoFilter()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.HasAutoFilter\(Int32, Int32\)
Returns true if a cell has an AutoFilter\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean HasAutoFilter(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row of the cell we want to find out\. \(1 based\)|
||**col**|Int32|Column of the cell we want to find out\. \(1 based\)|


## Returns

True if the cell has an AutoFilter, false otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

