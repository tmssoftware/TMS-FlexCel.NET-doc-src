---
uid: XlsFile.SetFormulaTokens
description: XlsFile.SetFormulaTokens
---

# XlsFile\.SetFormulaTokens Method

Sets a cell with the formula specified by its tokens\. Normally you will get the tokens by modifying the result  of [ExcelFile.GetFormulaTokens\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetFormulaTokens.md#excelfilegetformulatokensint32-int32)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetFormulaTokens(Int32 sheet, Int32 row, Int32 col, <a href="../../FlexCel.Core/TTokenList/index.md">TTokenList</a> tokens)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet of the cell with the formula\. \(1 based\)|
||**row**|Int32|Row of the cell with the formula\. \(1 based\)|
||**col**|Int32|Column of the cell with the formula\. \(1 based\)|
||**tokens**|[TTokenList](../../FlexCel.Core/TTokenList/index.md)|A collection of tokens which define the formula\.|


## See also

* [XlsFile](../XlsFile/index.md)

