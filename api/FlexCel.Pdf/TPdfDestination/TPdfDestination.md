---
uid: TPdfDestination.TPdfDestination
description: TPdfDestination.TPdfDestination
---

# TPdfDestination\.TPdfDestination Constructor

## Overloads

* [TPdfDestination\.TPdfDestination\(Int32\)](#tpdfdestinationtpdfdestinationint32)
* [TPdfDestination\.TPdfDestination\(Int32, TZoomOptions\)](#tpdfdestinationtpdfdestinationint32-tzoomoptions)
* [TPdfDestination\.TPdfDestination\(Int32, Double, Double, Double\)](#tpdfdestinationtpdfdestinationint32-double-double-double)

# TPdfDestination\.TPdfDestination\(Int32\)
Creates a new TPdfDestination instance\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfDestination(Int32 aPageNumber)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPageNumber**|Int32|Page where the destination points to\. \(1 based\)|


## See also

* [TPdfDestination](../TPdfDestination/index.md)

# TPdfDestination\.TPdfDestination\(Int32, TZoomOptions\)
Creates a new TPdfDestination instance\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfDestination(Int32 aPageNumber, <a href="../TZoomOptions.md">TZoomOptions</a> aZoomOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPageNumber**|Int32|Page where the destination points to\. \(1 based\)|
||**aZoomOptions**|[TZoomOptions](../TZoomOptions.md)|Zoom options for this destination\.|


## See also

* [TPdfDestination](../TPdfDestination/index.md)

# TPdfDestination\.TPdfDestination\(Int32, Double, Double, Double\)
Creates a new TPdfDestination instance with ZoomOptions = Zoom and the needed parameters\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfDestination(Int32 aPageNumber, Double aX, Double aY, Double aZoom)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPageNumber**|Int32|Page where the destination points to\. \(1 based\)|
||**aX**|Double|X offset in points from the left\.|
||**aY**|Double|Y offset in points from the top\.|
||**aZoom**|Double|Zoom to display in the destination\.|


## See also

* [TPdfDestination](../TPdfDestination/index.md)

