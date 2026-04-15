---
uid: XlsFile.SetObjectInputRange
description: XlsFile.SetObjectInputRange
---

# XlsFile\.SetObjectInputRange Method

Sets the input range for a ListBox or a ComboBox\. When applied to other objects, this method does nothing\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectInputRange(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TCellAddressRange/index.md">TCellAddressRange</a> inputRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**inputRange**|[TCellAddressRange](../../FlexCel.Core/TCellAddressRange/index.md)|Input range for the object\.|


## See also

* [XlsFile](../XlsFile/index.md)

