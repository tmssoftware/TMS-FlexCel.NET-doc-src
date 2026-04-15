---
uid: XlsFile.GetCheckboxLinkedCell
description: XlsFile.GetCheckboxLinkedCell
---

# XlsFile\.GetCheckboxLinkedCell Method

> [!Important]
> **This Method is obsolete.**
> 
> Use GetObjectLinkedCell instead\.


**OBSOLETE**: Use [ExcelFile.GetObjectLinkedCell](../../FlexCel.Core/ExcelFile/GetObjectLinkedCell.md) instead\.


Returns the cell that is linked to the checkbox\. If the object isn't a checkbox or it isn't linked, this method will return null\. Note that when you change the value in the cell linked to this checkbox, the value of the checkbox will change\.

The sheet returned in the TCellAddress might be null, in which case the reference is to a cell in the same sheet, or it might contain another sheet name\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> GetCheckboxLinkedCell(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## Returns

The cell address this checkbox is linked to, or null if it isn't linked\.

## See also

* [XlsFile](../XlsFile/index.md)

