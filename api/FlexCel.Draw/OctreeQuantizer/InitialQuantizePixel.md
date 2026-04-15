---
uid: OctreeQuantizer.InitialQuantizePixel
description: OctreeQuantizer.InitialQuantizePixel
---

# OctreeQuantizer\.InitialQuantizePixel Method

Process the pixel in the first pass of the algorithm

## Remarks

This function need only be overridden if your quantize algorithm needs two passes, such as an Octree quantizer\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">protected override void InitialQuantizePixel(Int32 pixel)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**pixel**|Int32|The pixel to quantize|


## See also

* [OctreeQuantizer](../OctreeQuantizer/index.md)

