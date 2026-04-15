---
uid: XlsFile.CopyToClipboardFormat
description: XlsFile.CopyToClipboardFormat
---

# XlsFile\.CopyToClipboardFormat Method

Copies a range on the active sheet to a clipboard stream, on the specified format\.


## Remarks

See the [Copy And Paste]([Copy%20And%20Paste](xref:Copy_And_Paste-CSharp_/_Desktop_/_10.API)) demo\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void CopyToClipboardFormat(<a href="../../FlexCel.Core/FlexCelClipboardFormat.md">FlexCelClipboardFormat</a> clipboardFormat, <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> range, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**clipboardFormat**|[FlexCelClipboard&#8203;Format](../../FlexCel.Core/FlexCelClipboardFormat.md)|Format you want to copy into outStream\.|
||**range**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)|Range with the cells to copy\.|
||**outStream**|Stream|Stream where the clipboard info will be copied\. If null, nothing will be copied\.|


## See also

* [XlsFile](../XlsFile/index.md)

