---
uid: PdfMessages.ThrowException
description: PdfMessages.ThrowException
---

# PdfMessages\.ThrowException Method

## Overloads

* [PdfMessages\.ThrowException\(PdfErr, Object\[\]\)](#pdfmessagesthrowexceptionpdferr-object)
* [PdfMessages\.ThrowException\(Exception, PdfErr, Object\[\]\)](#pdfmessagesthrowexceptionexception-pdferr-object)

# PdfMessages\.ThrowException\(PdfErr, Object\[\]\)
Throws a standard FlexCelPdfException\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public static void ThrowException(<a href="../PdfErr.md">PdfErr</a> ResName, params Object[] args)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ResName**|[PdfErr](../PdfErr.md)|Error Code\.|
|params|**args**|Object\[\]|Parameters for this error\.|


## See also

* [PdfMessages](../PdfMessages/index.md)

# PdfMessages\.ThrowException\(Exception, PdfErr, Object\[\]\)
Throws a standard FlexCelPdfException with innerException\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public static void ThrowException(Exception e, <a href="../PdfErr.md">PdfErr</a> ResName, params Object[] args)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**e**|Exception|Inner exception\.|
||**ResName**|[PdfErr](../PdfErr.md)|Error Code\.|
|params|**args**|Object\[\]|Parameters for this error\.|


## See also

* [PdfMessages](../PdfMessages/index.md)

