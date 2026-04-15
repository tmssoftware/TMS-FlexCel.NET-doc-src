---
uid: TUserDefinedFunction.TryGetDoubleList
description: TUserDefinedFunction.TryGetDoubleList
---

# TUserDefinedFunction\.TryGetDoubleList Method

Tries to retrieve a list of double arguments from the parameters, starting at parameter startParam\.
Use this method for functions that accept a range of numeric values as an entry\. \(for example =Sum\(a1:a10\)\)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean TryGetDoubleList(<a href="../ExcelFile/index.md">ExcelFile</a> Xls, Object[] parameters, Int32 startParam, Int32 endParam, <a href="../IUserDefinedFunctionAggregator/index.md">IUserDefinedFunctionAggregator</a> agg, out <a href="../TFlxFormulaErrorValue.md">TFlxFormulaErrorValue</a> Err)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile used to read the parameter when it is a cell reference\.|
||**parameters**|Object\[\]|The parameters passed to the function\.|
||**startParam**|Int32|First parameter we want to evaluate\.|
||**endParam**|Int32|Last parameter we want to evaluate\. If \< 0, it will evaluate all parameters from startParam to parameters\.Length|
||**agg**|[IUserDefined&#8203;Function&#8203;Aggregator](../IUserDefinedFunctionAggregator/index.md)|A class descending from TUserDefinedFunctionAggregator that will process the values for every entry in the range\.|
|out|**Err**|[TFlxFormulaError&#8203;Value](../TFlxFormulaErrorValue.md)|Value of the error when converting the parameter\. If TryGetDouble returns true \(there was no error\), this value is undefined\.|


## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

