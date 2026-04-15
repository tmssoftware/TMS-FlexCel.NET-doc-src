---
uid: ExcelFile.GetHeaderOrFooterImage
description: ExcelFile.GetHeaderOrFooterImage
---

# ExcelFile\.GetHeaderOrFooterImage Method

## Overloads

* [ExcelFile\.GetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, TXlsImgType, Stream\)](#excelfilegetheaderorfooterimagetheaderandfooterkind-theaderandfooterpos-txlsimgtype-stream)
* [ExcelFile\.GetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, TXlsImgType\)](#excelfilegetheaderorfooterimagetheaderandfooterkind-theaderandfooterpos-txlsimgtype)

# ExcelFile\.GetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, TXlsImgType, Stream\)
This method returns the images associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [PageHeader](PageHeader.md) and [PageFooter](PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void GetHeaderOrFooterImage(<a href="../THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, ref <a href="../TXlsImgType.md">TXlsImgType</a> imageType, Stream outStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../THeaderAndFooterKind.md)|Type of page for which we want to retrieve the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../THeaderAndFooterPos.md)|Section of the header or footer for which we want to retrieve the image\.|
|ref|**imageType**|[TXlsImgType](../TXlsImgType.md)|**Returns** the image type for the data returned\. \(If it is a bmp, jpg or other\)|
||**outStream**|Stream|Stream where the image data will be copied\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, TXlsImgType\)
This method returns the images associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [PageHeader](PageHeader.md) and [PageFooter](PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Byte[] GetHeaderOrFooterImage(<a href="../THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, ref <a href="../TXlsImgType.md">TXlsImgType</a> imageType)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../THeaderAndFooterKind.md)|Type of page for which we want to retrieve the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../THeaderAndFooterPos.md)|Section of the header or footer for which we want to retrieve the image\.|
|ref|**imageType**|[TXlsImgType](../TXlsImgType.md)|**Returns** the image type for the data returned\. \(If it is a bmp, jpg or other\)|


## Returns

Bytes for the image\. Null if there is no image on this position\.

## See also

* [ExcelFile](../ExcelFile/index.md)

