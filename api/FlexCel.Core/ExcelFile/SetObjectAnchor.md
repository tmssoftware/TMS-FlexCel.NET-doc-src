---
uid: ExcelFile.SetObjectAnchor
description: ExcelFile.SetObjectAnchor
---

# ExcelFile\.SetObjectAnchor Method

## Overloads

* [ExcelFile\.SetObjectAnchor\(Int32, TClientAnchor\)](#excelfilesetobjectanchorint32-tclientanchor)
* [ExcelFile\.SetObjectAnchor\(Int32, String, TClientAnchor\)](#excelfilesetobjectanchorint32-string-tclientanchor)

# ExcelFile\.SetObjectAnchor\(Int32, TClientAnchor\)
Sets the object placement\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetObjectAnchor(Int32 objectIndex, <a href="../TClientAnchor/index.md">TClientAnchor</a> objectAnchor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Coordinates of the object\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetObjectAnchor\(Int32, String, TClientAnchor\)
Sets the object placement\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectAnchor(Int32 objectIndex, String objectPath, <a href="../TClientAnchor/index.md">TClientAnchor</a> objectAnchor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Object path for the shape if this is a grouped shape\.|
||**objectAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Coordinates of the object\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

