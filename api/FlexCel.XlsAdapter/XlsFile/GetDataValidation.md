---
uid: XlsFile.GetDataValidation
description: XlsFile.GetDataValidation
---

# XlsFile\.GetDataValidation Method

Returns the validation information for a specific cell\. If the cell has no Data Validation associated, this method returns null\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TDataValidationInfo/index.md">TDataValidationInfo</a> GetDataValidation(Int32 row, Int32 col, out <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> dvRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row of the cell \(1 based\)|
||**col**|Int32|Column of the cell \(1 based\)|
|out|**dvRange**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)|Range of cells where the data validation is applied\.|


## Returns

The data validation for a cell, or null if the cell has no Data Validation associated\.

## See also

* [XlsFile](../XlsFile/index.md)

