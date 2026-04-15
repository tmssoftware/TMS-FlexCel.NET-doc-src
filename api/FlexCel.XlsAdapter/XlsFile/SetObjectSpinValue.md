---
uid: XlsFile.SetObjectSpinValue
description: XlsFile.SetObjectSpinValue
---

# XlsFile\.SetObjectSpinValue Method

Sets the position in a scrollbar object\. If the object is linked to a cell, the cell will be updated\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectSpinValue(Int32 objectIndex, String objectPath, Int32 value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**value**|Int32|Position for the scrollbar\.|


## See also

* [XlsFile](../XlsFile/index.md)

