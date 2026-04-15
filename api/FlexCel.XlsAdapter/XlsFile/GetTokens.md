---
uid: XlsFile.GetTokens
description: XlsFile.GetTokens
---

# XlsFile\.GetTokens Method

Returns the tokens for a formula in text form\. See [ExcelFile.GetFormulaTokens\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetFormulaTokens.md#excelfilegetformulatokensint32-int32) for more information\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TTokenList/index.md">TTokenList</a> GetTokens(Int32 sheet, String formula)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where the formula is\. This is used to know if the A1 in the formula "=A1" refers to Sheet1\!A1 or Sheet2\!A1\.<br />This value is 1 based, and you can pass [ExcelFile.ActiveSheet](../../FlexCel.Core/ExcelFile/ActiveSheet.md) if the formula is in the active sheet\.|
||**formula**|String|Formula we want to convert into tokens\. Must start with an "=" sign\.|


## See also

* [XlsFile](../XlsFile/index.md)

