---
uid: TLabColor
description: TLabColor
---

# TLabColor Structure

Implements a simple representation of a color in CIE\-L\*a\*b\* colorspace\. This colorspace is mostly used for finding distances between colors\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TLabColor</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TLabColor](TLabColor.md)|**Overloaded<br />**  [TLabColor\(TUIColor\)](TLabColor.md#tlabcolortlabcolortuicolor)<br />  [TLabColor\(Color\)](TLabColor.md#tlabcolortlabcolorcolor)<br />|


## Methods

|Name|Description|
|---|---|
|[CMCSquared](CMCSquared.md)|Returns the CMC color distance between this color and color2 \(distance returned is squared, so you need to get the sqrt if you want the real CMC value\)\. Note that CMC is not symmetric \(&#8203;Color1\.&#8203;CMC\(&#8203;Color2\) \!= Color2\.&#8203;CMC\(&#8203;Color1\)&#8203;, so this color is the one used as reference\.<br />|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is more than color, 0 if both colors are the same, and 1 if obj is less than color\.<br />|
|[DistanceSquared](DistanceSquared.md)|Returns the euclidean distance squared \(DeltaE CIE 1976 squared\) between this color and other color\.<br />|
|[Equals](Equals.md)|Returns true if both colors are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the color\.<br />|
|[ToColor](ToColor.md)|Returns a system color from this instance\. This method is only needed in Visual Basic, in C\# you can just assign the LabColor to the Color:[...[more]](ToColor.md)|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both colors are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TUIColor to TLabColor](op_Implicit.md#implicit-conversion-from-tuicolor-to-tlabcolor)<br />  [Implicit conversion from TLabColor to TUIColor](op_Implicit.md#implicit-conversion-from-tlabcolor-to-tuicolor)<br />  [Implicit conversion from Color to TLabColor](op_Implicit.md#implicit-conversion-from-color-to-tlabcolor)<br />  [Implicit conversion from TLabColor to Color](op_Implicit.md#implicit-conversion-from-tlabcolor-to-color)<br />|
|[Inequality](op_Inequality.md)|Returns true if both colors do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[a0](a0.md)|a\* component\.<br />|
|[B](B.md)|Blue component in the RGB space\.<br />|
|[b0](b0.md)|b\* component\.<br />|
|[G](G.md)|Green component in the RGB space\.<br />|
|[L0](L0.md)|L\* \(Lightness\) \(Between 0 and 100\)|
|[R](R.md)|Red component in the RGB space\.<br />|


