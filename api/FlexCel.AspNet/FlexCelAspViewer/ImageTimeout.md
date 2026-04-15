---
uid: FlexCelAspViewer.ImageTimeout
description: FlexCelAspViewer.ImageTimeout
---

# FlexCelAspViewer\.ImageTimeout Property

Time in minutes that temporary images will live in the server before being deleted\.
Temporary images older than "current date \- imageTimeOut" will be removed each time a new call to this component is made\.
Set this property to 0 or a negative value to not delete any image, if you wish to do the cleanup yourself using a server script\.
See also [MaxTemporaryImages](MaxTemporaryImages.md)

## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public Int32 ImageTimeout { get; set; }</code></pre>

## See also

* [FlexCelAspViewer](../FlexCelAspViewer/index.md)

