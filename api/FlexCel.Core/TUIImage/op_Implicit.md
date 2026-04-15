---
uid: TUIImage_Implicit_Conversion
description: TUIImage Implicit Conversion
---

# TUIImage Implicit Conversion Operator

## Overloads

* [Implicit conversion from Image to TUIImage](#implicit-conversion-from-image-to-tuiimage)
* [Implicit conversion from TUIImage to Image](#implicit-conversion-from-tuiimage-to-image)

# Implicit conversion from Image to TUIImage
Creates a UIImage from a given System\.Drawing\.Image\. **Important: When you do an implicit conversion, the TUIImage will take ownership of the image, and the original System\.Drawing\.Image will be disposed when you dispose this class\.**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIImage/index.md">TUIImage</a> op_Implicit(Image img)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**img**|Image||


## See also

* [TUIImage](../TUIImage/index.md)

# Implicit conversion from TUIImage to Image
Converts a TUIImage into a System\.Drawing\.Image\. Note that after converting it, this class won't hold a reference to the image anymore, and you have to dispose the converted System\.DrawingImage instead\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Image op_Implicit(<a href="../TUIImage/index.md">TUIImage</a> img)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**img**|[TUIImage](../TUIImage/index.md)||


## See also

* [TUIImage](../TUIImage/index.md)

