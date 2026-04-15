---
uid: ExcelFile.GetObjectMacro
description: ExcelFile.GetObjectMacro
---

# ExcelFile\.GetObjectMacro Method

Returns the macro associated with an object, or null if there is no macro associated\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetObjectMacro(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)|
||**objectPath**|String|Index to the child object you want to change the property\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## Returns

The macro associated with the object, or null if there isn't any macro associated\.

## See also

* [ExcelFile](../ExcelFile/index.md)

