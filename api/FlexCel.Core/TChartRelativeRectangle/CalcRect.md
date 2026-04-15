---
uid: TChartRelativeRectangle.CalcRect
description: TChartRelativeRectangle.CalcRect
---

# TChartRelativeRectangle\.CalcRect Method

## Overloads

* [TChartRelativeRectangle\.CalcRect\(TPointF, TUIRectangle\)](#tchartrelativerectanglecalcrecttpointf-tuirectangle)
* [TChartRelativeRectangle\.CalcRect\(TPointF, TUIRectangle, Double, Double\)](#tchartrelativerectanglecalcrecttpointf-tuirectangle-double-double)

# TChartRelativeRectangle\.CalcRect\(TPointF, TUIRectangle\)
Calculates the dimension of the rectangle given the parent rectangle\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIRectangle/index.md">TUIRectangle</a> CalcRect(<a href="../TPointF/index.md">TPointF</a> Point, <a href="../TUIRectangle/index.md">TUIRectangle</a> Coords)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Point**|[TPointF](../TPointF/index.md)|Point with the default position to be used by the parent\. When mode is not factor, it is not used\.|
||**Coords**|[TUIRectangle](../TUIRectangle/index.md)|Parent rectangle coordinates\.|


## See also

* [TChartRelativeRectangle](../TChartRelativeRectangle/index.md)

# TChartRelativeRectangle\.CalcRect\(TPointF, TUIRectangle, Double, Double\)
Calculates the absolute rectangle given the parent rectangle\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIRectangle/index.md">TUIRectangle</a> CalcRect(<a href="../TPointF/index.md">TPointF</a> Point, <a href="../TUIRectangle/index.md">TUIRectangle</a> Coords, Double XDir, Double YDir)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Point**|[TPointF](../TPointF/index.md)|Point with the default position to be used by the parent\. When mode is not factor, it is not used\.|
||**Coords**|[TUIRectangle](../TUIRectangle/index.md)|Parent rectangle coordinates\.|
||**XDir**|Double|Set it to \-1 to reverse the x direction, or to 1 to keep it normal\.|
||**YDir**|Double|Set it to \-1 to reverse the y direction, or to 1 to keep it normal\.|


## See also

* [TChartRelativeRectangle](../TChartRelativeRectangle/index.md)

