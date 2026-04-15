---
uid: FlexCelReport.Run
description: FlexCelReport.Run
---

# FlexCelReport\.Run Method

## Overloads

* [FlexCelReport\.Run\(ExcelFile\)](#flexcelreportrunexcelfile)
* [FlexCelReport\.Run\(String, String\)](#flexcelreportrunstring-string)
* [FlexCelReport\.Run\(Stream, Stream\)](#flexcelreportrunstream-stream)
* [FlexCelReport\.Run\(Stream, Stream, TFileFormats\)](#flexcelreportrunstream-stream-tfileformats)

# FlexCelReport\.Run\(ExcelFile\)
Executes the report, reading from an ExcelFile and writing the results to it again\.


## Remarks

Note that [RecalcMode](RecalcMode.md), [SemiAbsoluteReferences](SemiAbsoluteReferences.md) [RecalcVersion](RecalcVersion.md) and [AllowOverwritingFiles](AllowOverwritingFiles.md) values used will be the ones on  aWorkbook, not the ones on this report\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void Run(<a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> aWorkbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aWorkbook**|[ExcelFile](../../FlexCel.Core/ExcelFile/index.md)|ExcelFile that contains the template file, and that will contain the generated file once this method runs\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.Run\(String, String\)
Executes the report, reading from a file and writing to a file\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void Run(String templateFileName, String outFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**templateFileName**|String|File with the template to use\.|
||**outFileName**|String|File to create\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.Run\(Stream, Stream\)
Executes the report, reading from a stream and writing to a stream\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void Run(Stream templateStream, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**templateStream**|Stream|Stream with the template\.|
||**outStream**|Stream|Stream where the result will be written\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.Run\(Stream, Stream, TFileFormats\)
Executes the report, reading from a stream and writing to a stream\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void Run(Stream templateStream, Stream outStream, <a href="../../FlexCel.Core/TFileFormats.md">TFileFormats</a> fileFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**templateStream**|Stream|Stream with the template\.|
||**outStream**|Stream|Stream where the result will be written\.|
||**fileFormat**|[TFileFormats](../../FlexCel.Core/TFileFormats.md)|File format in which the resulting file will be saved\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

