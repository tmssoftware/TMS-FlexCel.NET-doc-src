---
uid: PdfWriter.Sign
description: PdfWriter.Sign
---

# PdfWriter\.Sign Method

Signs the pdf documents with the specified [TPdfSignature](../TPdfSignature/index.md) or [TPdfVisibleSignature](../TPdfVisibleSignature/index.md)\.
**Note:** This method must be called **before** calling [BeginDoc](BeginDoc.md)

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public void Sign(<a href="../TPdfSignature/index.md">TPdfSignature</a> aSignature)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSignature**|[TPdfSignature](../TPdfSignature/index.md)|Signature used for signing\. Set it to null to stop signing the next documents\.|


## See also

* [PdfWriter](../PdfWriter/index.md)

