---
uid: ExcelFile.SetImageProperties
description: ExcelFile.SetImageProperties
---

# ExcelFile\.SetImageProperties Method

## Overloads

* [ExcelFile\.SetImageProperties\(Int32, TImageProperties\)](#excelfilesetimagepropertiesint32-timageproperties)
* [ExcelFile\.SetImageProperties\(Int32, TImageProperties, Boolean, String\)](#excelfilesetimagepropertiesint32-timageproperties-boolean-string)

# ExcelFile\.SetImageProperties\(Int32, TImageProperties\)
Sets the image properties of an existing image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetImageProperties(Int32 imageIndex, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image on the sheet array \(1\-based\)|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Image size, placement, etc\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetImageProperties\(Int32, TImageProperties, Boolean, String\)
Sets the image properties of an existing image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetImageProperties(Int32 imageIndex, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image on the sheet array \(1\-based\)|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Image size, placement, etc\.|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling [ObjectIndexToImageIndex](ObjectIndexToImageIndex.md) which is a slow method, by setting this parameter to true\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## See also

* [ExcelFile](../ExcelFile/index.md)

