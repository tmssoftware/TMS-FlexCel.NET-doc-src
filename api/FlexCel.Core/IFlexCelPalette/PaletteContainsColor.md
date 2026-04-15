---
uid: IFlexCelPalette.PaletteContainsColor
description: IFlexCelPalette.PaletteContainsColor
---

# IFlexCelPalette\.PaletteContainsColor Method

Returns true if the internal color palette contains the exact specified color\. Note that Excel 2007 doesn't use the color palette, so this method is not needed there\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean PaletteContainsColor(<a href="../TExcelColor/index.md">TExcelColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TExcelColor](../TExcelColor/index.md)|Color to check\.|


## Returns

True if color is defined\.

## See also

* [IFlexCelPalette](../IFlexCelPalette/index.md)

