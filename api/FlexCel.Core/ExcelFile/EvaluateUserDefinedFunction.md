---
uid: ExcelFile.EvaluateUserDefinedFunction
description: ExcelFile.EvaluateUserDefinedFunction
---

# ExcelFile\.EvaluateUserDefinedFunction Method

Evaluates a custom function you have added earlier with [AddUserDefinedFunction](AddUserDefinedFunction.md)\. You will not normally need to call this method, but it could be used for testing\.
If the function has not been added with [AddUserDefinedFunction](AddUserDefinedFunction.md), this method will return [TFlxFormulaErrorValue.ErrName](../TFlxFormulaErrorValue.md)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Object EvaluateUserDefinedFunction(String functionName, <a href="../TUdfEventArgs/index.md">TUdfEventArgs</a> arguments, Object[] parameters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**functionName**|String|Function you want to evaluate\.|
||**arguments**|[TUdfEventArgs](../TUdfEventArgs/index.md)|Extra arguments you can use to evaluate the formula\.|
||**parameters**|Object\[\]|Parameters for the formula\.|


## Returns

The result of evaluating the formula\. It might be a string, a double, a boolean, a TFlxFormulaError or an Array\.

## See also

* [ExcelFile](../ExcelFile/index.md)

