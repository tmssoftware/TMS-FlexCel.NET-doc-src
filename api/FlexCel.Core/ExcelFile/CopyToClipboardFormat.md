---
uid: ExcelFile.CopyToClipboardFormat
description: ExcelFile.CopyToClipboardFormat
---

# ExcelFile\.CopyToClipboardFormat Method

## Overloads

* [ExcelFile\.CopyToClipboardFormat\(TXlsCellRange, StringBuilder, Stream\)](#excelfilecopytoclipboardformattxlscellrange-stringbuilder-stream)
* [ExcelFile\.CopyToClipboardFormat\(FlexCelClipboardFormat, TXlsCellRange, Stream\)](#excelfilecopytoclipboardformatflexcelclipboardformat-txlscellrange-stream)

# ExcelFile\.CopyToClipboardFormat\(TXlsCellRange, StringBuilder, Stream\)
Copies a range on the active sheet to a clipboard stream, on native and text formats\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CopyToClipboardFormat(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> range, StringBuilder textString, Stream xlsStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range with the cells to copy\.|
||**textString**|StringBuilder|StringBuilder where the text will be copied\. Leave it null to not copy to text\.|
||**xlsStream**|Stream|Stream where the xls native info will be copied\. If null no native data will be copied\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.CopyToClipboardFormat\(FlexCelClipboardFormat, TXlsCellRange, Stream\)
Copies a range on the active sheet to a clipboard stream, on the specified format\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void CopyToClipboardFormat(<a href="../FlexCelClipboardFormat.md">FlexCelClipboardFormat</a> clipboardFormat, <a href="../TXlsCellRange/index.md">TXlsCellRange</a> range, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**clipboardFormat**|[FlexCelClipboard&#8203;Format](../FlexCelClipboardFormat.md)|Format you want to copy into outStream\.|
||**range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range with the cells to copy\.|
||**outStream**|Stream|Stream where the clipboard info will be copied\. If null, nothing will be copied\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

