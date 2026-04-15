---
uid: PdfWriter.DrawImage
description: PdfWriter.DrawImage
---

# PdfWriter\.DrawImage Method

## Overloads

* [PdfWriter\.DrawImage\(TUIImage, TUIRectangle, Stream\)](#pdfwriterdrawimagetuiimage-tuirectangle-stream)
* [PdfWriter\.DrawImage\(TUIImage, TUIRectangle, Stream, Int64, Boolean\)](#pdfwriterdrawimagetuiimage-tuirectangle-stream-int64-boolean)

# PdfWriter\.DrawImage\(TUIImage, TUIRectangle, Stream\)
Draws an image on the canvas\. Image can be any type, but all except jpeg will be converted to PNG\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawImage(<a href="../../FlexCel.Core/TUIImage/index.md">TUIImage</a> image, <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> rect, Stream imageData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**image**|[TUIImage](../../FlexCel.Core/TUIImage/index.md)|Image to insert\. If it is not JPEG or PNG, it will be converted to PNG\.|
||**rect**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Rectangle where the image will be\.|
||**imageData**|Stream|Stream with the raw image data\. Not required, might be null\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

# PdfWriter\.DrawImage\(TUIImage, TUIRectangle, Stream, Int64, Boolean\)
Draws an image on the canvas\. Image can be any type, but all except jpeg will be converted to PNG\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void DrawImage(<a href="../../FlexCel.Core/TUIImage/index.md">TUIImage</a> image, <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> rect, Stream imageData, Int64 transparentColor, Boolean defaultToJpg)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**image**|[TUIImage](../../FlexCel.Core/TUIImage/index.md)|Image to insert\. If it is not JPEG or PNG, it will be converted to PNG\.|
||**rect**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Rectangle where the image will be\.|
||**imageData**|Stream|Stream with the raw image data\. Not required, might be null\.|
||**transparentColor**|Int64|Color to make transparent\. To specify no transparent color use [FlxConsts.NoTransparentColor](../../FlexCel.Core/FlxConsts/NoTransparentColor.md)|
||**defaultToJpg**|Boolean|When true and the image is not on a supported format \(or imageData==null\) the image will be converted to JPG\. If false, the image will be converted to PNG\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

