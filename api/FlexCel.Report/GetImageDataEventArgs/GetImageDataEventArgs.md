---
uid: GetImageDataEventArgs.GetImageDataEventArgs
description: GetImageDataEventArgs.GetImageDataEventArgs
---

# GetImageDataEventArgs\.GetImageDataEventArgs Constructor

Creates a new Argument\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public GetImageDataEventArgs(<a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> aExcelFile, String aImageName, Byte[] aImageData, Double aHeight, Double aWidth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aExcelFile**|[ExcelFile](../../FlexCel.Core/ExcelFile/index.md)|The file we are processing\.|
||**aImageName**|String|The name of the image on the Excel sheet\. Use it to identify it\.|
||**aImageData**|Byte\[\]|The image data\.|
||**aHeight**|Double|The height of the image in pixels\. Change it to resize the image\.|
||**aWidth**|Double|The width of the image in pixels\. Change it to resize the image\.|


## See also

* [GetImageDataEventArgs](../GetImageDataEventArgs/index.md)

