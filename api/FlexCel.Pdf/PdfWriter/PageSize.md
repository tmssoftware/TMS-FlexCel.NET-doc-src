---
uid: PdfWriter.PageSize
description: PdfWriter.PageSize
---

# PdfWriter\.PageSize Property

Page size of the active page\. You can change it \*before\* calling NewPage\(\) and it will change for the new sheets\.
Note that once NewPage\(\) \(or BeginDoc\(\) for the first page\) is called, the page size will remain constant for that page\.
This property must be changed before\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Core/TPaperDimensions/index.md">TPaperDimensions</a> PageSize { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

