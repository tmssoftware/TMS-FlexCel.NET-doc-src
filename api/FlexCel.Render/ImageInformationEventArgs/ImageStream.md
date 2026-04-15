---
uid: ImageInformationEventArgs.ImageStream
description: ImageInformationEventArgs.ImageStream
---

# ImageInformationEventArgs\.ImageStream Property

The stream where the images will be saved\. Keep it null to store the image as a file using [ImageFile](ImageFile.md)\.
When saving as MHTML this parameter does nothing, since all images will be saved in the same MTHML stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Stream ImageStream { get; set; }</code></pre>

## See also

* [ImageInformationEventArgs](../ImageInformationEventArgs/index.md)

