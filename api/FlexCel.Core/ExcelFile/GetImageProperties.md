---
uid: ExcelFile.GetImageProperties
description: ExcelFile.GetImageProperties
---

# ExcelFile\.GetImageProperties Method

## Overloads

* [ExcelFile\.GetImageProperties\(Int32\)](#excelfilegetimagepropertiesint32)
* [ExcelFile\.GetImageProperties\(Int32, Boolean, String\)](#excelfilegetimagepropertiesint32-boolean-string)

# ExcelFile\.GetImageProperties\(Int32\)
Returns image position and size\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TImageProperties/index.md">TImageProperties</a> GetImageProperties(Int32 imageIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image \(1 based\)|


## Returns

Image position and size\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetImageProperties\(Int32, Boolean, String\)
Returns image position and size\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TImageProperties/index.md">TImageProperties</a> GetImageProperties(Int32 imageIndex, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image \(1 based\)|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling [ObjectIndexToImageIndex](ObjectIndexToImageIndex.md) which is a slow method, by setting this parameter to true\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## Returns

Image position and size\.

## See also

* [ExcelFile](../ExcelFile/index.md)

