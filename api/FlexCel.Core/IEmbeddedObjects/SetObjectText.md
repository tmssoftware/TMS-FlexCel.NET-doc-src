---
uid: IEmbeddedObjects.SetObjectText
description: IEmbeddedObjects.SetObjectText
---

# IEmbeddedObjects\.SetObjectText Method

## Overloads

* [IEmbeddedObjects\.SetObjectText\(Int32, String, String\)](#iembeddedobjectssetobjecttextint32-string-string)
* [IEmbeddedObjects\.SetObjectText\(Int32, String, TRichString\)](#iembeddedobjectssetobjecttextint32-string-trichstring)
* [IEmbeddedObjects\.SetObjectText\(Int32, String, TDrawingRichString\)](#iembeddedobjectssetobjecttextint32-string-tdrawingrichstring)

# IEmbeddedObjects\.SetObjectText\(Int32, String, String\)
Changes the text inside an object of this object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, String text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object, between 1 and [ObjectCount](ObjectCount.md)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties](GetObjectProperties.md)<br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|String|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [IEmbeddedObjects](../IEmbeddedObjects/index.md)

# IEmbeddedObjects\.SetObjectText\(Int32, String, TRichString\)
Changes the text inside an object of this object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, <a href="../TRichString/index.md">TRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object, between 1 and [ObjectCount](ObjectCount.md)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties](GetObjectProperties.md)<br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TRichString](../TRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [IEmbeddedObjects](../IEmbeddedObjects/index.md)

# IEmbeddedObjects\.SetObjectText\(Int32, String, TDrawingRichString\)
Changes the text inside an object of this object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetObjectText(Int32 objectIndex, String objectPath, <a href="../TDrawingRichString/index.md">TDrawingRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object, between 1 and [ObjectCount](ObjectCount.md)|
||**objectPath**|String|Index to the child object you want to change the text\.<br />If it is a simple object, you can use String\.Empty here, if not you need to get the ObjectPath from [GetObjectProperties](GetObjectProperties.md)<br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
||**text**|[TDrawingRichString](../TDrawingRichString/index.md)|Text you want to use\. Use null to delete text from an AutoShape\.|


## See also

* [IEmbeddedObjects](../IEmbeddedObjects/index.md)

