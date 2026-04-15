---
uid: XlsxChart.DeleteObject
description: XlsxChart.DeleteObject
---

# XlsxChart\.DeleteObject Method

## Overloads

* [XlsxChart\.DeleteObject\(Int32\)](#xlsxchartdeleteobjectint32)
* [XlsxChart\.DeleteObject\(Int32, String\)](#xlsxchartdeleteobjectint32-string)

# XlsxChart\.DeleteObject\(Int32\)
Deletes the graphic object at objectIndex\. Use it with care, there are some graphics objects you **don't** want to remove \(like comment boxes when you don't delete the associated comment\.\)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteObject(Int32 objectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

# XlsxChart\.DeleteObject\(Int32, String\)
Deletes the graphic object at objectIndex\. Use it with care, there are some graphics objects you **don't** want to remove \(like comment boxes when you don't delete the associated comment\.\)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteObject(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelChart.GetObjectProperties](../../FlexCel.Core/ExcelChart/GetObjectProperties.md)<br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## See also

* [XlsxChart](../XlsxChart/index.md)

