---
uid: THtmlDataUri.GetUriBase64
description: THtmlDataUri.GetUriBase64
---

# THtmlDataUri\.GetUriBase64 Method

Creates a data uri according to the RFC 2397: [http://tools.ietf.org/html/rfc2397](http://tools.ietf.org/html/rfc2397) It will use base64 encoding

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String GetUriBase64(String mimeType, Byte[] data)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**mimeType**|String|Mime type of the data\. You can use [StandardMimeType](../StandardMimeType/index.md) for common mime types\.|
||**data**|Byte\[\]|Data to encode\.|


## See also

* [THtmlDataUri](../THtmlDataUri/index.md)

