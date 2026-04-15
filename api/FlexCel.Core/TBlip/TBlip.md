---
uid: TBlip.TBlip
description: TBlip.TBlip
---

# TBlip\.TBlip Constructor

Creates a new Blip\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TBlip(<a href="../TBlipCompression.md">TBlipCompression</a> aCompressionState, Byte[] aPictureData, String aImageFileName, String aContentType)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aCompressionState**|[TBlipCompression](../TBlipCompression.md)|Compression state\.|
||**aPictureData**|Byte\[\]|Picture Data\. This data will be copied in this object, so after using it, you can modify the original and this won't change\.|
||**aImageFileName**|String|File name which will be used when saving the file inside the xlsx container\.|
||**aContentType**|String|Content type for the image, like "image/jpeg"\. You can use [StandardMimeType](../StandardMimeType/index.md) to get a list of common mime types\.|


## See also

* [TBlip](../TBlip/index.md)

