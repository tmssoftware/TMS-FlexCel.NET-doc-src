---
uid: XlsFile.Save
description: XlsFile.Save
---

# XlsFile\.Save Method

## Overloads

* [XlsFile\.Save\(String, TFileFormats, Char, Encoding\)](#xlsfilesavestring-tfileformats-char-encoding)
* [XlsFile\.Save\(Stream, TFileFormats, Char, Encoding\)](#xlsfilesavestream-tfileformats-char-encoding)

# XlsFile\.Save\(String, TFileFormats, Char, Encoding\)
Saves the file to a disk\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void Save(String fileName, <a href="../../FlexCel.Core/TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Encoding fileEncoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to save\. If [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md) is false, then fileName MUST NOT exist\.|
||**fileFormat**|[TFileFormats](../../FlexCel.Core/TFileFormats.md)|File format\.  Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**fileEncoding**|Encoding|Encoding for the generated file, when writing a Text\-delimited file \(csv or txt\)\.<br />This parameter has no effect on xls/x files\. If omitted, new UTF8Encoding\(false\) will be used\. Note that to create a file with BOM \(byte order marker\) you need to specify an encoding here, the same as you do with a StreamWriter\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.Save\(Stream, TFileFormats, Char, Encoding\)
Saves the file to a stream\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void Save(Stream aStream, <a href="../../FlexCel.Core/TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Encoding fileEncoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where to save the file\. Must be a seekable stream\.|
||**fileFormat**|[TFileFormats](../../FlexCel.Core/TFileFormats.md)|File format\. Automatic will try to guess it from the filename, if present\.|
||**delimiter**|Char|Delimiter to use if FileFormat is [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**fileEncoding**|Encoding|Encoding for the generated file, when writing a Text\-delimited file \(csv or txt\)\.<br />This parameter has no effect on xls files\. If omitted, new UTF8Encoding\(false\) will be used\. Note that to create a file with BOM \(byte order marker\) you need to specify an encoding here, the same as you do with a StreamWriter\.|


## See also

* [XlsFile](../XlsFile/index.md)

