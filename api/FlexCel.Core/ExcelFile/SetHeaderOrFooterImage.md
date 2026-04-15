---
uid: ExcelFile.SetHeaderOrFooterImage
description: ExcelFile.SetHeaderOrFooterImage
---

# ExcelFile\.SetHeaderOrFooterImage Method

## Overloads

* [ExcelFile\.SetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, Byte\[\], THeaderOrFooterImageProperties\)](#excelfilesetheaderorfooterimagetheaderandfooterkind-theaderandfooterpos-byte-theaderorfooterimageproperties)
* [ExcelFile\.SetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, Byte\[\], TXlsImgType, THeaderOrFooterImageProperties\)](#excelfilesetheaderorfooterimagetheaderandfooterkind-theaderandfooterpos-byte-txlsimgtype-theaderorfooterimageproperties)

# ExcelFile\.SetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, Byte\[\], THeaderOrFooterImageProperties\)
This method sets the image associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [PageHeader](PageHeader.md) and [PageFooter](PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.
ALSO, NOTE that only setting the image will not display it\. You need to write &amp;G in  the corresponding [PageHeader](PageHeader.md) or [PageFooter](PageFooter.md) This methods will try to automatically guess/convert the image type of the data to the better fit\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetHeaderOrFooterImage(<a href="../THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, Byte[] data, <a href="../THeaderOrFooterImageProperties/index.md">THeaderOrFooterImageProperties</a> properties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../THeaderAndFooterKind.md)|Type of page for which we want to set the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../THeaderAndFooterPos.md)|Section of the header or footer for which we want to set the image\.|
||**data**|Byte\[\]|Image data\.|
||**properties**|[THeaderOrFooter&#8203;Image&#8203;Properties](../THeaderOrFooterImageProperties/index.md)|Image Size\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetHeaderOrFooterImage\(THeaderAndFooterKind, THeaderAndFooterPos, Byte\[\], TXlsImgType, THeaderOrFooterImageProperties\)
This method sets the image associated to a given section of the header or footer\.
There can be only one image per section, and you refer it from the header string  \(see [PageHeader](PageHeader.md) and [PageFooter](PageFooter.md)\) by writing &amp;G\.
NOTE THAT YOU CAN ONLY USE HEADER AND FOOTER GRAPHICS ON EXCEL XP AND NEWER\. Excel 2000 and 97 will still open the file, but they will show no graphics\.
ALSO, NOTE that only setting the image will not display it\. You need to write &amp;G in  the corresponding [PageHeader](PageHeader.md) or [PageFooter](PageFooter.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetHeaderOrFooterImage(<a href="../THeaderAndFooterKind.md">THeaderAndFooterKind</a> headerAndFooterKind, <a href="../THeaderAndFooterPos.md">THeaderAndFooterPos</a> section, Byte[] data, <a href="../TXlsImgType.md">TXlsImgType</a> imageType, <a href="../THeaderOrFooterImageProperties/index.md">THeaderOrFooterImageProperties</a> properties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**headerAndFooterKind**|[THeaderAndFooterKind](../THeaderAndFooterKind.md)|Type of page for which we want to set the image\. You will normally get this value from [THeaderAndFooter.GetHeaderAndFooterKind](../THeaderAndFooter/GetHeaderAndFooterKind.md)\.|
||**section**|[THeaderAndFooterPos](../THeaderAndFooterPos.md)|Section of the header or footer for which we want to set the image\.|
||**data**|Byte\[\]|Image data\.|
||**imageType**|[TXlsImgType](../TXlsImgType.md)|The image type for the data sent\. \(If it is a bmp, jpg or other\)|
||**properties**|[THeaderOrFooter&#8203;Image&#8203;Properties](../THeaderOrFooterImageProperties/index.md)|Image size\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

