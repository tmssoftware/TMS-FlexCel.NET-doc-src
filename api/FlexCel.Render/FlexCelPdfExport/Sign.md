---
uid: FlexCelPdfExport.Sign
description: FlexCelPdfExport.Sign
---

# FlexCelPdfExport\.Sign Method

Signs the pdf documents with the specified [TPdfSignature](../../FlexCel.Pdf/TPdfSignature/index.md) or [TPdfVisibleSignature](../../FlexCel.Pdf/TPdfVisibleSignature/index.md)\.
**Note:** This method must be called **before** calling [BeginExport](BeginExport.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void Sign(<a href="../../FlexCel.Pdf/TPdfSignature/index.md">TPdfSignature</a> aSignature)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSignature**|[TPdfSignature](../../FlexCel.Pdf/TPdfSignature/index.md)|Signature used for signing\. Set it to null to stop signing the next documents\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

