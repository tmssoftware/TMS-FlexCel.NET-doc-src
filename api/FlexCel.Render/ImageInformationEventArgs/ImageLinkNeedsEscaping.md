---
uid: ImageInformationEventArgs.ImageLinkNeedsEscaping
description: ImageInformationEventArgs.ImageLinkNeedsEscaping
---

# ImageInformationEventArgs\.ImageLinkNeedsEscaping Property

If true \(the default\) the link you provide in [ImageLink](ImageLink.md) is not escaped and will be escaped by FlexCel\.
So for example, the link "http://my site" will be escaped to "http://my%20site"\.
If the link you provided was already escaped, then set this variable to false\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ImageLinkNeedsEscaping { get; set; }</code></pre>

## See also

* [ImageInformationEventArgs](../ImageInformationEventArgs/index.md)

