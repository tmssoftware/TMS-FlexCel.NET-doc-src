---
uid: XlsFile.SetColorPalette
description: XlsFile.SetColorPalette
---

# XlsFile\.SetColorPalette Method

Changes a color on the Excel color palette\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColorPalette(Int32 index, <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the entry to change\. Must be 1\<=indexlt;=[ExcelFile.ColorPaletteCount](../../FlexCel.Core/ExcelFile/ColorPaletteCount.md)|
||**value**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color to set\.|


## See also

* [XlsFile](../XlsFile/index.md)

