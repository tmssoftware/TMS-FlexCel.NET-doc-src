---
uid: TDrawingRichString.FirstRun
description: TDrawingRichString.FirstRun
---

# TDrawingRichString\.FirstRun Method

Returns the first run of the text\. Note that an empty TDrawingRichText can have a run anyway, while a TRichString can't\.
If there is no first run, the returned value will have a a negative FirstChar\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRTFRun/index.md">TRTFRun</a> FirstRun(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeFont/index.md">TShapeFont</a> ShapeThemeFont, <a href="../TFlxChartFont/index.md">TFlxChartFont</a> DefFont)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)||
||**ShapeThemeFont**|[TShapeFont](../TShapeFont/index.md)||
||**DefFont**|[TFlxChartFont](../TFlxChartFont/index.md)||


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

