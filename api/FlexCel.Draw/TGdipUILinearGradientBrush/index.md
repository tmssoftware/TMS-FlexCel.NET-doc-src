---
uid: TGdipUILinearGradientBrush
description: TGdipUILinearGradientBrush
---

# TGdipUILinearGradientBrush Class

A class encapsulating a GDI\+ linear gradient\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUILinearGradientBrush: <a href="../../FlexCel.Core/TUILinearGradientBrush/index.md">TUILinearGradientBrush</a>, <a href="../IGdipUIBrush/index.md">IGdipUIBrush</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUILinear&#8203;Gradient&#8203;Brush](TGdipUILinearGradientBrush.md)|Creates a new UILinearGradient&#8203;Brush which encapsulates an existing GDI\+ LinearGradient&#8203;Brush\. Note that if you are encapsulating a brush from Brushes\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the brush when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|
|[InvertBlend](InvertBlend.md)|Inverts the colors of the gradient\.<br />|


## Properties

|Name|Description|
|---|---|
|[Handle](Handle.md)|Brush encapsulated by this instance\.<br />|
|[InterpolationColors](InterpolationColors.md)|Colors that define the gradient\.<br />|
|[Rectangle](Rectangle.md)|Rectangle that defines the gradient\.<br />|
|[TransformElements](TransformElements.md)|Transform matrix\.<br />|


