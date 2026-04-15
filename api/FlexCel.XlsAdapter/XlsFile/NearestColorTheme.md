---
uid: XlsFile.NearestColorTheme
description: XlsFile.NearestColorTheme
---

# XlsFile\.NearestColorTheme Method

Returns the most similar entry on the theme palette for a given color\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TThemeColor.md">TThemeColor</a> NearestColorTheme(<a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> value, out Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color we want to use\.|
|out|**tint**|Double|Returns the tint to apply to the theme color\.|


## Returns

Most similar color on the theme palette\.

## See also

* [XlsFile](../XlsFile/index.md)

