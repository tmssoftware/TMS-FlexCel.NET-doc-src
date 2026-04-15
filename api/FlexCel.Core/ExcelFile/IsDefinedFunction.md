---
uid: ExcelFile.IsDefinedFunction
description: ExcelFile.IsDefinedFunction
---

# ExcelFile\.IsDefinedFunction Method

## Overloads

* [ExcelFile\.IsDefinedFunction\(String\)](#excelfileisdefinedfunctionstring)
* [ExcelFile\.IsDefinedFunction\(String, TUserDefinedFunctionLocation\)](#excelfileisdefinedfunctionstring-tuserdefinedfunctionlocation)

# ExcelFile\.IsDefinedFunction\(String\)
Returns true if the Custom formula function has been added to the FlexCel recalculating engine\.
Note that internal functions are not returned by this method, but user defined functions pre\-defined in FlexCel will be\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean IsDefinedFunction(String functionName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**functionName**|String|Name of the function\. Case insensitive\.|


## Returns

True if the name has been added, false if not\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.IsDefinedFunction\(String, TUserDefinedFunctionLocation\)
Returns true if the Custom formula function has been added to the FlexCel recalculating engine\.
Note that internal functions are not returned by this method, but user defined functions pre\-defined in FlexCel will be\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean IsDefinedFunction(String functionName, out <a href="../TUserDefinedFunctionLocation.md">TUserDefinedFunctionLocation</a> location)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**functionName**|String|Name of the function\. Case insensitive\.|
|out|**location**|[TUserDefined&#8203;Function&#8203;Location](../TUserDefinedFunctionLocation.md)|Returns if the function is defined as an internal or external function\.|


## Returns

True if the name has been added, false if not\.

## See also

* [ExcelFile](../ExcelFile/index.md)

