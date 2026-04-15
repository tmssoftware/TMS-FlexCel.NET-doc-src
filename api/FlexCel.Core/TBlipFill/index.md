---
uid: TBlipFill
description: TBlipFill
---

# TBlipFill Class

Shapes are filled with an image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TBlipFill: <a href="../TFillStyle/index.md">TFillStyle</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TBlipFill](TBlipFill.md)|Creates a new Image fill\.<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both objects are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if this instance has the same data as the object obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object|


## Properties

|Name|Description|
|---|---|
|[Blip](Blip.md)|Picture and properties used in the Blip fill\.<br />|
|[Dpi](Dpi.md)|Specifies the DPI \(dots per inch\) used to calculate the size of the blip\. If not present or zero, the DPI in the blip is used\.<br />|
|[FillMode](FillMode.md)|Specifies how the blip will be applied to the fill, either by stretching it to cover all the surface, of by tiling it\.<br />|
|[RotateWithShape](RotateWithShape.md)|Specifies that the fill should rotate with the shape\.<br />|
|[SourceRect](SourceRect.md)|This element specifies the portion of the blip used for the fill\.<br />Each edge of the source rectangle is defined by a percentage offset from the corresponding edge of the  bounding box\.  A positive percentage specifies an inset, while a negative percentage specifies an outset\.<br />For example, a left offset of 25% specifies that the left edge of the source rectangle is located to the right of the  bounding box's left edge by an amount equal to 25% of the bounding box's width\.<br />|


