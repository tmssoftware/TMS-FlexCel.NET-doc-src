---
uid: ExcelFile.NewFile
description: ExcelFile.NewFile
---

# ExcelFile\.NewFile Method

## Overloads

* [ExcelFile\.NewFile](#excelfilenewfile)
* [ExcelFile\.NewFile\(Int32\)](#excelfilenewfileint32)
* [ExcelFile\.NewFile\(Int32, TExcelFileFormat\)](#excelfilenewfileint32-texcelfileformat)

# ExcelFile\.NewFile
Creates a new empty file, with 3 empty sheets\.


## Remarks

The file created will have empty properties, \(author, description, etc\)\.
If you want to create a more personalized file when you call NewFile  \(for example with a given Author, or the sheets names on your language\), there are 2 options:
1. Don't use NewFile, but open an existing file you can modify\.
2. Or, you can replace the file "EmptyWorkbook\.xls" \(on xlsadapter folder\) with your own and recompile\.<br />



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void NewFile()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.NewFile\(Int32\)
Creates a new empty file, with the specified number of sheets\.


## Remarks

The file created will have empty properties, \(author, description, etc\)\.
If you want to create a more personalized file when you call NewFile  \(for example with a given Author, or the sheets names on your language\), there are 2 options:
1. Don't use NewFile, but open an existing file you can modify\.
2. Or, you can replace the files "EmptyWorkbook\.xls", "EmptyWorkbook2007\.xls" and "EmptyWorkbook2010\.xls" \(on xlsadapter folder\) with your own and recompile\.<br />



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void NewFile(Int32 aSheetCount)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetCount**|Int32|Number of sheets for the new file\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.NewFile\(Int32, TExcelFileFormat\)
Creates a new empty file, with the specified number of sheets\.


## Remarks

The file created will have empty properties, \(author, description, etc\)\.
If you want to create a more personalized file when you call NewFile  \(for example with a given Author, or the sheets names on your language\), there are 2 options:
1. Don't use NewFile, but open an existing file you can modify\.
2. Or, you can replace the files "EmptyWorkbook\.xls", "EmptyWorkbook2007\.xls" and "EmptyWorkbook2010\.xls" \(on xlsadapter folder\) with your own and recompile\.<br />



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void NewFile(Int32 aSheetCount, <a href="../TExcelFileFormat.md">TExcelFileFormat</a> fileFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetCount**|Int32|Number of sheets for the new file\.|
||**fileFormat**|[TExcelFileFormat](../TExcelFileFormat.md)|Different Excel versions save different empty files\. By default, FlexCel will create a new file that looks like a file created by Excel 2003, but you can change the version of the new file created with this parameter\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

