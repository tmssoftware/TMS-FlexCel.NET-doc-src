---
uid: TSVGBlip.TSVGBlip
description: TSVGBlip.TSVGBlip
---

# TSVGBlip\.TSVGBlip Constructor

## Overloads

* [TSVGBlip\.TSVGBlip\(Byte\[\], Boolean\)](#tsvgbliptsvgblipbyte-boolean)
* [TSVGBlip\.TSVGBlip\(Byte\[\], String, String, Boolean\)](#tsvgbliptsvgblipbyte-string-string-boolean)

# TSVGBlip\.TSVGBlip\(Byte\[\], Boolean\)
Creates a new TSVGBlip with only the blip data\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TSVGBlip(Byte[] aPictureData, Boolean CloneData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPictureData**|Byte\[\]|SVG image data\. This is normally utf8\-encoded\.|
||**CloneData**|Boolean|If true, aPictureData will be cloned before storing it\.<br />If false, aPictureData will be stored directly and it is your responsibility to not use aPictureData anymore\.|


## See also

* [TSVGBlip](../TSVGBlip/index.md)

# TSVGBlip\.TSVGBlip\(Byte\[\], String, String, Boolean\)
Creates a new TSVGBlip\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TSVGBlip(Byte[] aPictureData, String aImageFileName, String aContentType, Boolean CloneData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPictureData**|Byte\[\]|SVG image data\. This is normally utf8\-encoded\.|
||**aImageFileName**|String|Filename|
||**aContentType**|String|Type of image\. This is a mime type, likely [StandardMimeType.Svg](../StandardMimeType/Svg.md)|
||**CloneData**|Boolean|If true, aPictureData will be cloned before storing it\.<br />If false, aPictureData will be stored directly and it is your responsibility to not use aPictureData anymore\.|


## See also

* [TSVGBlip](../TSVGBlip/index.md)

