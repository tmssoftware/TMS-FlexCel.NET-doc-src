---
uid: TGdipUITextureBrush
description: TGdipUITextureBrush
---

# TGdipUITextureBrush Class

An encapsulation of a GDI\+ TextureBrush\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUITextureBrush: <a href="../../FlexCel.Core/TUITextureBrush/index.md">TUITextureBrush</a>, <a href="../IGdipUIBrush/index.md">IGdipUIBrush</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUITextureBrush](TGdipUITextureBrush.md)|Creates a new UITextureBrush which encapsulates an existing GDI\+ TextureBrush\. Note that if you are encapsulating a brush from Brushes\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the brush when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|


## Properties

|Name|Description|
|---|---|
|[Handle](Handle.md)|System\.&#8203;Graphics\.&#8203;Brush encapsulated by this instance\.<br />|
|[Image](Image.md)|Image used to paint the brush\.<br />|
|[TransformElements](TransformElements.md)|Transform matrix\.<br />|


