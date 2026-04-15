---
uid: XlsFile.SetObjectText
description: XlsFile.SetObjectText
---

# XlsFile\.SetObjectText Method

## Overloads

* [XlsFile\.SetObjectText\(Int32, String, String\)](#xlsfilesetobjecttextint32-string-string)
* [XlsFile\.SetObjectText\(Int32, String, TRichString\)](#xlsfilesetobjecttextint32-string-trichstring)
* [XlsFile\.SetObjectText\(Int32, String, TDrawingRichString\)](#xlsfilesetobjecttextint32-string-tdrawingrichstring)

# XlsFile\.SetObjectText\(Int32, String, String\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.
This version of the method will only modify the text of the object, and preserve the existing formatting in the object if there was one\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectText(Int32 objectIndex, String objectPath, String text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|String|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectText\(Int32, String, TRichString\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.
This version of the method will only modify the rich string properties of the object text, and preserve those things not available in a TRichString like wordArt effects\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectText(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetObjectText\(Int32, String, TDrawingRichString\)
Sets the text for an autoshape\. If the object does not accept text, this method will do nothing\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetObjectText(Int32 objectIndex, String objectPath, <a href="../../FlexCel.Core/TDrawingRichString/index.md">TDrawingRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)<br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TDrawingRichString](../../FlexCel.Core/TDrawingRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [XlsFile](../XlsFile/index.md)

