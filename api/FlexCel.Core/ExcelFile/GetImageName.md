---
uid: ExcelFile.GetImageName
description: ExcelFile.GetImageName
---

# ExcelFile\.GetImageName Method

## Overloads

* [ExcelFile\.GetImageName\(Int32\)](#excelfilegetimagenameint32)
* [ExcelFile\.GetImageName\(Int32, Boolean, String\)](#excelfilegetimagenameint32-boolean-string)

# ExcelFile\.GetImageName\(Int32\)
Returns the image name at position imageIndex\.


## Remarks

Normally image names are automatically assigned by Excel, and are on the form "picture1", "picture2", etc\. But you can name an image on Excel by selecting and then typing its name on the name combo box\. \(the combobox at the upper left corner on Excel\)\. After that, you can use its name to identify it here\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String GetImageName(Int32 imageIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image \(1 based\)|


## Returns

Image name\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetImageName\(Int32, Boolean, String\)
Returns the image name at position imageIndex\.


## Remarks

Normally image names are automatically assigned by Excel, and are on the form "picture1", "picture2", etc\. But you can name an image on Excel by selecting and then typing its name on the name combo box\. \(the combobox at the upper left corner on Excel\)\. After that, you can use its name to identify it here\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetImageName(Int32 imageIndex, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image \(1 based\)|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling [ObjectIndexToImageIndex](ObjectIndexToImageIndex.md) which is a slow method, by setting this parameter to true\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## Returns

Image name\.

## See also

* [ExcelFile](../ExcelFile/index.md)

