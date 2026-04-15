---
uid: Quantizer
description: Quantizer
---

# Quantizer Class

A generic implementation for any Color Quantizer\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public abstract class Quantizer</code></pre>

## Constructors

|Name|Description|
|---|---|
|[Quantizer](Quantizer.md)|Constructs the quantizer\.<br />|


## Methods

|Name|Description|
|---|---|
|[FirstPass](FirstPass.md)|Execute the first pass through the pixels in the image|
|[GetPalette](GetPalette.md)|Retrieve the palette for the quantized image|
|[InitialQuantizePixel](InitialQuantizePixel.md)|Override this to process the pixel in the first pass of the algorithm|
|[Quantize](Quantize.md)|Quantize an image and return the resulting Result bitmap|
|[QuantizePixel](QuantizePixel.md)|Override this to process the pixel in the second pass of the algorithm|
|[SecondPass](SecondPass.md)|Execute a second pass through the bitmap|


