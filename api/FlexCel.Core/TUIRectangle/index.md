---
uid: TUIRectangle
description: TUIRectangle
---

# TUIRectangle Structure

A platform independent rectangle\. Coordinates are floating point numbers\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TUIRectangle</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TUIRectangle](TUIRectangle.md)|Creates a new UIRectangle with the specified starting point, height and width\.<br />|


## Methods

|Name|Description|
|---|---|
|[Contains](Contains.md)|Returns true if point is inside the rectangle\.<br />|
|[FromLTRB](FromLTRB.md)|Creates a new rectangle with the specified coordinates\.<br />|
|[FullyInside](FullyInside.md)|Returns true if this rectangle is fully inside other\.<br />|
|[FullyOutside](FullyOutside.md)|Returns true if this rectangle is fully outside other\.<br />|
|[Inflate](Inflate.md)|**Overloaded<br />**  [Inflate\(Double, Double\)](Inflate.md#tuirectangleinflatedouble-double)<br />  [Inflate\(TUIRectangle, Double, Double\)](Inflate.md#tuirectangleinflatetuirectangle-double-double)<br />|
|[Intersect](Intersect.md)|Returns a rectangle which is the intersection of this one and the new one\.<br />|
|[MakePositive](MakePositive.md)|This method ensures both width adn height are positive\. If they are negative, X and Y are moved so the rectangle is the same but with positive dimensions\.<br />|
|[Offset](Offset.md)|Moves the rectangle by \(dx, dy\), keeping the with and height the same\.<br />|
|[ToString](ToString.md)|Returns a string with the rectangle's data\.<br />|
|[Union](Union.md)|Returns a new rectangle which contains both of the source rectangles\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TUIRectangle to RectangleF](op_Implicit.md#implicit-conversion-from-tuirectangle-to-rectanglef)<br />  [Implicit conversion from RectangleF to TUIRectangle](op_Implicit.md#implicit-conversion-from-rectanglef-to-tuirectangle)<br />|


## Properties

|Name|Description|
|---|---|
|[Bottom](Bottom.md)|Bottom coordinate\.<br />|
|[BottomRight](BottomRight.md)|Returns a TPointF with the Right and Bottom coordinates of the rectangle\.<br />|
|[Empty](Empty.md)|Returns a rectangle with X = 0, Y = 0, Width = 0 and Height = 0\.<br />|
|[Height](Height.md)|Height of the rectangle\.<br />|
|[Left](Left.md)|Left coordinate\. This is the same as [X](X.md), but it is readonly\. \(X is read write\)\.<br />|
|[Location](Location.md)|Returns a TPointF with the Left and Top coordinates of the rectangle\.<br />|
|[Right](Right.md)|Right coordinate\.<br />|
|[Top](Top.md)|Top coordinate\. This is the same as [Y](Y.md), but it is readonly\. \(Y is read write\)\.<br />|
|[Width](Width.md)|Width of the rectangle\.<br />|
|[X](X.md)|Left coordinate of the rectangle\.<br />|
|[Y](Y.md)|Top coordinate of the rectangle\.<br />|


