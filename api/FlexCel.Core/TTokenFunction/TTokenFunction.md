---
uid: TTokenFunction.TTokenFunction
description: TTokenFunction.TTokenFunction
---

# TTokenFunction\.TTokenFunction Constructor

## Overloads

* [TTokenFunction\.TTokenFunction\(String, Int32\)](#ttokenfunctionttokenfunctionstring-int32)
* [TTokenFunction\.TTokenFunction\(String, Int32, Boolean\)](#ttokenfunctionttokenfunctionstring-int32-boolean)

# TTokenFunction\.TTokenFunction\(String, Int32\)
Creates a new function token for internal \(not user\-defined\) functions\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TTokenFunction(String aFunctionName, Int32 aArgumentCount)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFunctionName**|String|Name of the function\.|
||**aArgumentCount**|Int32|Number of arguments for this function\. Note that if the function has a fixed number of arguments, this parameter is ignored\.|


## See also

* [TTokenFunction](../TTokenFunction/index.md)

# TTokenFunction\.TTokenFunction\(String, Int32, Boolean\)
Creates a new function token\. It can be an internal or a user\-defined function\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TTokenFunction(String aFunctionName, Int32 aArgumentCount, Boolean aIsUserDefined)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFunctionName**|String|Name of the function\.|
||**aArgumentCount**|Int32|Number of arguments for this function\. Note that if the function has a fixed number of arguments, this parameter is ignored\.|
||**aIsUserDefined**|Boolean|If true, the function is used defined, not built\-in in Excel\. Note that some built\-in functions from Excel 2003 like EOMonth, while available in Excel, are implemented as user\-defined functions \(they were available in ToolPacks like the Analysis ToolPack\)\.|


## See also

* [TTokenFunction](../TTokenFunction/index.md)

