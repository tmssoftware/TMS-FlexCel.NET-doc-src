---
uid: TClientAnchor.CalcImageCoords
description: TClientAnchor.CalcImageCoords
---

# TClientAnchor\.CalcImageCoords Method

## Overloads

* [TClientAnchor\.CalcImageCoords\(Double, Double, IRowColSize\)](#tclientanchorcalcimagecoordsdouble-double-irowcolsize)
* [TClientAnchor\.CalcImageCoords\(Double, Double, Double, Double, IRowColSize\)](#tclientanchorcalcimagecoordsdouble-double-double-double-irowcolsize)

# TClientAnchor\.CalcImageCoords\(Double, Double, IRowColSize\)
Calculates the width and height of the image in resolution\-independent\-pixels \(1/96 of an inch\)\. MAKE SURE THE ACTIVESHEET IN WORKBOOK IS THE CORRECT ONE\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CalcImageCoords(ref Double height, ref Double width, <a href="../IRowColSize/index.md">IRowColSize</a> Workbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
|ref|**height**|Double|Will return the height of the object\.|
|ref|**width**|Double|Will return the width of the object\.|
||**Workbook**|[IRowColSize](../IRowColSize/index.md)|Workbook used to know the column widths and row heights\.|


## See also

* [TClientAnchor](../TClientAnchor/index.md)

# TClientAnchor\.CalcImageCoords\(Double, Double, Double, Double, IRowColSize\)
Calculates the width and height of the image in resolution\-independent\-pixels \(1/96 of an inch\)\. MAKE SURE THE ACTIVESHEET IN WORKBOOK IS THE CORRECT ONE\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void CalcImageCoords(out Double top, out Double left, out Double height, out Double width, <a href="../IRowColSize/index.md">IRowColSize</a> Workbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
|out|**top**|Double|Will return the top position of the start of the object in resolution\-independent\-pixels \(1/96 of an inch\)\.|
|out|**left**|Double|Will return the left position of the start of the object in resolution\-independent\-pixels \(1/96 of an inch\)\.|
|out|**height**|Double|Will return the height of the object\.|
|out|**width**|Double|Will return the width of the object\.|
||**Workbook**|[IRowColSize](../IRowColSize/index.md)|Workbook used to know the column widths and row heights\.|


## See also

* [TClientAnchor](../TClientAnchor/index.md)

