---
uid: ExcelFile.GetColCount
description: ExcelFile.GetColCount
---

# ExcelFile\.GetColCount Method

## Overloads

* [ExcelFile\.GetColCount\(Int32\)](#excelfilegetcolcountint32)
* [ExcelFile\.GetColCount\(Int32, Boolean\)](#excelfilegetcolcountint32-boolean)

# ExcelFile\.GetColCount\(Int32\)
Number of columns actually used on a given sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 GetColCount(Int32 sheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index where you want to find the columns \(1 based\)|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetColCount\(Int32, Boolean\)
Number of columns actually used on a given sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetColCount(Int32 sheet, Boolean includeFormattedColumns)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index where you want to find the columns \(1 based\)|
||**includeFormattedColumns**|Boolean|If true \(the default\) formatted columns \(for example a column you selected and painted yellow\) will be included in the count, even if it doesn't have data\.<br />|


## See also

* [ExcelFile](../ExcelFile/index.md)

