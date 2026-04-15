---
uid: XlsFile.GetObjectLinkedCell
description: XlsFile.GetObjectLinkedCell
---

# XlsFile\.GetObjectLinkedCell Method

Returns the cell that is linked to the object\. If the object isn't an object that can be linked or it isn't linked, this method will return null\.
Note that when you change the value in the cell linked to this object,  the value of the object will change\.

The sheet returned in the TCellAddress might be null, in which case the reference is to a cell in the same sheet, or it might contain another sheet name\.

Also note that this applies to form objects\. To get the link of a shape like a circle or rectangle, use [ExcelFile.GetShapeLinkedCell](../../FlexCel.Core/ExcelFile/GetShapeLinkedCell.md) instead\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> GetObjectLinkedCell(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## Returns

The cell address this object is linked to, or null if it isn't linked\.

## See also

* [XlsFile](../XlsFile/index.md)

