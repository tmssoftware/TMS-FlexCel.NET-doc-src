---
uid: IEmbeddedObjects.AddImageAlternate
description: IEmbeddedObjects.AddImageAlternate
---

# IEmbeddedObjects\.AddImageAlternate Method

Adds an image to the active sheet\.
Currently, this method is only needed for SVG images, since SVG images are stored as both PNG and SVG inside the xlsx file\. This method allows you to supply both images\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void AddImageAlternate(Byte[] PNGData, <a href="../TImageProperties/index.md">TImageProperties</a> imageProperties, <a href="../TSVGBlip/index.md">TSVGBlip</a> aSVGBlip)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**PNGData**|Byte\[\]|Image data for the PNG file that will be used as a backup for the SVG\. This data **must** be in PNG file format\.|
||**imageProperties**|[TImageProperties](../TImageProperties/index.md)|Image Properties\.|
||**aSVGBlip**|[TSVGBlip](../TSVGBlip/index.md)|Data for the SVG image to be added\.|


## See also

* [IEmbeddedObjects](../IEmbeddedObjects/index.md)

