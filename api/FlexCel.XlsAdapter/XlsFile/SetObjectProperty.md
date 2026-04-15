---
uid: XlsFile.SetObjectProperty
description: XlsFile.SetObjectProperty
---

# XlsFile\.SetObjectProperty Method

## Overloads

* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Int64\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-int64)
* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Double\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-double)
* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Boolean\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-boolean)
* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, String\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-string)
* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, TDrawingHyperlink\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-tdrawinghyperlink)
* [XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Int32, Boolean\)](#xlsfilesetobjectpropertyint32-string-tshapeoption-int32-boolean)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Int64\)
Sets a LONG property for an autoshape\. Verify the property expects a LONG\.
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, Int64 value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\.|
||**value**|Int64|Value you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Double\)
Sets a DOUBLE \(Encoded as 16\.16\) property for an autoshape\. Verify the property expects a DOUBLE\.
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, Double value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\.|
||**value**|Double|Value you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Boolean\)
Sets a BOOLEAN property for an autoshape\. Verify the property expects a BOOLEAN\.
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, Boolean value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\.|
||**value**|Boolean|Value you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, String\)
Sets a STRING property for an autoshape\. Verify the property expects a STRING\.
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\. \(like SetObjectText\)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, String text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\.|
||**text**|String|Text you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, TDrawingHyperlink\)
Sets an Hyperlink property for an autoshape\. Verify the property expects a Hyperlink, currently only [TShapeOption.pihlShape](../../FlexCel.Core/TShapeOption.md) expects hyperlinks\.
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, <a href="../../FlexCel.Core/TDrawingHyperlink/index.md">TDrawingHyperlink</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\. For hyperlinks it should be [TShapeOption.pihlShape](../../FlexCel.Core/TShapeOption.md)|
||**value**|[TDrawingHyperlink](../../FlexCel.Core/TDrawingHyperlink/index.md)|Value you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectProperty\(Int32, String, TShapeOption, Int32, Boolean\)
Sets a BOOLEAN property for an autoshape\. Verify the property expects a BOOLEAN\.

**This is an advanced method, you probably want to use [ExcelFile.SetObjectProperty\(Int32, String, TShapeOption, Boolean\)](../../FlexCel.Core/ExcelFile/SetObjectProperty.md#excelfilesetobjectpropertyint32-string-tshapeoption-boolean) instead\.**
This is an advanced method and should be used with care\. For normal use, you should use one of the standard methods\.
Note that boolean properties are all stored in the same byte of the last property in the set\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectProperty(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TShapeOption.md">TShapeOption</a> shapeProperty, Int32 positionInSet, Boolean value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperty**|[TShapeOption](../../FlexCel.Core/TShapeOption.md)|Property you want to change\. MAKE SURE it is the LAST property in the set\.|
||**positionInSet**|Int32|Boolean properties are grouped so all properties on one set are in only one value\. So, the last bool property on the set is the first bit, and so on\. ONLY THE LAST PROPERTY ON THE SET IS PRESENT\.|
||**value**|Boolean|Value you want to use\.|


## See also

* [XlsFile](../XlsFile/index.md)

