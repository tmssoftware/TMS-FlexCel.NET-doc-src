---
uid: ExcelFile.AddImage
description: ExcelFile.AddImage
---

# ExcelFile\.AddImage Method

## Overloads

* [ExcelFile\.AddImage\(TUIImage, TImageProperties\)](#excelfileaddimagetuiimage-timageproperties)
* [ExcelFile\.AddImage\(Byte\[\], TImageProperties\)](#excelfileaddimagebyte-timageproperties)
* [ExcelFile\.AddImage\(Stream, TImageProperties\)](#excelfileaddimagestream-timageproperties)
* [ExcelFile\.AddImage\(String, TImageProperties\)](#excelfileaddimagestring-timageproperties)
* [ExcelFile\.AddImage\(Byte\[\], TXlsImgType, TImageProperties\)](#excelfileaddimagebyte-txlsimgtype-timageproperties)
* [ExcelFile\.AddImage\(Stream, TXlsImgType, TImageProperties\)](#excelfileaddimagestream-txlsimgtype-timageproperties)
* [ExcelFile\.AddImage\(Int32, Int32, TUIImage\)](#excelfileaddimageint32-int32-tuiimage)

# ExcelFile\.AddImage\(TUIImage, TImageProperties\)
Adds a new image to the active sheet\. If you don't have the image already created, prefer  using [AddImage\(Stream, TImageProperties\)](AddImage.md#excelfileaddimagestream-timageproperties), as it is faster\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Remarks

Saving a WMF or EMF Image is not currently supported by the \.NET framework\.
If you pass a MetaFile to this method, it will be saved as png\.
For inserting a REAL wmf into excel use [AddImage\(Stream, TImageProperties\)](AddImage.md#excelfileaddimagestream-timageproperties)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(<a href="../TUIImage/index.md">TUIImage</a> img, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**img**|[TUIImage](../TUIImage/index.md)|Image to insert\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Image size/position|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(Byte\[\], TImageProperties\)
Adds an image to the active sheet\. It will try to automatically guess/convert the image type of the data to the better fit\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(Byte[] data, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|Image data\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Image Properties\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(Stream, TImageProperties\)
Adds an image to the active sheet\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(Stream aStream, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream containing the image data\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Placement and other properties of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(String, TImageProperties\)
Adds an image to the active sheet\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(String fileName, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|Name of the file in disk containing the image data\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Placement and other properties of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(Byte\[\], TXlsImgType, TImageProperties\)
Adds an image to the active sheet\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void AddImage(Byte[] data, <a href="../TXlsImgType.md">TXlsImgType</a> imageType, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|byte array with the image data\.|
||**imageType**|[TXlsImgType](../TXlsImgType.md)|Type of image you are inserting \(bmp, jpg, etc\)\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Placement and other properties of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(Stream, TXlsImgType, TImageProperties\)
Adds an image to the active sheet\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(Stream aStream, <a href="../TXlsImgType.md">TXlsImgType</a> imageType, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream containing the image data\.|
||**imageType**|[TXlsImgType](../TXlsImgType.md)|Type of image you are inserting \(bmp, jpg, etc\)\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Placement and other properties of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddImage\(Int32, Int32, TUIImage\)
Adds a new image to the active sheet\. If you don't have the image already created, prefer  using [AddImage\(Stream, TImageProperties\)](AddImage.md#excelfileaddimagestream-timageproperties), as it is faster\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [AddImageAlternate](AddImageAlternate.md)

## Remarks

Saving a WMF or EMF Image is not currently supported by the \.NET framework\.
If you pass a MetaFile to this method, it will be saved as png\.
For inserting a REAL wmf into excel use [AddImage\(Stream, TImageProperties\)](AddImage.md#excelfileaddimagestream-timageproperties)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AddImage(Int32 row, Int32 col, <a href="../TUIImage/index.md">TUIImage</a> img)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|
||**img**|[TUIImage](../TUIImage/index.md)|Image to insert\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

