---
uid: XlsFile.Open
description: XlsFile.Open
---

# XlsFile\.Open Method

## Overloads

* [XlsFile\.Open\(String, TFileFormats, Char, Int32, Int32, ColumnImportType\[\], String\[\], Encoding, Boolean\)](#xlsfileopenstring-tfileformats-char-int32-int32-columnimporttype-string-encoding-boolean)
* [XlsFile\.Open\(Stream, TFileFormats, Char, Int32, Int32, ColumnImportType\[\], String\[\], Encoding, Boolean\)](#xlsfileopenstream-tfileformats-char-int32-int32-columnimporttype-string-encoding-boolean)

# XlsFile\.Open\(String, TFileFormats, Char, Int32, Int32, ColumnImportType\[\], String\[\], Encoding, Boolean\)
Loads a new Spreadsheet from disk, on one of the specified formats\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void Open(String fileName, <a href="../../FlexCel.Core/TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Int32 firstRow, Int32 firstCol, <a href="../../FlexCel.Core/ColumnImportType.md">ColumnImportType</a>[] columnFormats, String[] dateFormats, Encoding fileEncoding, Boolean detectEncodingFromByteOrderMarks)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to open|
||**fileFormat**|[TFileFormats](../../FlexCel.Core/TFileFormats.md)|List with possible file formats to try|
||**delimiter**|Char|Delimiter used to separate columns, if the format is [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**firstRow**|Int32|First row where we will copy the cells on the new sheet, for [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**firstCol**|Int32|First column where we will copy the cells on the new sheet, for [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**columnFormats**|[ColumnImportType](../../FlexCel.Core/ColumnImportType.md)\[\]|An array of [ColumnImportType](../../FlexCel.Core/ColumnImportType.md) elements, telling how each column should be imported\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times, when opening text files\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\. This value has no meaning in normal xls files, only text files\.|
||**fileEncoding**|Encoding|Encoding used by the file we are reading, when opening a Text\-delimited file \(csv or txt\)\.<br />If you specify an encoding for xls95 files, it will overwrite the default encoding specified in the file, and this can be used to read  buggy or corrupted xls95 files\. But in general for xls95 you should keep this parameter null\.<br /><br />This parameter has no effect on xls 97 files or xlsx\. If null when reading text files, it is assumed to be Encoding\.UTF8\.|
||**detectEncodingFromByteOrderMarks**|Boolean|This parameter only applies when reading Text files\. It is the same on the constructor of a StreamReader, and it says if BOM must be used at the beginning of the file\. It defaults to true\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.Open\(Stream, TFileFormats, Char, Int32, Int32, ColumnImportType\[\], String\[\], Encoding, Boolean\)
Loads a new Spreadsheet from a stream, on one of the specified formats\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void Open(Stream aStream, <a href="../../FlexCel.Core/TFileFormats.md">TFileFormats</a> fileFormat, Char delimiter, Int32 firstRow, Int32 firstCol, <a href="../../FlexCel.Core/ColumnImportType.md">ColumnImportType</a>[] columnFormats, String[] dateFormats, Encoding fileEncoding, Boolean detectEncodingFromByteOrderMarks)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream to open, must be a seekable stream\. Verify it is on the correct position\.|
||**fileFormat**|[TFileFormats](../../FlexCel.Core/TFileFormats.md)|List with possible file formats to try\.|
||**delimiter**|Char|Delimiter used to separate columns, if the format is [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**firstRow**|Int32|First row where we will copy the cells on the new sheet, for [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**firstCol**|Int32|First column where we will copy the cells on the new sheet, for [TFileFormats.Text](../../FlexCel.Core/TFileFormats.md)|
||**columnFormats**|[ColumnImportType](../../FlexCel.Core/ColumnImportType.md)\[\]|An array of [ColumnImportType](../../FlexCel.Core/ColumnImportType.md) elements, telling how each column should be imported\.<br />See the example for more information on how to use it\.<br />|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times, when opening text files\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\. This value has no meaning in normal xls files, only text files\.|
||**fileEncoding**|Encoding|Encoding used by the file we are reading, when opening a Text\-delimited file \(csv or txt\)\.<br />If you specify an encoding for xls95 files, it will overwrite the default encoding specified in the file, and this can be used to read  buggy or corrupted xls95 files\. But in general for xls95 you should keep this parameter null\.<br /><br />This parameter has no effect on xls 97 files or xlsx\. If null when reading text files, it is assumed to be Encoding\.UTF8\.|
||**detectEncodingFromByteOrderMarks**|Boolean|This parameter only applies when reading Text files\. It is the same on the constructor of a StreamReader, and it says if BOM must be used at the beginning of the file\. It defaults to true\.|


## Examples

Imagine you have a file with 20 columns, and column 2 has numbers you want to be imported as text \(like phone numbers\), and you don't want to import column 10\.

You can use the following code to do it:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#098658;--shiki-dark:#B5CEA8">10</span><span style="color:#000000;--shiki-dark:#D4D4D4">]; </span><span style="color:#008000;--shiki-dark:#6A9955">//You just need to define 10 items, all other columns after 10 will be imported with default formatting.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">] = </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">//Import whatever is in column 2 as text.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#098658;--shiki-dark:#B5CEA8">9</span><span style="color:#000000;--shiki-dark:#D4D4D4">] = </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Skip</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">//don't import column 10.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    ExcelFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Create a new file.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"csv.csv"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TFileFormats</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">','</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Import the csv text.</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

