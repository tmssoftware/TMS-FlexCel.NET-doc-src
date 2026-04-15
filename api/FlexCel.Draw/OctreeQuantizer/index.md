---
uid: OctreeQuantizer
description: OctreeQuantizer
---

# OctreeQuantizer Class

Reduce the number of colors of an image\. This class needs UNMANAGED permissions in order to be able to modify the bits in the image\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class OctreeQuantizer: <a href="../Quantizer/index.md">Quantizer</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[OctreeQuantizer](OctreeQuantizer.md)|Constructs the octree quantizer\.<br />|


## Methods

|Name|Description|
|---|---|
|[ConvertTo256Colors](ConvertTo256Colors.md)|**Overloaded<br />**  [ConvertTo256Colors\(Image, Bitmap\)](ConvertTo256Colors.md#octreequantizerconvertto256colorsimage-bitmap)<br />  [ConvertTo256Colors\(Image\)](ConvertTo256Colors.md#octreequantizerconvertto256colorsimage)<br />|
|[GetPalette](GetPalette.md)|Retrieve the palette for the quantized image|
|[InitialQuantizePixel](InitialQuantizePixel.md)|Process the pixel in the first pass of the algorithm|
|[QuantizePixel](QuantizePixel.md)|Override this to process the pixel in the second pass of the algorithm|


