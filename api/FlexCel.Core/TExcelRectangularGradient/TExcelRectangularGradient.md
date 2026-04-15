---
uid: TExcelRectangularGradient.TExcelRectangularGradient
description: TExcelRectangularGradient.TExcelRectangularGradient
---

# TExcelRectangularGradient\.TExcelRectangularGradient Constructor

## Overloads

* [TExcelRectangularGradient\.TExcelRectangularGradient](#texcelrectangulargradienttexcelrectangulargradient)
* [TExcelRectangularGradient\.TExcelRectangularGradient\(TGradientStop\[\], Double, Double, Double, Double\)](#texcelrectangulargradienttexcelrectangulargradienttgradientstop-double-double-double-double)

# TExcelRectangularGradient\.TExcelRectangularGradient
Creates a new TExcelRectangularGradient class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TExcelRectangularGradient()</code></pre>

## See also

* [TExcelRectangularGradient](../TExcelRectangularGradient/index.md)

# TExcelRectangularGradient\.TExcelRectangularGradient\(TGradientStop\[\], Double, Double, Double, Double\)
Creates a new rectangular gradient\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TExcelRectangularGradient(<a href="../TGradientStop/index.md">TGradientStop</a>[] aStops, Double aTop, Double aLeft, Double aBottom, Double aRight)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStops**|[TGradientStop](../TGradientStop/index.md)\[\]|Gradient stops\.|
||**aTop**|Double|Top coordinate for the gradient\. This value must be between 0 and 1, and specifies in percent where the first color of the gradient will be placed\.|
||**aLeft**|Double|Left coordinate for the gradient\. This value must be between 0 and 1, and specifies in percent where the first color of the gradient will be placed\.|
||**aBottom**|Double|Bottom coordinate for the gradient\. This value must be between 0 and 1, and specifies in percent where the last color of the gradient will be placed\.|
||**aRight**|Double|Right coordinate for the gradient\. This value must be between 0 and 1, and specifies in percent where the last color of the gradient will be placed\.|


## See also

* [TExcelRectangularGradient](../TExcelRectangularGradient/index.md)

