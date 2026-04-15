---
uid: TExcelColor.ToColor
description: TExcelColor.ToColor
---

# TExcelColor\.ToColor Method

## Overloads

* [TExcelColor\.ToColor\(IFlexCelPalette\)](#texcelcolortocoloriflexcelpalette)
* [TExcelColor\.ToColor\(IFlexCelPalette, TUIColor\)](#texcelcolortocoloriflexcelpalette-tuicolor)

# TExcelColor\.ToColor\(IFlexCelPalette\)
Returns the value of this class as a system color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIColor/index.md">TUIColor</a> ToColor(<a href="../IFlexCelPalette/index.md">IFlexCelPalette</a> Xls)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Xls**|[IFlexCelPalette](../IFlexCelPalette/index.md)|Excel file containing the themes and palettes for the color indexes\.|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.ToColor\(IFlexCelPalette, TUIColor\)
Returns the value of this class as a system color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIColor/index.md">TUIColor</a> ToColor(<a href="../IFlexCelPalette/index.md">IFlexCelPalette</a> xls, <a href="../TUIColor/index.md">TUIColor</a> automaticColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[IFlexCelPalette](../IFlexCelPalette/index.md)|Excel file containing the themes and palettes for the color indexes\.|
||**automaticColor**|[TUIColor](../TUIColor/index.md)|Color to be returned if this structure has an automatic color\.|


## See also

* [TExcelColor](../TExcelColor/index.md)

