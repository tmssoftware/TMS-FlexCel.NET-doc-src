---
uid: XlsFile.GetBuiltInStyleName
description: XlsFile.GetBuiltInStyleName
---

# XlsFile\.GetBuiltInStyleName Method

Returns the name for a built\-in style\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String GetBuiltInStyleName(<a href="../../FlexCel.Core/TBuiltInStyle.md">TBuiltInStyle</a> style, Int32 level)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**style**|[TBuiltInStyle](../../FlexCel.Core/TBuiltInStyle.md)|Style you want find out the name\.|
||**level**|Int32|Used only if style is [TBuiltInStyle.RowLevel](../../FlexCel.Core/TBuiltInStyle.md) or [TBuiltInStyle.ColLevel](../../FlexCel.Core/TBuiltInStyle.md)\. It specifies the level of the outline, and must be a number between 1 and 7\. Keep it 0 for all other styles\.|


## Returns

The name for the Built in style\.

## See also

* [XlsFile](../XlsFile/index.md)

