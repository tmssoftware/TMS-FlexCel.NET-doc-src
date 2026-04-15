---
uid: ExcelFile.GetXmlMap
description: ExcelFile.GetXmlMap
---

# ExcelFile\.GetXmlMap Method

Returns the XML Maps in the file if it has any, or null if there are no XML Maps\. Note that the map returned  is a copy, so modifying it won't modify the map in the file\. To modify the map in the file you need to get it with [GetXmlMap](GetXmlMap.md), modify it, then set it with [SetXmlMap](SetXmlMap.md)

## Remarks

This method only works for xlsx/m files, not for xls\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TXmlMap/index.md">TXmlMap</a> GetXmlMap()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

