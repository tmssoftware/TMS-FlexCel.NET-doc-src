---
uid: XlsFile.ConvertExternalNamesToRefErrors
description: XlsFile.ConvertExternalNamesToRefErrors
---

# XlsFile\.ConvertExternalNamesToRefErrors Method

Use it to convert the external names in a sheet to \#REF\! \. It can be useful when you need to remove all external links in a file\.
NOTE: You will probably want to use [ExcelFile.ConvertFormulasToValues\(Boolean\)](../../FlexCel.Core/ExcelFile/ConvertFormulasToValues.md#excelfileconvertformulastovaluesboolean) too\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void ConvertExternalNamesToRefErrors(Boolean recalcBeforeConverting)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**recalcBeforeConverting**|Boolean|If true \(the default\), FlexCel will try to recalculate the file before converting the formulas\.<br />Use false when for any reason FlexCel can't recalculate the values \(for example if you have links to other files that don't exist anymore\)|


## See also

* [XlsFile](../XlsFile/index.md)

