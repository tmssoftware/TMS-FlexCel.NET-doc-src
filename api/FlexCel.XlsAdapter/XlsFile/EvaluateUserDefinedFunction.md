---
uid: XlsFile.EvaluateUserDefinedFunction
description: XlsFile.EvaluateUserDefinedFunction
---

# XlsFile\.EvaluateUserDefinedFunction Method

Evaluates a custom function you have added earlier with [ExcelFile.AddUserDefinedFunction](../../FlexCel.Core/ExcelFile/AddUserDefinedFunction.md)\. You will not normally need to call this method, but it could be used for testing\.
If the function has not been added with [ExcelFile.AddUserDefinedFunction](../../FlexCel.Core/ExcelFile/AddUserDefinedFunction.md), this method will return [TFlxFormulaErrorValue.ErrName](../../FlexCel.Core/TFlxFormulaErrorValue.md)\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Object EvaluateUserDefinedFunction(String functionName, <a href="../../FlexCel.Core/TUdfEventArgs/index.md">TUdfEventArgs</a> arguments, Object[] parameters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**functionName**|String|Function you want to evaluate\.|
||**arguments**|[TUdfEventArgs](../../FlexCel.Core/TUdfEventArgs/index.md)|Extra arguments you can use to evaluate the formula\.|
||**parameters**|Object\[\]|Parameters for the formula\.|


## Returns

The result of evaluating the formula\. It might be a string, a double, a boolean, a TFlxFormulaError or an Array\.

## See also

* [XlsFile](../XlsFile/index.md)

