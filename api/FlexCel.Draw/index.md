---
uid: FlexCel.Draw
description: FlexCel.Draw
---

# FlexCel.Draw Namespace

This namespace encapsulates native drawing routines for each platform FlexCel supports, in a cross platform way\.

## Classes

|Name|Description|
|---|---|
|[FloydSteinbergDither](FloydSteinbergDither/index.md)|Converts a true color image to black and white using  Floyd\-Steinberg dithering\.<br />Needs UNMANAGED permissions in order to process the bits of the image\.<br />|
|[GdipBitmapConstructor](GdipBitmapConstructor/index.md)|A utility class to create bitmaps and wrap the error in a FlexCelException\. Internal use\.<br />|
|[OctreeQuantizer](OctreeQuantizer/index.md)|Reduce the number of colors of an image\. This class needs UNMANAGED permissions in order to be able to modify the bits in the image\.<br />|
|[Quantizer](Quantizer/index.md)|A generic implementation for any Color Quantizer\.<br />|
|[TGdipUIFont](TGdipUIFont/index.md)|Represents a font used for drawing in a pdf/gdi\+/wpf/winrt canvas\.<br />|
|[TGdipUIGraphics](TGdipUIGraphics/index.md)|An implementation of a GDI\+ Graphics\.<br />|
|[TGdipUIHatchBrush](TGdipUIHatchBrush/index.md)|A GDI\+ Hatch brush\.<br />|
|[TGdipUIImage](TGdipUIImage/index.md)|Encapsulation of a System\.&#8203;Drawing\.&#8203;Image\.&#8203;<br />|
|[TGdipUIImage&#8203;Attributes](TGdipUIImageAttributes/index.md)|Class encapsulating GDI\+ image attributes\.<br />|
|[TGdipUILinear&#8203;Gradient&#8203;Brush](TGdipUILinearGradientBrush/index.md)|A class encapsulating a GDI\+ linear gradient\.<br />|
|[TGdipUIMulti&#8203;Page&#8203;Parameters](TGdipUIMultiPageParameters/index.md)|Parameters for GDI\+|
|[TGdipUIPathGradient&#8203;Brush](TGdipUIPathGradientBrush/index.md)|Class encapsulating a GDI\+ Path gradient\.<br />|
|[TGdipUIPen](TGdipUIPen/index.md)|Encapsulation of a GDI\+ pen|
|[TGdipUISolidBrush](TGdipUISolidBrush/index.md)|Encapsulates a native solid brush\.<br />|
|[TGdipUITextureBrush](TGdipUITextureBrush/index.md)|An encapsulation of a GDI\+ TextureBrush\.<br />|


## Interfaces

|Name|Description|
|---|---|
|[IGdipUIBrush](IGdipUIBrush/index.md)|Allows to get the handle of the actual GDI\+ brush for all the different brushes\.<br />|


