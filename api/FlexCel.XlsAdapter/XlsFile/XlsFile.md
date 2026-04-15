---
uid: XlsFile.XlsFile
description: XlsFile.XlsFile
---

# XlsFile\.XlsFile Constructor

## Overloads

* [XlsFile\.XlsFile](#xlsfilexlsfile)
* [XlsFile\.XlsFile\(Boolean\)](#xlsfilexlsfileboolean)
* [XlsFile\.XlsFile\(String\)](#xlsfilexlsfilestring)
* [XlsFile\.XlsFile\(String, Boolean\)](#xlsfilexlsfilestring-boolean)
* [XlsFile\.XlsFile\(Int32, Boolean\)](#xlsfilexlsfileint32-boolean)
* [XlsFile\.XlsFile\(Stream, Boolean\)](#xlsfilexlsfilestream-boolean)
* [XlsFile\.XlsFile\(Int32, TExcelFileFormat, Boolean\)](#xlsfilexlsfileint32-texcelfileformat-boolean)

# XlsFile\.XlsFile
Creates a new XlsFile\. After creating an XlsFile with this constructor, you need to either open or create a new file\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile()</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(Boolean\)
Creates a new XlsFile and sets the desired Overwriting mode for files\. After creating an XlsFile with this constructor, you need to either open or create a new file\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(Boolean aAllowOverwritingFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAllowOverwritingFiles**|Boolean|When true calling "Save" will overwrite existing files\. See [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md)|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(String\)
Creates a new XlsFile and opens the desired file\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(String aFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|Name of the file to open\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(String, Boolean\)
Creates a new XlsFile and opens the desired file\. Sets the desired Overwriting mode for files\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(String aFileName, Boolean aAllowOverwritingFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|Name of the file to open\.|
||**aAllowOverwritingFiles**|Boolean|When true calling "Save" will overwrite existing files\. See [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md)|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(Int32, Boolean\)
Creates a new XlsFile and creates a new empty file with the desired number of sheets\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(Int32 aSheetCount, Boolean aAllowOverwritingFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetCount**|Int32|Number of sheets for the new empty file\.|
||**aAllowOverwritingFiles**|Boolean|When true calling "Save" will overwrite existing files\. See [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md)|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(Stream, Boolean\)
Creates a new XlsFile and opens the desired file from a stream\. Sets the desired Overwriting mode for files\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(Stream aStream, Boolean aAllowOverwritingFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream with the file to open\.|
||**aAllowOverwritingFiles**|Boolean|When true calling "Save" will overwrite existing files\. See [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md)|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.XlsFile\(Int32, TExcelFileFormat, Boolean\)
Creates a new XlsFile and creates a new empty file with the desired number of sheets and file format\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public XlsFile(Int32 aSheetCount, <a href="../../FlexCel.Core/TExcelFileFormat.md">TExcelFileFormat</a> aFileFormat, Boolean aAllowOverwritingFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetCount**|Int32|Number of sheets for the new empty file\.|
||**aFileFormat**|[TExcelFileFormat](../../FlexCel.Core/TExcelFileFormat.md)|Version of Excel used to create the new file\. Different version can have different default fonts, column widths, etc\.|
||**aAllowOverwritingFiles**|Boolean|When true calling "Save" will overwrite existing files\. See [ExcelFile.AllowOverwritingFiles](../../FlexCel.Core/ExcelFile/AllowOverwritingFiles.md)|


## See also

* [XlsFile](../XlsFile/index.md)

