---
uid: XlsFile.SetXmlMap
description: XlsFile.SetXmlMap
---

# XlsFile\.SetXmlMap Method

Sets the XML Maps in the file\. This is equivalent to going to the "Developer" tab in Excel and then clicking in  Source in the XML section\.

Set it to null to remove the XML Maps in the file\.


## Remarks

This method only works for xlsx/m files, not for xls\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetXmlMap(<a href="../../FlexCel.Core/TXmlMap/index.md">TXmlMap</a> map)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**map**|[TXmlMap](../../FlexCel.Core/TXmlMap/index.md)|Map that we wish to set\. Make it null to remove the maps in the file\.|


## See also

* [XlsFile](../XlsFile/index.md)

