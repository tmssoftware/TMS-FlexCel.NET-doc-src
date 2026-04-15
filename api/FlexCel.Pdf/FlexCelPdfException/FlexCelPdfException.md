---
uid: FlexCelPdfException.FlexCelPdfException
description: FlexCelPdfException.FlexCelPdfException
---

# FlexCelPdfException\.FlexCelPdfException Constructor

## Overloads

* [FlexCelPdfException\.FlexCelPdfException](#flexcelpdfexceptionflexcelpdfexception)
* [FlexCelPdfException\.FlexCelPdfException\(String\)](#flexcelpdfexceptionflexcelpdfexceptionstring)
* [FlexCelPdfException\.FlexCelPdfException\(String, PdfErr\)](#flexcelpdfexceptionflexcelpdfexceptionstring-pdferr)
* [FlexCelPdfException\.FlexCelPdfException\(String, Exception\)](#flexcelpdfexceptionflexcelpdfexceptionstring-exception)
* [FlexCelPdfException\.FlexCelPdfException\(String, PdfErr, Exception\)](#flexcelpdfexceptionflexcelpdfexceptionstring-pdferr-exception)

# FlexCelPdfException\.FlexCelPdfException
Creates a new FlexCelPdfException

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public FlexCelPdfException()</code></pre>

## See also

* [FlexCelPdfException](../FlexCelPdfException/index.md)

# FlexCelPdfException\.FlexCelPdfException\(String\)
Creates a new FlexCelPdfException with an error message\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public FlexCelPdfException(String message)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message|


## See also

* [FlexCelPdfException](../FlexCelPdfException/index.md)

# FlexCelPdfException\.FlexCelPdfException\(String, PdfErr\)
Creates a new FlexCelPdfException with an error message and an exception code\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public FlexCelPdfException(String message, <a href="../PdfErr.md">PdfErr</a> aErrorCode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message|
||**aErrorCode**|[PdfErr](../PdfErr.md)|Error code of the exception\.|


## See also

* [FlexCelPdfException](../FlexCelPdfException/index.md)

# FlexCelPdfException\.FlexCelPdfException\(String, Exception\)
Creates a nested Exception\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public FlexCelPdfException(String message, Exception inner)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message\.|
||**inner**|Exception|Inner Exception\.|


## See also

* [FlexCelPdfException](../FlexCelPdfException/index.md)

# FlexCelPdfException\.FlexCelPdfException\(String, PdfErr, Exception\)
Creates a nested Exception\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public FlexCelPdfException(String message, <a href="../PdfErr.md">PdfErr</a> aErrorCode, Exception inner)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message\.|
||**aErrorCode**|[PdfErr](../PdfErr.md)|Error code of the exception\.|
||**inner**|Exception|Inner Exception\.|


## See also

* [FlexCelPdfException](../FlexCelPdfException/index.md)

