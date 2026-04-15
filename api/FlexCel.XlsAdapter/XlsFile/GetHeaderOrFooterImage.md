---
uid: XlsFile.GetHeaderOrFooterImage
description: XlsFile.GetHeaderOrFooterImage
---

# XlsFile\.GetHeaderOrFooterImage Method

This method returns the images associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [ExcelFile.PageHeader](../../FlexCel.Core/ExcelFile/PageHeader.md) and [ExcelFile.PageFooter](../../FlexCel.Core/ExcelFile/PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void GetHeaderOrFooterImage(<a href="../../FlexCel.Core/THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../../FlexCel.Core/THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, ref <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imageType, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooterKind.md)|Type of page for which we want to retrieve the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../../FlexCel.Core/THeaderAndFooterPos.md)|Section of the header or footer for which we want to retrieve the image\.|
|ref|**imageType**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|**Returns** the image type for the data returned\. \(If it is a bmp, jpg or other\)|
||**outStream**|Stream|Stream where the image data will be copied\.|


## See also

* [XlsFile](../XlsFile/index.md)

