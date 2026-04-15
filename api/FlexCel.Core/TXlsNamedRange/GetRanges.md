---
uid: TXlsNamedRange.GetRanges
description: TXlsNamedRange.GetRanges
---

# TXlsNamedRange\.GetRanges Method

## Overloads

* [TXlsNamedRange\.GetRanges\(ExcelFile\)](#txlsnamedrangegetrangesexcelfile)
* [TXlsNamedRange\.GetRanges\(ExcelFile, Int32\)](#txlsnamedrangegetrangesexcelfile-int32)

# TXlsNamedRange\.GetRanges\(ExcelFile\)
Returns a list of ranges and cells included in this name\. This can be used to parse for example the PRINT\_TITLES range, which might be something like "1:1,A:A"\. \("," is the union operator in Excel formulas\)\.This method would return an array with the ranges 1:1 and A:A\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TXlsCellRange/index.md">TXlsCellRange</a>[] GetRanges(<a href="../ExcelFile/index.md">ExcelFile</a> Workbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Workbook**|[ExcelFile](../ExcelFile/index.md)|File which contains this range\.|


## See also

* [TXlsNamedRange](../TXlsNamedRange/index.md)

# TXlsNamedRange\.GetRanges\(ExcelFile, Int32\)
Returns a list of ranges and cells included in this name\. This can be used to parse for example the PRINT\_TITLES range, which might be something like "1:1,A:A"\. \("," is the union operator in Excel formulas\)\.This method would return an array with the ranges 1:1 and A:A\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TXlsCellRange/index.md">TXlsCellRange</a>[] GetRanges(<a href="../ExcelFile/index.md">ExcelFile</a> Workbook, Int32 targetSheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Workbook**|[ExcelFile](../ExcelFile/index.md)|File which contains this range\.|
||**targetSheet**|Int32|Sheet to target \(1\-based\)\.<br />If any of the ranges does not refer to targetSheet, this method will return null\.<br />To ignore targetSheet and return all ranges, set targetSheet to 0 or to a negative value\.|


## See also

* [TXlsNamedRange](../TXlsNamedRange/index.md)

