---
uid: TUserDefinedFunction.TUserDefinedFunction
description: TUserDefinedFunction.TUserDefinedFunction
---

# TUserDefinedFunction\.TUserDefinedFunction Constructor

## Overloads

* [TUserDefinedFunction\.TUserDefinedFunction\(String\)](#tuserdefinedfunctiontuserdefinedfunctionstring)
* [TUserDefinedFunction\.TUserDefinedFunction\(String, String\)](#tuserdefinedfunctiontuserdefinedfunctionstring-string)

# TUserDefinedFunction\.TUserDefinedFunction\(String\)
Initializes the name of the user defined function\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TUserDefinedFunction(String aName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aName**|String|Name to be used in the user defined function\. This is the same name that should be in the xls file\.|


## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

# TUserDefinedFunction\.TUserDefinedFunction\(String, String\)
Initializes the name of the user defined function, with a special name for older Excel versions\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TUserDefinedFunction(String aName, String aInternalName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aName**|String|Name to be used in the user defined function\. This is the same name that should be in the xls file\.|
||**aInternalName**|String|Name that will be used when saving xls \(biff8\) files\. Some functions are saved by Excel 2010 as \.xlfn\_Name when saving xls \(not xlsx\)\. This is the name that should be saved in the xls file, not the real name of the function\.|


## See also

* [TUserDefinedFunction](../TUserDefinedFunction/index.md)

