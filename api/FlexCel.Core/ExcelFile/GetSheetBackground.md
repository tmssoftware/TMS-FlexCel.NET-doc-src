---
uid: ExcelFile.GetSheetBackground
description: ExcelFile.GetSheetBackground
---

# ExcelFile\.GetSheetBackground Method

Gets the sheet background for the active sheet\. It will return null if there isn't any background in the sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Byte[] GetSheetBackground(out <a href="../TXlsImgType.md">TXlsImgType</a> imageType)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
|out|**imageType**|[TXlsImgType](../TXlsImgType.md)|Returns the image type of the bytes returned\.|


## Returns

The image data as a byte array\.

## See also

* [ExcelFile](../ExcelFile/index.md)

