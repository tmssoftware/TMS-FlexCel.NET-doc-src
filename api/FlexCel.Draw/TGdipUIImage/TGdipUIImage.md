---
uid: TGdipUIImage.TGdipUIImage
description: TGdipUIImage.TGdipUIImage
---

# TGdipUIImage\.TGdipUIImage Constructor

## Overloads

* [TGdipUIImage\.TGdipUIImage\(Stream\)](#tgdipuiimagetgdipuiimagestream)
* [TGdipUIImage\.TGdipUIImage\(Image, Boolean\)](#tgdipuiimagetgdipuiimageimage-boolean)

# TGdipUIImage\.TGdipUIImage\(Stream\)
Creates a new UIImage from a stream\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public TGdipUIImage(Stream aStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream||


## See also

* [TGdipUIImage](../TGdipUIImage/index.md)

# TGdipUIImage\.TGdipUIImage\(Image, Boolean\)
Creates a new UIImage which encapsulates an existing GDI\+ Image\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public TGdipUIImage(Image aImage, Boolean aNeedsDispose)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aImage**|Image|GDI\+ image which will define this image\.|
||**aNeedsDispose**|Boolean|If true, this class will own the GDI\+ image, and dispose it when you dispose the class\. If false, the GDI\+ image will not be disposed when disposing this class\.<br />|


## See also

* [TGdipUIImage](../TGdipUIImage/index.md)

