---
uid: TUserDefinedFunction.GetSingleParameter
description: TUserDefinedFunction.GetSingleParameter
---

# TUserDefinedFunction\.GetSingleParameter Method

Returns a single value from a parameter\.
If the parameter is a cell range and the cell range has only one cell, this method will return the value of the cell, else it will return an error\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Object GetSingleParameter(<a href="../ExcelFile/index.md">ExcelFile</a> xls, Object param)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile that will be used to read the value if param is a cell reference\.|
||**param**|Object|One of the parameters passed to [Evaluate](Evaluate.md)|


## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

