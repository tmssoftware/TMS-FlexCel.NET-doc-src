---
uid: ImageInformationEventArgs.ImageFile
description: ImageInformationEventArgs.ImageFile
---

# ImageInformationEventArgs\.ImageFile Property

The file where the image will be saved\. If [ImageStream](ImageStream.md) is not null, this property will do nothing\.
If both this property and [ImageStream](ImageStream.md) are null, the image will not be saved\.
When saving as MHTML this parameter does nothing, since all images will be saved in the same MTHML stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public String ImageFile { get; set; }</code></pre>

## See also

* [ImageInformationEventArgs](../ImageInformationEventArgs/index.md)

