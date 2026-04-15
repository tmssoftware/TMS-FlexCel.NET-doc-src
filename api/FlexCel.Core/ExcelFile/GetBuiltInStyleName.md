---
uid: ExcelFile.GetBuiltInStyleName
description: ExcelFile.GetBuiltInStyleName
---

# ExcelFile\.GetBuiltInStyleName Method

Returns the name for a built\-in style\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetBuiltInStyleName(<a href="../TBuiltInStyle.md">TBuiltInStyle</a> style, Int32 level)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**style**|[TBuiltInStyle](../TBuiltInStyle.md)|Style you want find out the name\.|
||**level**|Int32|Used only if style is [TBuiltInStyle.RowLevel](../TBuiltInStyle.md) or [TBuiltInStyle.ColLevel](../TBuiltInStyle.md)\. It specifies the level of the outline, and must be a number between 1 and 7\. Keep it 0 for all other styles\.|


## Returns

The name for the Built in style\.

## See also

* [ExcelFile](../ExcelFile/index.md)

