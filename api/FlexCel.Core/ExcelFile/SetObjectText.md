---
uid: ExcelFile.SetObjectText
description: ExcelFile.SetObjectText
---

# ExcelFile\.SetObjectText Method

## Overloads

* [ExcelFile\.SetObjectText\(Int32, String, String\)](#excelfilesetobjecttextint32-string-string)
* [ExcelFile\.SetObjectText\(Int32, String, TRichString\)](#excelfilesetobjecttextint32-string-trichstring)
* [ExcelFile\.SetObjectText\(Int32, String, TDrawingRichString\)](#excelfilesetobjecttextint32-string-tdrawingrichstring)

# ExcelFile\.SetObjectText\(Int32, String, String\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.
This version of the method will only modify the text of the object, and preserve the existing formatting in the object if there was one\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, String text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|String|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetObjectText\(Int32, String, TRichString\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.
This version of the method will only modify the rich string properties of the object text, and preserve those things not available in a TRichString like wordArt effects\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, <a href="../TRichString/index.md">TRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TRichString](../TRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetObjectText\(Int32, String, TDrawingRichString\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, <a href="../TDrawingRichString/index.md">TDrawingRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TDrawingRichString](../TDrawingRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

