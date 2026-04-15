---
uid: ExcelFile.Save
description: ExcelFile.Save
---

# ExcelFile\.Save Method

## Overloads

* [ExcelFile\.Save\(String\)](#excelfilesavestring)
* [ExcelFile\.Save\(Stream\)](#excelfilesavestream)
* [ExcelFile\.Save\(String, TFileFormats\)](#excelfilesavestring-tfileformats)
* [ExcelFile\.Save\(Stream, TFileFormats\)](#excelfilesavestream-tfileformats)
* [ExcelFile\.Save\(String, TFileFormats, Char\)](#excelfilesavestring-tfileformats-char)
* [ExcelFile\.Save\(Stream, TFileFormats, Char\)](#excelfilesavestream-tfileformats-char)
* [ExcelFile\.Save\(String, TFileFormats, Char, Encoding\)](#excelfilesavestring-tfileformats-char-encoding)
* [ExcelFile\.Save\(Stream, TFileFormats, Char, Encoding\)](#excelfilesavestream-tfileformats-char-encoding)

# ExcelFile\.Save\(String\)
Saves the file to disk, on native format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(String fileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to save\. If [AllowOverwritingFiles](AllowOverwritingFiles.md) is false, then fileName MUST NOT exist\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(Stream\)
Saves the file to a stream, on native format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(Stream aStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where to save the file\. Must be a seekable stream\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(String, TFileFormats\)
Saves the file to a disk\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(String fileName, <a href="../TFileFormats.md">TFileFormats</a> fileFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to save\. If [AllowOverwritingFiles](AllowOverwritingFiles.md) is false, then fileName MUST NOT exist\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\. If file format is text, a tab will be used as delimiter\.  Automatic will try to guess it from the filename, if present\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(Stream, TFileFormats\)
Saves the file to a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(Stream aStream, <a href="../TFileFormats.md">TFileFormats</a> fileFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where to save the file\. Must be a seekable stream\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\. If file format is text, a tab will be used as delimiter\.  Automatic will try to guess it from the filename, if present\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(String, TFileFormats, Char\)
Saves the file to a disk\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(String fileName, <a href="../TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to save\. If [AllowOverwritingFiles](AllowOverwritingFiles.md) is false, then fileName MUST NOT exist\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\. Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../TFileFormats.md)|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(Stream, TFileFormats, Char\)
Saves the file to a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Save(Stream aStream, <a href="../TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where to save the file\. Must be a seekable stream\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\. Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../TFileFormats.md)|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(String, TFileFormats, Char, Encoding\)
Saves the file to a disk\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void Save(String fileName, <a href="../TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Encoding fileEncoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to save\. If [AllowOverwritingFiles](AllowOverwritingFiles.md) is false, then fileName MUST NOT exist\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\.  Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../TFileFormats.md)|
||**fileEncoding**|Encoding|Encoding for the generated file, when writing a Text\-delimited file \(csv or txt\)\.<br />This parameter has no effect on xls/x files\. If omitted, new UTF8Encoding\(false\) will be used\. Note that to create a file with BOM \(byte order marker\) you need to specify an encoding here, the same as you do with a StreamWriter\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Save\(Stream, TFileFormats, Char, Encoding\)
Saves the file to a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void Save(Stream aStream, <a href="../TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Encoding fileEncoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where to save the file\. Must be a seekable stream\.|
||**fileFormat**|[TFileFormats](../TFileFormats.md)|File format\. Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../TFileFormats.md)|
||**fileEncoding**|Encoding|Encoding for the generated file, when writing a Text\-delimited file \(csv or txt\)\.<br />This parameter has no effect on xls files\. If omitted, new UTF8Encoding\(false\) will be used\. Note that to create a file with BOM \(byte order marker\) you need to specify an encoding here, the same as you do with a StreamWriter\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

