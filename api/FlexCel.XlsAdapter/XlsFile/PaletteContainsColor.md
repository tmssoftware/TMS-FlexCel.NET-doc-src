---
uid: XlsFile.PaletteContainsColor
description: XlsFile.PaletteContainsColor
---

# XlsFile\.PaletteContainsColor Method

Returns true if the internal color palette contains the exact specified color\. Note that Excel 2007 doesn't use the color palette, so this method is not needed there\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean PaletteContainsColor(<a href="../../FlexCel.Core/TExcelColor/index.md">TExcelColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TExcelColor](../../FlexCel.Core/TExcelColor/index.md)|Color to check\.|


## Returns

True if color is defined\.

## See also

* [XlsFile](../XlsFile/index.md)

