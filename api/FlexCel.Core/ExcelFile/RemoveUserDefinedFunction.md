---
uid: ExcelFile.RemoveUserDefinedFunction
description: ExcelFile.RemoveUserDefinedFunction
---

# ExcelFile\.RemoveUserDefinedFunction Method

Removes a single function from the FlexCel recalculation engine\. If the function doesn't exist, this  method will return false\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean RemoveUserDefinedFunction(<a href="../TUserDefinedFunctionScope.md">TUserDefinedFunctionScope</a> scope, String functionName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**scope**|[TUserDefined&#8203;Function&#8203;Scope](../TUserDefinedFunctionScope.md)||
||**functionName**|String|Name of the function\. Case insensitive\.|


## Returns

True if the function existed and was removed, false if it didn't exist\.

## See also

* [ExcelFile](../ExcelFile/index.md)

