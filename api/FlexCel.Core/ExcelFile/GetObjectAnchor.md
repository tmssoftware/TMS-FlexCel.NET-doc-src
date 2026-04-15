---
uid: ExcelFile.GetObjectAnchor
description: ExcelFile.GetObjectAnchor
---

# ExcelFile\.GetObjectAnchor Method

## Overloads

* [ExcelFile\.GetObjectAnchor\(Int32\)](#excelfilegetobjectanchorint32)
* [ExcelFile\.GetObjectAnchor\(Int32, String\)](#excelfilegetobjectanchorint32-string)

# ExcelFile\.GetObjectAnchor\(Int32\)
Returns the placement of the object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TClientAnchor/index.md">TClientAnchor</a> GetObjectAnchor(Int32 objectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|


## Returns

Coordinates of the object\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetObjectAnchor\(Int32, String\)
Returns the placement of the object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TClientAnchor/index.md">TClientAnchor</a> GetObjectAnchor(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"\.<br />You might also use the name of the object as objectpath, like GetObjectAnchor\(\-1, "@myobjectname"\);|


## Returns

Coordinates of the object\.

## See also

* [ExcelFile](../ExcelFile/index.md)

