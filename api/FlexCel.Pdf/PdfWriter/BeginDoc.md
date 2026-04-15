---
uid: PdfWriter.BeginDoc
description: PdfWriter.BeginDoc
---

# PdfWriter\.BeginDoc Method

Call this method before starting the output\.
It will initialize a new page\. After this you can call [DrawString\(String, TUIFont, TUIBrush, Double, Double\)](DrawString.md#pdfwriterdrawstringstring-tuifont-tuibrush-double-double), [NewPage](NewPage.md), etc\.
Always end the document with a call to [EndDoc](EndDoc.md) and then remember to close the stream\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void BeginDoc(Stream aDataStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aDataStream**|Stream||


## See also

* [PdfWriter](../PdfWriter/index.md)

