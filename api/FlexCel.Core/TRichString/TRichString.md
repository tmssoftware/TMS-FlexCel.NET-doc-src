---
uid: TRichString.TRichString
description: TRichString.TRichString
---

# TRichString\.TRichString Constructor

## Overloads

* [TRichString\.TRichString](#trichstringtrichstring)
* [TRichString\.TRichString\(String\)](#trichstringtrichstringstring)
* [TRichString\.TRichString\(String, TRTFRun\[\], ExcelFile\)](#trichstringtrichstringstring-trtfrun-excelfile)
* [TRichString\.TRichString\(String, TRichString, Int32\)](#trichstringtrichstringstring-trichstring-int32)

# TRichString\.TRichString
Constructs an empty RichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TRichString()</code></pre>

## See also

* [TRichString](../TRichString/index.md)

# TRichString\.TRichString\(String\)
Constructs a RichString without formatting\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TRichString(String aValue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|String||


## See also

* [TRichString](../TRichString/index.md)

# TRichString\.TRichString\(String, TRTFRun\[\], ExcelFile\)
Constructs a default RichString with text and RTF info\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TRichString(String aValue, <a href="../TRTFRun/index.md">TRTFRun</a>[] aRTFRuns, <a href="../ExcelFile/index.md">ExcelFile</a> aWorkbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|String|Cell Text|
||**aRTFRuns**|[TRTFRun](../TRTFRun/index.md)\[\]|Array of TRTFRuns structs\. This value will be COPIED, so old reference is not used|
||**aWorkbook**|[ExcelFile](../ExcelFile/index.md)|Workbook containing the fonts\.|


## See also

* [TRichString](../TRichString/index.md)

# TRichString\.TRichString\(String, TRichString, Int32\)
Constructs a default RichString with text and RTF info\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TRichString(String aValue, <a href="../TRichString/index.md">TRichString</a> aRichString, Int32 offset)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|String|Cell Text|
||**aRichString**|[TRichString](../TRichString/index.md)|Rich string with the RTF values to copy\. This value will be COPIED, so old reference is not used|
||**offset**|Int32|How many characters the RTFRun must be moved\. For example: RichString\(s\.SubString\(3\), RTFRuns, 3\) will adapt the RTFRun for s to the new substring\.|


## See also

* [TRichString](../TRichString/index.md)

