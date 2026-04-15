---
uid: ExcelFile.GetObjectProperties
description: ExcelFile.GetObjectProperties
---

# ExcelFile\.GetObjectProperties Method

## Overloads

* [ExcelFile\.GetObjectProperties\(Int32, Boolean\)](#excelfilegetobjectpropertiesint32-boolean)
* [ExcelFile\.GetObjectProperties\(Int32, String, Boolean\)](#excelfilegetobjectpropertiesint32-string-boolean)

# ExcelFile\.GetObjectProperties\(Int32, Boolean\)
Returns information on an object and all of its children\. If the shape doesn't exist, this method returns null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TShapeProperties/index.md">TShapeProperties</a> GetObjectProperties(Int32 objectIndex, Boolean getShapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**getShapeOptions**|Boolean|When true, shape options will be retrieved\. As this can be a slow operation, only specify true when you really need those options\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetObjectProperties\(Int32, String, Boolean\)
Returns information on an object and all of its children\. If the shape doesn't exist, this method returns null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TShapeProperties/index.md">TShapeProperties</a> GetObjectProperties(Int32 objectIndex, String objectPath, Boolean getShapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"\.<br />You might also use the name of the object as objectpath by writing "@" at the start of the name, like in GetObjectProperties\(\-1, "@myobjectname", true\);|
||**getShapeOptions**|Boolean|When true, shape options will be retrieved\. As this can be a slow operation, only specify true when you really need those options\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

