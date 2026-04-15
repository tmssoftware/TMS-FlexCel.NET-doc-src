---
uid: TDrawingColor.GetComponents
description: TDrawingColor.GetComponents
---

# TDrawingColor\.GetComponents Method

Returns R, G and B components of the color\. If this is a theme or indexed color, it will be converted to RGB before getting the components\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void GetComponents(<a href="../ExcelFile/index.md">ExcelFile</a> xls, out Byte R, out Byte G, out Byte B)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile that will be used to know the palette and themes of the file for indexed/themed colors\.|
|out|**R**|Byte|Returns the red component of the color\.|
|out|**G**|Byte|Returns the green component of the color\.|
|out|**B**|Byte|Returns the blue component of the color\.|


## See also

* [TDrawingColor](../TDrawingColor/index.md)

