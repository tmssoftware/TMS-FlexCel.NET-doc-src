---
uid: TUserDefinedFunction.TryGetString
description: TUserDefinedFunction.TryGetString
---

# TUserDefinedFunction\.TryGetString Method

Tries to retrieve a string from a parameter, and return it if it can be converted or an error if not\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Boolean TryGetString(<a href="../ExcelFile/index.md">ExcelFile</a> xls, Object param, out String ResultValue, out <a href="../TFlxFormulaErrorValue.md">TFlxFormulaErrorValue</a> ResultError)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile used to read the parameter when it is a cell reference\.|
||**param**|Object|One of the parameters passed to [Evaluate](Evaluate.md)|
|out|**ResultValue**|String|Value of the parameter as string\. If TryGetString returns false, this value is undefined\.|
|out|**ResultError**|[TFlxFormulaError&#8203;Value](../TFlxFormulaErrorValue.md)|Value of the error when converting the parameter\. If TryGetString returns true \(there was no error\), this value is undefined\.|


## Returns

True if the parameter can be converted to a string, false if there was an error\.

## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

