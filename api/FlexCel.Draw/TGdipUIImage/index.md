---
uid: TGdipUIImage
description: TGdipUIImage
---

# TGdipUIImage Class

Encapsulation of a System\.Drawing\.Image\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUIImage: <a href="../../FlexCel.Core/TUIImage/index.md">TUIImage</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUIImage](TGdipUIImage.md)|**Overloaded<br />**  [TGdipUIImage\(Stream\)](TGdipUIImage.md#tgdipuiimagetgdipuiimagestream)<br />  [TGdipUIImage\(Image, Boolean\)](TGdipUIImage.md#tgdipuiimagetgdipuiimageimage-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[AdjustImage](AdjustImage.md)|Adjust brightness and contrast of an image\.<br />|
|[Clone](Clone.md)|Returns a deep copy of the image\.<br />|
|[ColorImage](ColorImage.md)|Colors an image\.<br />|
|[ConvertTo256Colors](ConvertTo256Colors.md)|Converts the image to 256 indexed colors\.<br />|
|[ConvertToBiLevel](ConvertToBiLevel.md)|Converts the image to blackandwhite, but just setting the colors to white/black, not by ussing diffussion like floyd steinberg\.<br />|
|[ConvertToBWDither](ConvertToBWDither.md)|Converts the image to Black and White, using Floyd steinberg dithering\. Original image must be a bitmap\.<br />|
|[ConvertToGrayscale](ConvertToGrayscale.md)|Converts the image to shades of gray\.<br />|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|
|[MakeImageGray](MakeImageGray.md)|Converts an image to grayscale\.<br />|
|[MakeTransparent](MakeTransparent.md)|Makes an image transparent\.<br />|
|[RasterizeWMF](RasterizeWMF.md)|Converts a vectorial metafile int a bitmap\.<br />|
|[RasterMetafile](RasterMetafile.md)|Converts a vectorial metafile to a bitmap\.<br />|
|[Save](Save.md)|Saves the image to a stream, in the specified format\.<br />|
|[SaveStart](SaveStart.md)|Starts saving a multi page image\.<br />|


## Properties

|Name|Description|
|---|---|
|[Handle](Handle.md)|Returns the image encapsulated by this object\.<br />|
|[Height](Height.md)|Height of the image in device\-dependent pixels\.<br />|
|[HeightInPoints](HeightInPoints.md)|Height of the image in Points \(1/72 of an inch\)|
|[Is8bitGrayscale](Is8bitGrayscale.md)|Returns true if the image has 256 shades of gray\.<br />|
|[IsMetafile](IsMetafile.md)|Returns true if the file is a WMF or EMF file\.<br />|
|[RawFormat](RawFormat.md)|Format of the image\.<br />|
|[Width](Width.md)|Width of the image in device\-dependent pixels\.<br />|
|[WidthInPoints](WidthInPoints.md)|Width of the image in Points \(1/72 of an inch\)|


