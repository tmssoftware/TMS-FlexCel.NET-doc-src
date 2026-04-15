---
uid: TGdipUISolidBrush
description: TGdipUISolidBrush
---

# TGdipUISolidBrush Class

Encapsulates a native solid brush\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUISolidBrush: <a href="../../FlexCel.Core/TUISolidBrush/index.md">TUISolidBrush</a>, <a href="../IGdipUIBrush/index.md">IGdipUIBrush</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUISolidBrush](TGdipUISolidBrush.md)|Creates a new UISolidBrush which encapsulates an existing GDI\+ SolidBrush\. Note that if you are encapsulating a brush from Brushes\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the brush when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|


## Properties

|Name|Description|
|---|---|
|[Color](Color.md)|Returns the color of the brush\.<br />|
|[Handle](Handle.md)|System\.&#8203;Drawing\.&#8203;Brush encapsulated by this object\.<br />|


