---
uid: TUserDefinedFunction.TryGetArray
description: TUserDefinedFunction.TryGetArray
---

# TUserDefinedFunction\.TryGetArray Method

Tries to retrieve an array from a parameter, and return it if it can be converted or an error if not\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Boolean TryGetArray(<a href="../ExcelFile/index.md">ExcelFile</a> xls, Object param, out Object[, ] ResultValue, out <a href="../TFlxFormulaErrorValue.md">TFlxFormulaErrorValue</a> ResultError)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile used to read the parameter when it is a cell reference\.|
||**param**|Object|One of the parameters passed to [Evaluate](Evaluate.md)|
|out|**ResultValue**|Object\[, \]|Value of the parameter as an array\. If TryGetArray returns false, this value is undefined\.|
|out|**ResultError**|[TFlxFormulaError&#8203;Value](../TFlxFormulaErrorValue.md)|Value of the error when converting the parameter\. If TryGetArray returns true \(there was no error\), this value is undefined\.|


## Returns

True if the parameter can be converted to an array, false if there was an error\.

## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

