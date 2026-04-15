---
uid: TUIRectangle.Inflate
description: TUIRectangle.Inflate
---

# TUIRectangle\.Inflate Method

## Overloads

* [TUIRectangle\.Inflate\(Double, Double\)](#tuirectangleinflatedouble-double)
* [TUIRectangle\.Inflate\(TUIRectangle, Double, Double\)](#tuirectangleinflatetuirectangle-double-double)

# TUIRectangle\.Inflate\(Double, Double\)
Subtracts dx from the left and adds dx to the right\. Subtracts dy from the top and adds dy to the bottom\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Inflate(Double dx, Double dy)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**dx**|Double|Value to inflate the rectangle in the x direction\.|
||**dy**|Double|Value to inflate the rectangle in the y direction\.|


## See also

* [TUIRectangle](../TUIRectangle/index.md)

# TUIRectangle\.Inflate\(TUIRectangle, Double, Double\)
Inflates the rectangle by \(dx, dy\)\. It is similar to the other inflate overload, but this is a static method, it won't modify a rectangle in place\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIRectangle/index.md">TUIRectangle</a> Inflate(<a href="../TUIRectangle/index.md">TUIRectangle</a> sourceRect, Double dx, Double dy)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceRect**|[TUIRectangle](../TUIRectangle/index.md)|Rectangle with the original coordinates\.|
||**dx**|Double|X offset to inflate\.|
||**dy**|Double|Y offset to inflate\.|


## See also

* [TUIRectangle](../TUIRectangle/index.md)

