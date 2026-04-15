---
uid: ExcelFile.ConvertExternalNamesToRefErrors
description: ExcelFile.ConvertExternalNamesToRefErrors
---

# ExcelFile\.ConvertExternalNamesToRefErrors Method

## Overloads

* [ExcelFile\.ConvertExternalNamesToRefErrors](#excelfileconvertexternalnamestoreferrors)
* [ExcelFile\.ConvertExternalNamesToRefErrors\(Boolean\)](#excelfileconvertexternalnamestoreferrorsboolean)

# ExcelFile\.ConvertExternalNamesToRefErrors
Use it to convert the external names in a sheet to \#REF\! \. It can be useful when you need to remove all external links in a file\.
NOTE: You will probably want to use [ConvertFormulasToValues\(Boolean\)](ConvertFormulasToValues.md#excelfileconvertformulastovaluesboolean) too\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void ConvertExternalNamesToRefErrors()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.ConvertExternalNamesToRefErrors\(Boolean\)
Use it to convert the external names in a sheet to \#REF\! \. It can be useful when you need to remove all external links in a file\.
NOTE: You will probably want to use [ConvertFormulasToValues\(Boolean\)](ConvertFormulasToValues.md#excelfileconvertformulastovaluesboolean) too\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void ConvertExternalNamesToRefErrors(Boolean recalcBeforeConverting)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**recalcBeforeConverting**|Boolean|If true \(the default\), FlexCel will try to recalculate the file before converting the formulas\.<br />Use false when for any reason FlexCel can't recalculate the values \(for example if you have links to other files that don't exist anymore\)|


## See also

* [ExcelFile](../ExcelFile/index.md)

