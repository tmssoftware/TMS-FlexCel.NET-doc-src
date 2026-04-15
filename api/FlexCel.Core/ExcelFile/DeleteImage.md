---
uid: ExcelFile.DeleteImage
description: ExcelFile.DeleteImage
---

# ExcelFile\.DeleteImage Method

## Overloads

* [ExcelFile\.DeleteImage\(Int32\)](#excelfiledeleteimageint32)
* [ExcelFile\.DeleteImage\(Int32, Boolean, String\)](#excelfiledeleteimageint32-boolean-string)

# ExcelFile\.DeleteImage\(Int32\)
Deletes the image at position imageIndex\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void DeleteImage(Int32 imageIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image to delete\. \(1 based\)|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.DeleteImage\(Int32, Boolean, String\)
Deletes the image at position imageIndex\. Note that if the image is grouped, this will remove the full group\.
To remove a particular image inside a group, use [DeleteObject\(Int32, String\)](DeleteObject.md#excelfiledeleteobjectint32-string)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteImage(Int32 imageIndex, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image to delete\. \(1 based\)|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling [ObjectIndexToImageIndex](ObjectIndexToImageIndex.md) which is a slow method, by setting this parameter to true\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## See also

* [ExcelFile](../ExcelFile/index.md)

