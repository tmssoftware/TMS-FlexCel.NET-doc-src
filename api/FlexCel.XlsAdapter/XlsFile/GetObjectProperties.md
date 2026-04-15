---
uid: XlsFile.GetObjectProperties
description: XlsFile.GetObjectProperties
---

# XlsFile\.GetObjectProperties Method

Returns information on an object and all of its children\. If the shape doesn't exist, this method returns null\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> GetObjectProperties(Int32 objectIndex, String objectPath, Boolean getShapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"\.<br />You might also use the name of the object as objectpath by writing "@" at the start of the name, like in GetObjectProperties\(\-1, "@myobjectname", true\);|
||**getShapeOptions**|Boolean|When true, shape options will be retrieved\. As this can be a slow operation, only specify true when you really need those options\.|


## See also

* [XlsFile](../XlsFile/index.md)

