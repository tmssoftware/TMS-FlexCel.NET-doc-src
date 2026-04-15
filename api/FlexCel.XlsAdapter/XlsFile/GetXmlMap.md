---
uid: XlsFile.GetXmlMap
description: XlsFile.GetXmlMap
---

# XlsFile\.GetXmlMap Method

Returns the XML Maps in the file if it has any, or null if there are no XML Maps\. Note that the map returned  is a copy, so modifying it won't modify the map in the file\. To modify the map in the file you need to get it with [ExcelFile.GetXmlMap](../../FlexCel.Core/ExcelFile/GetXmlMap.md), modify it, then set it with [ExcelFile.SetXmlMap](../../FlexCel.Core/ExcelFile/SetXmlMap.md)

## Remarks

This method only works for xlsx/m files, not for xls\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TXmlMap/index.md">TXmlMap</a> GetXmlMap()</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

