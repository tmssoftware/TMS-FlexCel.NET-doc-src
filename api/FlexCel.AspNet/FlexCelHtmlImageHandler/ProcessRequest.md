---
uid: FlexCelHtmlImageHandler.ProcessRequest
description: FlexCelHtmlImageHandler.ProcessRequest
---

# FlexCelHtmlImageHandler\.ProcessRequest Method

This method will validate the parameters, and then call [GetImage](GetImage.md) to get the real data\.
When inheriting from this class, you normally only have to override [ValidateParameters](ValidateParameters.md) [GetImage](GetImage.md)

## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public virtual void ProcessRequest(HttpContext context)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**context**|HttpContext||


## See also

* [FlexCelHtmlImageHandler](../FlexCelHtmlImageHandler/index.md)

