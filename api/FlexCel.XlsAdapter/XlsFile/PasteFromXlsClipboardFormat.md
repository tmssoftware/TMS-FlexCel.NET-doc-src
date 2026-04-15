---
uid: XlsFile.PasteFromXlsClipboardFormat
description: XlsFile.PasteFromXlsClipboardFormat
---

# XlsFile\.PasteFromXlsClipboardFormat Method

Pastes the clipboard contents beginning on cells row, col, with the option to convert formulas to their values\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void PasteFromXlsClipboardFormat(Int32 row, Int32 col, <a href="../../FlexCel.Core/TFlxInsertMode.md">TFlxInsertMode</a> insertMode, Stream data, Boolean convertFormulasToValues)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|First row where to paste\.|
||**col**|Int32|First column where to paste\.|
||**insertMode**|[TFlxInsertMode](../../FlexCel.Core/TFlxInsertMode.md)|How the pasted cells will be inserted on the file\.|
||**data**|Stream|A stream containing a Native xls format\.|
||**convertFormulasToValues**|Boolean|If true, the formulas will be converted to values\.|


## See also

* [XlsFile](../XlsFile/index.md)

