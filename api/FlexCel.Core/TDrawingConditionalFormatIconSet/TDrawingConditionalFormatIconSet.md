---
uid: TDrawingConditionalFormatIconSet.TDrawingConditionalFormatIconSet
description: TDrawingConditionalFormatIconSet.TDrawingConditionalFormatIconSet
---

# TDrawingConditionalFormatIconSet\.TDrawingConditionalFormatIconSet Constructor

Creates a new struct and initializes the data\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TDrawingConditionalFormatIconSet(Boolean aHasIcon, <a href="../TConditionalFormatCustomIconDef/index.md">TConditionalFormatCustomIconDef</a> aIcon, Boolean aHideValues)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aHasIcon**|Boolean|If false, this cell doesn't have an icon and the Icon property will be ignored and set to TCondFmtIconSet\.None\.|
||**aIcon**|[TConditional&#8203;Format&#8203;Custom&#8203;IconDef](../TConditionalFormatCustomIconDef/index.md)|Icon that needs to be rendered in the cell\. It will be ignored if aHasIcon is false\.|
||**aHideValues**|Boolean|If true, the text in the cell won't be shown\.|


## See also

* [TDrawingConditionalFormatIconSet](../TDrawingConditionalFormatIconSet/index.md)

