---
uid: IFlexCelPalette.NearestColorTheme
description: IFlexCelPalette.NearestColorTheme
---

# IFlexCelPalette\.NearestColorTheme Method

Returns the most similar entry on the theme palette for a given color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TThemeColor.md">TThemeColor</a> NearestColorTheme(<a href="../TUIColor/index.md">TUIColor</a> value, out Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TUIColor](../TUIColor/index.md)|Color we want to use\.|
|out|**tint**|Double|Returns the tint to apply to the theme color\.|


## Returns

Most similar color on the theme palette\.

## See also

* [IFlexCelPalette](../IFlexCelPalette/index.md)

