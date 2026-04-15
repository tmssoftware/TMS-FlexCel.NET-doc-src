---
uid: TUIPathGradientBrush
description: TUIPathGradientBrush
---

# TUIPathGradientBrush Class

A platform\-independent Path gradient implementation\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUIPathGradientBrush: <a href="../TUIBrush/index.md">TUIBrush</a></code></pre>

## Methods

|Name|Description|
|---|---|
|[InvertBlend](InvertBlend.md)|Inverts the colors of the gradient\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIBrush from a given System\.&#8203;Drawing\.&#8203;Brush\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.&#8203;Drawing\.&#8203;Brush will be disposed when you dispose this class\.**|


## Properties

|Name|Description|
|---|---|
|[CenterColor](CenterColor.md)|Color for the center of the gradient\.<br />|
|[CenterPoint](CenterPoint.md)|Center of the gradient\.<br />|
|[InterpolationColors](InterpolationColors.md)|Colors that define the gradient\.<br />|
|[IsRectangular](IsRectangular.md)|If true, this gradient is rectangular, else it is radial\.<br />|
|[Rectangle](Rectangle.md)|Rectangle that defines the gradient\.<br />|
|[SurroundColor](SurroundColor.md)|Colors on the ouside of the path\.<br />|
|[TransformElements](TransformElements.md)|Transform matrix\.<br />|


