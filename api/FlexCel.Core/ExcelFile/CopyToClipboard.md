---
uid: ExcelFile.CopyToClipboard
description: ExcelFile.CopyToClipboard
---

# ExcelFile\.CopyToClipboard Method

## Overloads

* [ExcelFile\.CopyToClipboard\(StringBuilder, Stream\)](#excelfilecopytoclipboardstringbuilder-stream)
* [ExcelFile\.CopyToClipboard\(FlexCelClipboardFormat, Stream\)](#excelfilecopytoclipboardflexcelclipboardformat-stream)

# ExcelFile\.CopyToClipboard\(StringBuilder, Stream\)
Copies the active sheet to a clipboard stream, on native and text formats\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CopyToClipboard(StringBuilder textString, Stream xlsStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**textString**|StringBuilder|StringBuilder where the text will be copied\. Leave it null to not copy to text\.|
||**xlsStream**|Stream|Stream where the xls native info will be copied\. Make it null to not copy to xls native\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.CopyToClipboard\(FlexCelClipboardFormat, Stream\)
Copies the active sheet to a clipboard stream, on the format you specify\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CopyToClipboard(<a href="../FlexCelClipboardFormat.md">FlexCelClipboardFormat</a> clipboardFormat, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**clipboardFormat**|[FlexCelClipboard&#8203;Format](../FlexCelClipboardFormat.md)|Format you want to copy into outStream\.|
||**outStream**|Stream|Stream were the information will be copied\. If null nothing will be done\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

