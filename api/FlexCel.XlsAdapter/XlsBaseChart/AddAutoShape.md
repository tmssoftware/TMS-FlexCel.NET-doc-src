---
uid: XlsBaseChart.AddAutoShape
description: XlsBaseChart.AddAutoShape
---

# XlsBaseChart\.AddAutoShape Method

Adds an autoshape to an existing embedded chart\. Note that the coordinates for the shape are in chart coords, meaning that only row1, row2, col1 and col2 are used, and they represent the percentage in 1/4000 of the coordinate\.
So 0 means the top and left of the parent chart, and 4000 means the bottom and right of the parent chart\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddAutoShape(<a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> shapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**shapeOptions**|[TShapeProperties](../../FlexCel.Core/TShapeProperties/index.md)||


## Returns

The object index of the new shape\.

## See also

* [XlsBaseChart](../XlsBaseChart/index.md)

