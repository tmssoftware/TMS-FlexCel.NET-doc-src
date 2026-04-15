---
uid: TUIFont.CreateSimilarFont
description: TUIFont.CreateSimilarFont
---

# TUIFont\.CreateSimilarFont Method

Creates a font which is the most similar to the one you specify\. Some fonts don't have specific styles like italics or bold, if this is the case, this method will return the same font with a different style\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIFont/index.md">TUIFont</a> CreateSimilarFont(String FontName, Double FontSize, <a href="../TUIFontStyle.md">TUIFontStyle</a> FontStyle)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**FontName**|String|Name of the font we wish to create\.|
||**FontSize**|Double|Size in points of the font\.|
||**FontStyle**|[TUIFontStyle](../TUIFontStyle.md)|Style of the font\.|


## Returns

The font if it was possible to create it, or a similar one if it wasn't\.

## See also

* [TUIFont](../TUIFont/index.md)

