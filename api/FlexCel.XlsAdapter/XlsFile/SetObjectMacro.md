---
uid: XlsFile.SetObjectMacro
description: XlsFile.SetObjectMacro
---

# XlsFile\.SetObjectMacro Method

Associates an object with a macro\. While this will normally be used in buttons, you can associate macros to almost any object\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectMacro(Int32 objectIndex, String objectPath, String macro)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**macro**|String|Macro that will be associated with the object\. Look at ApiMate to know the exact name you have to enter here\.|


## See also

* [XlsFile](../XlsFile/index.md)

