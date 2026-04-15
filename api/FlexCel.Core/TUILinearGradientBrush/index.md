---
uid: TUILinearGradientBrush
description: TUILinearGradientBrush
---

# TUILinearGradientBrush Class

Represents a platform independent linear gradient\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUILinearGradientBrush: <a href="../TUIBrush/index.md">TUIBrush</a></code></pre>

## Methods

|Name|Description|
|---|---|
|[CalcRotatedCoords](CalcRotatedCoords.md)|Returns the rotated coordinates for the gradient, needed to define in platforms like PDF or OSX\.<br />|
|[CalculateTransform&#8203;Elements](CalculateTransformElements.md)|Calculates the transform elements given a rotation and a rectangle, for platforms that can't calculate it\.<br />|
|[Create](Create.md)|This method will return the appropriate Brush depending in the Graphics framework you are using to render images\.<br />|
|[InvertBlend](InvertBlend.md)|Inverts the colors of the gradient\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIBrush from a given System\.&#8203;Drawing\.&#8203;Brush\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.&#8203;Drawing\.&#8203;Brush will be disposed when you dispose this class\.**|


## Properties

|Name|Description|
|---|---|
|[InterpolationColors](InterpolationColors.md)|Colors that define the gradient\.<br />|
|[Rectangle](Rectangle.md)|Rectangle that defines the gradient\.<br />|
|[TransformElements](TransformElements.md)|Transform matrix\.<br />|


