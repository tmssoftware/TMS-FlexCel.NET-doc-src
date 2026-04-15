---
uid: IPdfTeardownTagger
description: IPdfTeardownTagger
---

# IPdfTeardownTagger Interface

Implement this interface in order to tag a pdf file created by TPdfWriter\. This interface will be called after every the document is finished, and allows youto write global tags\. Note that FlexCelPdfExport already implements it so there is no need to define it again\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public interface IPdfTeardownTagger;</code></pre>

