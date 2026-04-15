---
uid: TShapeProperties.GetAlternateText
description: TShapeProperties.GetAlternateText
---

# TShapeProperties\.GetAlternateText Method

Returns the Alternate Text for a shape\. This is used for example in the "Alt" attribute when exporting to html\.
Note that if there is no alternate text for the image \(TShapeOption\.wzDescription\), this method will return the image name\.
The idea is to return something that can describe the image for users who can't see them\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String GetAlternateText()</code></pre>

## See also

* [TShapeProperties](../TShapeProperties/index.md)

