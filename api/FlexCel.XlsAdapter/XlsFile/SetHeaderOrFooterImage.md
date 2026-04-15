---
uid: XlsFile.SetHeaderOrFooterImage
description: XlsFile.SetHeaderOrFooterImage
---

# XlsFile\.SetHeaderOrFooterImage Method

This method sets the image associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [ExcelFile.PageHeader](../../FlexCel.Core/ExcelFile/PageHeader.md) and [ExcelFile.PageFooter](../../FlexCel.Core/ExcelFile/PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.
ALSO, NOTE that only setting the image will not display it\. You need to write &amp;G in  the corresponding [ExcelFile.PageHeader](../../FlexCel.Core/ExcelFile/PageHeader.md) or [ExcelFile.PageFooter](../../FlexCel.Core/ExcelFile/PageFooter.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetHeaderOrFooterImage(<a href="../../FlexCel.Core/THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../../FlexCel.Core/THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, Byte[] data, <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imageType, <a href="../../FlexCel.Core/THeaderOrFooterImageProperties/index.md">THeaderOrFooterImageProperties</a> properties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooterKind.md)|Type of page for which we want to set the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../../FlexCel.Core/THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../../FlexCel.Core/THeaderAndFooterPos.md)|Section of the header or footer for which we want to set the image\.|
||**data**|Byte\[\]|Image data\.|
||**imageType**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|The image type for the data sent\. \(If it is a bmp, jpg or other\)|
||**properties**|[THeaderOrFooter&#8203;Image&#8203;Properties](../../FlexCel.Core/THeaderOrFooterImageProperties/index.md)|Image size\.|


## See also

* [XlsFile](../XlsFile/index.md)

