---
uid: XlsFile.SetObjectSpinProperties
description: XlsFile.SetObjectSpinProperties
---

# XlsFile\.SetObjectSpinProperties Method

Sets the spin properties of an object\. You should apply this only to scrollbars and spinners\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectSpinProperties(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TSpinProperties/index.md">TSpinProperties</a> spinProps)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**spinProps**|[TSpinProperties](../../FlexCel.Core/TSpinProperties/index.md)|Properties of the spinner\.|


## See also

* [XlsFile](../XlsFile/index.md)

