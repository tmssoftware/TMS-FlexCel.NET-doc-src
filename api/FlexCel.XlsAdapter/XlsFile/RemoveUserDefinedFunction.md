---
uid: XlsFile.RemoveUserDefinedFunction
description: XlsFile.RemoveUserDefinedFunction
---

# XlsFile\.RemoveUserDefinedFunction Method

Removes a single function from the FlexCel recalculation engine\. If the function doesn't exist, this  method will return false\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean RemoveUserDefinedFunction(<a href="../../FlexCel.Core/TUserDefinedFunctionScope.md">TUserDefinedFunctionScope</a> scope, String functionName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**scope**|[TUserDefined&#8203;Function&#8203;Scope](../../FlexCel.Core/TUserDefinedFunctionScope.md)||
||**functionName**|String|Name of the function\. Case insensitive\.|


## Returns

True if the function existed and was removed, false if it didn't exist\.

## See also

* [XlsFile](../XlsFile/index.md)

