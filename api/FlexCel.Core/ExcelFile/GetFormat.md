---
uid: ExcelFile.GetFormat
description: ExcelFile.GetFormat
---

# ExcelFile\.GetFormat Method

Returns the format definition for a given format index\. **Note that this method will only return Cell formats\. If you want to read a Style format, use [GetStyle\(Int32\)](GetStyle.md#excelfilegetstyleint32)**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TFlxFormat/index.md">TFlxFormat</a> GetFormat(Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**XF**|Int32|Format index 0\-Based|


## Returns

Format definition

## See also

* [ExcelFile](../ExcelFile/index.md)

