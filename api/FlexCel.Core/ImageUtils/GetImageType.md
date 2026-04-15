---
uid: ImageUtils.GetImageType
description: ImageUtils.GetImageType
---

# ImageUtils\.GetImageType Method

## Overloads

* [ImageUtils\.GetImageType\(Byte\[\]\)](#imageutilsgetimagetypebyte)
* [ImageUtils\.GetImageType\(Stream\)](#imageutilsgetimagetypestream)
* [ImageUtils\.GetImageType\(Byte\[\], Int32\)](#imageutilsgetimagetypebyte-int32)

# ImageUtils\.GetImageType\(Byte\[\]\)
Returns the image type for a byte array\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TXlsImgType.md">TXlsImgType</a> GetImageType(Byte[] data)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|Array with the image\.|


## Returns

Image type

## See also

* [ImageUtils](../ImageUtils/index.md)

# ImageUtils\.GetImageType\(Stream\)
Returns the image type for a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TXlsImgType.md">TXlsImgType</a> GetImageType(Stream st)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**st**|Stream|A stream\.|


## Returns

The image type\.

## See also

* [ImageUtils](../ImageUtils/index.md)

# ImageUtils\.GetImageType\(Byte\[\], Int32\)
Returns the image type for a byte array\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TXlsImgType.md">TXlsImgType</a> GetImageType(Byte[] data, Int32 position)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|Array with the image\.|
||**position**|Int32|Position on data where the image begins\.|


## Returns

Image type

## See also

* [ImageUtils](../ImageUtils/index.md)

