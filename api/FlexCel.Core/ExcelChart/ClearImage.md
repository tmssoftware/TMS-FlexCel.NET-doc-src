---
uid: ExcelChart.ClearImage
description: ExcelChart.ClearImage
---

# ExcelChart\.ClearImage Method

## Overloads

* [ExcelChart\.ClearImage\(Int32\)](#excelchartclearimageint32)
* [ExcelChart\.ClearImage\(Int32, Boolean, String\)](#excelchartclearimageint32-boolean-string)

# ExcelChart\.ClearImage\(Int32\)
Clears the image at position imageIndex, leaving an empty white box\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void ClearImage(Int32 imageIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image to clear\. \(1 based\)|


## See also

* [ExcelChart](../ExcelChart/index.md)

# ExcelChart\.ClearImage\(Int32, Boolean, String\)
Clears the image at position imageIndex, leaving an empty white box\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void ClearImage(Int32 imageIndex, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image to clear\. \(1 based\)|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## See also

* [ExcelChart](../ExcelChart/index.md)

