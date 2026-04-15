---
uid: TGdipUIPathGradientBrush
description: TGdipUIPathGradientBrush
---

# TGdipUIPathGradientBrush Class

Class encapsulating a GDI\+ Path gradient\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUIPathGradientBrush: <a href="../../FlexCel.Core/TUIPathGradientBrush/index.md">TUIPathGradientBrush</a>, <a href="../IGdipUIBrush/index.md">IGdipUIBrush</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUIPathGradient&#8203;Brush](TGdipUIPathGradientBrush.md)|Creates a new UIPathGradientBrush which encapsulates an existing GDI\+ PathGradientBrush\. Note that if you are encapsulating a brush from Brushes\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the brush when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|
|[InvertBlend](InvertBlend.md)|Inverts the colors of the gradient\.<br />|


## Properties

|Name|Description|
|---|---|
|[CenterColor](CenterColor.md)|Color for the center of the gradient\.<br />|
|[CenterPoint](CenterPoint.md)|Center of the gradient\.<br />|
|[Handle](Handle.md)|Brush encapsulated by this instance\.<br />|
|[InterpolationColors](InterpolationColors.md)|Colors that define the gradient\.<br />|
|[IsRectangular](IsRectangular.md)|If true, this gradient is rectangular, else it is radial\.<br />|
|[Rectangle](Rectangle.md)|Rectangle that defines the gradient\.<br />|
|[SurroundColor](SurroundColor.md)|Colors on the ouside of the path\.<br />|
|[TransformElements](TransformElements.md)|Transform matrix\.<br />|


