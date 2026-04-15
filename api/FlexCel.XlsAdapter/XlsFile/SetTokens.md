---
uid: XlsFile.SetTokens
description: XlsFile.SetTokens
---

# XlsFile\.SetTokens Method

This method converts a list of tokens in the corresponding string\. Normally you get the tokens from [ExcelFile.GetTokens](../../FlexCel.Core/ExcelFile/GetTokens.md) or [ExcelFile.GetFormulaTokens\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetFormulaTokens.md#excelfilegetformulatokensint32-int32)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String SetTokens(Int32 sheet, Int32 row, Int32 col, <a href="../../FlexCel.Core/TTokenList/index.md">TTokenList</a> tokens)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where the formula is\. This is used to know if the A1 in the formula "=A1" refers to Sheet1\!A1 or Sheet2\!A1\.<br />This value is 1 based, and you can pass [ExcelFile.ActiveSheet](../../FlexCel.Core/ExcelFile/ActiveSheet.md) if the formula is in the active sheet\.|
||**row**|Int32|Row where the formula is going to be\. \(1 based\)|
||**col**|Int32|Column where the formula is going to be\. \(1 based\)|
||**tokens**|[TTokenList](../../FlexCel.Core/TTokenList/index.md)|A collection of tokens which define the formula\.|


## Returns

A string representing the formula\. Includes the "=" sign at the start\.

## See also

* [XlsFile](../XlsFile/index.md)

