---
uid: XlsFile.IsDefinedFunction
description: XlsFile.IsDefinedFunction
---

# XlsFile\.IsDefinedFunction Method

Returns true if the Custom formula function has been added to the FlexCel recalculating engine\.
Note that internal functions are not returned by this method, but user defined functions pre\-defined in FlexCel will be\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean IsDefinedFunction(String functionName, out <a href="../../FlexCel.Core/TUserDefinedFunctionLocation.md">TUserDefinedFunctionLocation</a> location)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**functionName**|String|Name of the function\. Case insensitive\.|
|out|**location**|[TUserDefined&#8203;Function&#8203;Location](../../FlexCel.Core/TUserDefinedFunctionLocation.md)|Returns if the function is defined as an internal or external function\.|


## Returns

True if the name has been added, false if not\.

## See also

* [XlsFile](../XlsFile/index.md)

