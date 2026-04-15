---
uid: XlsxChart.GetObjectProperties
description: XlsxChart.GetObjectProperties
---

# XlsxChart\.GetObjectProperties Method

An object embedded inside a chart\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> GetObjectProperties(Int32 objectIndex, Boolean GetShapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object, between 1 and [ExcelChart.ObjectCount](../../FlexCel.Core/ExcelChart/ObjectCount.md)|
||**GetShapeOptions**|Boolean|When true, shape options will be retrieved\. As this can be a slow operation, only specify true when you really need those options\.|


## Returns

The properties for the embedded object\.

## See also

* [XlsxChart](../XlsxChart/index.md)

