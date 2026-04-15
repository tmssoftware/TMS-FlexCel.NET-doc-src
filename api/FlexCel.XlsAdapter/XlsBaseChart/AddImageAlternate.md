---
uid: XlsBaseChart.AddImageAlternate
description: XlsBaseChart.AddImageAlternate
---

# XlsBaseChart\.AddImageAlternate Method

Adds an image to the active sheet\.
Currently this method is only needed for SVG images, since SVG images are stored as both PNG and SVG inside the xlsx file\. This method allows you to supply both images\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void AddImageAlternate(Byte[] PNGData, <a href="../../FlexCel.Core/TImageProperties/index.md">TImageProperties</a> imageProperties, <a href="../../FlexCel.Core/TSVGBlip/index.md">TSVGBlip</a> aSVGBlip)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**PNGData**|Byte\[\]|Image data for the PNG file that will be used as a backup for the SVG\. This data **must** be in PNG file format\.|
||**imageProperties**|[TImageProperties](../../FlexCel.Core/TImageProperties/index.md)|Image Properties\.|
||**aSVGBlip**|[TSVGBlip](../../FlexCel.Core/TSVGBlip/index.md)|Data for the SVG image to be added\.|


## See also

* [XlsBaseChart](../XlsBaseChart/index.md)

