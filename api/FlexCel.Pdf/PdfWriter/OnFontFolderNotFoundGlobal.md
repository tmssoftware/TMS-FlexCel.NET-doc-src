---
uid: PdfWriter.OnFontFolderNotFoundGlobal
description: PdfWriter.OnFontFolderNotFoundGlobal
---

# PdfWriter\.OnFontFolderNotFoundGlobal Property

This property determines how FlexCel behaves when one of the folders you specify in [GetFontFolder](GetFontFolder.md) doesn't exist\.
**Important:** This event isn't thread safe or guarded by any lock\. You should set it once when your application starts and never modify it\. For changing a particular instance, use [OnFontFolderNotFound](OnFontFolderNotFound.md) instead\. If you aren't sure, use [OnFontFolderNotFound](OnFontFolderNotFound.md)

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TPdfFontFolderNotFoundAction.md">TPdfFontFolderNotFoundAction</a> OnFontFolderNotFoundGlobal { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

