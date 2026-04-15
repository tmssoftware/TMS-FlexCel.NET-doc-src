---
uid: ExcelFile.PasteFromXlsClipboardFormat
description: ExcelFile.PasteFromXlsClipboardFormat
---

# ExcelFile\.PasteFromXlsClipboardFormat Method

## Overloads

* [ExcelFile\.PasteFromXlsClipboardFormat\(Int32, Int32, TFlxInsertMode, Stream\)](#excelfilepastefromxlsclipboardformatint32-int32-tflxinsertmode-stream)
* [ExcelFile\.PasteFromXlsClipboardFormat\(Int32, Int32, TFlxInsertMode, Stream, Boolean\)](#excelfilepastefromxlsclipboardformatint32-int32-tflxinsertmode-stream-boolean)

# ExcelFile\.PasteFromXlsClipboardFormat\(Int32, Int32, TFlxInsertMode, Stream\)
Pastes the clipboard contents beginning on cells row, col\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void PasteFromXlsClipboardFormat(Int32 row, Int32 col, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, Stream data)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|First row where to paste\.|
||**col**|Int32|First column where to paste\.|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the pasted cells will be inserted on the file\.|
||**data**|Stream|A stream containing a Native xls format\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.PasteFromXlsClipboardFormat\(Int32, Int32, TFlxInsertMode, Stream, Boolean\)
Pastes the clipboard contents beginning on cells row, col, with the option to convert formulas to their values\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void PasteFromXlsClipboardFormat(Int32 row, Int32 col, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, Stream data, Boolean convertFormulasToValues)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|First row where to paste\.|
||**col**|Int32|First column where to paste\.|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the pasted cells will be inserted on the file\.|
||**data**|Stream|A stream containing a Native xls format\.|
||**convertFormulasToValues**|Boolean|If true, the formulas will be converted to values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

