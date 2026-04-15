---
uid: THSLColor
description: THSLColor
---

# THSLColor Structure

Implements a simple representation of a color in Hue/Saturation/Lum colorspace\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct THSLColor</code></pre>

## Constructors

|Name|Description|
|---|---|
|[THSLColor](THSLColor.md)|**Overloaded<br />**  [THSLColor\(TUIColor\)](THSLColor.md#thslcolorthslcolortuicolor)<br />  [THSLColor\(Color\)](THSLColor.md#thslcolorthslcolorcolor)<br />  [THSLColor\(Double, Double, Double\)](THSLColor.md#thslcolorthslcolordouble-double-double)<br />|


## Methods

|Name|Description|
|---|---|
|[ApplyTint](ApplyTint.md)|This method returns the brightness that results from applying tint to brightness\.<br />|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is more than color, 0 if both colors are the same, and 1 if obj is less than color\.<br />|
|[DistanceSquared](DistanceSquared.md)|Returns the distance between 2 colors\. Not that this is not the euclidean distance, but a distance calculated to improve Hue matching\.<br />When converting cell colors, we try to preserve hues, so even a very pale red cell will be converted to bright red and not white or a very pale blue\.<br />This make it different from standard color matching as is done when adjusting images to a color palette, and where hue is not as important as here\.<br />|
|[Equals](Equals.md)|Returns true if both colors are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the color\.<br />|
|[GetTint](GetTint.md)|Returns the tint needed to go from originalBrightness to newBrightness\.<br />A tint of 0 means no change \(OriginalBrightness == NewBrightness\), a tint of \-1 means NewBrightness = 0, and a tint of 1 means NewBrightness = 1\. So this method just does a simple interpolation to find out the needed tint\.<br /><br /><br /><br /><br />This method is the inverse of [ApplyTint](ApplyTint.md)|
|[ToColor](ToColor.md)|Returns a system color from this instance\. This method is only needed in Visual Basic, in C\# you can just assign the HslColor to the Color:[...[more]](ToColor.md)|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both colors are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TUIColor to THSLColor](op_Implicit.md#implicit-conversion-from-tuicolor-to-thslcolor)<br />  [Implicit conversion from THSLColor to TUIColor](op_Implicit.md#implicit-conversion-from-thslcolor-to-tuicolor)<br />  [Implicit conversion from Color to THSLColor](op_Implicit.md#implicit-conversion-from-color-to-thslcolor)<br />  [Implicit conversion from THSLColor to Color](op_Implicit.md#implicit-conversion-from-thslcolor-to-color)<br />|
|[Inequality](op_Inequality.md)|Returns true if both colors do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[B](B.md)|Blue component in the RGB space\.<br />|
|[Empty](Empty.md)|Returns an empty color\.<br />|
|[G](G.md)|Green component in the RGB space\.<br />|
|[Hue](Hue.md)|Color hue\. \(between 0 and 360\)|
|[Lum](Lum.md)|Color brightness\. \(between 0 and 1\)|
|[R](R.md)|Red component in the RGB space\.<br />|
|[Sat](Sat.md)|Color Saturation\. \(between 0 and 1\)|


