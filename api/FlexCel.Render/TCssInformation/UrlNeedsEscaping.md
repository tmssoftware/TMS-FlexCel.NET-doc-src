---
uid: TCssInformation.UrlNeedsEscaping
description: TCssInformation.UrlNeedsEscaping
---

# TCssInformation\.UrlNeedsEscaping Property

If true \(the default\) the link you provide in [Url](Url.md) is not escaped and will be escaped by FlexCel\.
So for example, the link "http://my site" will be escaped to "http://my%20site"\.
If the link you provided was already escaped, then set this variable to false\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean UrlNeedsEscaping { get; }</code></pre>

## See also

* [TCssInformation](../TCssInformation/index.md)

