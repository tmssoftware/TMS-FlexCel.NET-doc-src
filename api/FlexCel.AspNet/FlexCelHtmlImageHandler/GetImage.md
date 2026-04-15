---
uid: FlexCelHtmlImageHandler.GetImage
description: FlexCelHtmlImageHandler.GetImage
---

# FlexCelHtmlImageHandler\.GetImage Method

Override this method to return the image\.

**WARNING:** Whatever you do here, make **really** sure you return only the indented image\.
A NAIVE IMPLEMENTATION OF THIS METHOD MIGHT RESULT IN A HUGE SECURITY HOLE\. An attacker could use an implementation that just returns a file to retrieve any file in the server\.


## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public virtual Boolean GetImage(HttpContext context)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**context**|HttpContext||


## Returns

True if the image was correctly served\.

## See also

* [FlexCelHtmlImageHandler](../FlexCelHtmlImageHandler/index.md)

