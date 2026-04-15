---
uid: ExcelFile.SetObjectProperties
description: ExcelFile.SetObjectProperties
---

# ExcelFile\.SetObjectProperties Method

Sets all the properties of the shape\. This allows for more complete control than [SetObjectProperty\(Int32, String, TShapeOption, String\)](SetObjectProperty.md#excelfilesetobjectpropertyint32-string-tshapeoption-string) beause it can specify for example a xlsx fill using a theme color, instead of simple RGB fills\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectProperties(Int32 objectIndex, String objectPath, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, Boolean applyAnchor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|All the properties of the object\. You will normally get this value from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean) and then replace the values you want\.|
||**applyAnchor**|Boolean|If true, the anchor of the shape properties will be copied too\. If false, the anchor won't change\.<br />False can be used when you want to copy the properties from one object to another, but keep the positions\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

