---
uid: XlsFile.SetCheckboxLinkedCell
description: XlsFile.SetCheckboxLinkedCell
---

# XlsFile\.SetCheckboxLinkedCell Method

> [!Important]
> **This Method is obsolete.**
> 
> Use SetObjectLinkedCell instead\.


**OBSOLETE**: Use [ExcelFile.SetObjectLinkedCell](../../FlexCel.Core/ExcelFile/SetObjectLinkedCell.md) instead\.


Links the checkbox to a cell, so when the cell changes the checkbox changes too, and vice\-versa\. To unlink the cell, make linkedCell null\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCheckboxLinkedCell(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the checkbox\. To unlink the checkbox, make this parameter null\.|


## See also

* [XlsFile](../XlsFile/index.md)

