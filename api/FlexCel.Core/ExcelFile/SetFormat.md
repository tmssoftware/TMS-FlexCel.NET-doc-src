---
uid: ExcelFile.SetFormat
description: ExcelFile.SetFormat
---

# ExcelFile\.SetFormat Method

Sets the font definition for a given format index\. Normally it is of not use, \(you should use AddFont or AddFormat instead\) but could be used to change the default format\. \(using SetFormat\(0, fmt\); \)\. This method will change style XFs and CellXfs, depending if aFormat  is a StyleXF or a CellXF\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetFormat(Int32 formatIndex, <a href="../TFlxFormat/index.md">TFlxFormat</a> aFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**formatIndex**|Int32|Format index\. 0\-based|
||**aFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format definition|


## See also

* [ExcelFile](../ExcelFile/index.md)

