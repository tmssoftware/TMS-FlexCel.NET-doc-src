---
uid: XlsFile.GetFormat
description: XlsFile.GetFormat
---

# XlsFile\.GetFormat Method

Returns the format definition for a given format index\. **Note that this method will only return Cell formats\. If you want to read a Style format, use [ExcelFile.GetStyle\(Int32\)](../../FlexCel.Core/ExcelFile/GetStyle.md#excelfilegetstyleint32)**

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TFlxFormat/index.md">TFlxFormat</a> GetFormat(Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**XF**|Int32|Format index 0\-Based|


## Returns

Format definition

## See also

* [XlsFile](../XlsFile/index.md)

