---
uid: TScRGBColor
description: TScRGBColor
---

# TScRGBColor Structure

Implements a simple representation of a color in scRGB colorspace\. Components are doubles going from 0 to 1\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TScRGBColor</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TScRGBColor](TScRGBColor.md)|**Overloaded<br />**  [TScRGBColor\(TUIColor\)](TScRGBColor.md#tscrgbcolortscrgbcolortuicolor)<br />  [TScRGBColor\(Color\)](TScRGBColor.md#tscrgbcolortscrgbcolorcolor)<br />  [TScRGBColor\(Double, Double, Double\)](TScRGBColor.md#tscrgbcolortscrgbcolordouble-double-double)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is more than color, 0 if both colors are the same, and 1 if obj is less than color\.<br />|
|[Equals](Equals.md)|Returns true if both colors are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the color\.<br />|
|[RGBtoSRGB](RGBtoSRGB.md)|Converts a RGB value to sRGB using a gamma of 2\.2|
|[SRGBtoRGB](SRGBtoRGB.md)|Converts a sRGB value to RGB using a gamma of 2\.2|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both colors are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TUIColor to TScRGBColor](op_Implicit.md#implicit-conversion-from-tuicolor-to-tscrgbcolor)<br />  [Implicit conversion from TScRGBColor to TUIColor](op_Implicit.md#implicit-conversion-from-tscrgbcolor-to-tuicolor)<br />  [Implicit conversion from Color to TScRGBColor](op_Implicit.md#implicit-conversion-from-color-to-tscrgbcolor)<br />  [Implicit conversion from TScRGBColor to Color](op_Implicit.md#implicit-conversion-from-tscrgbcolor-to-color)<br />|
|[Inequality](op_Inequality.md)|Returns true if both colors do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[B](B.md)|Blue component in the RGB space\. \(0\-255\)|
|[Empty](Empty.md)|Returns an empty color\.<br />|
|[G](G.md)|Green component in the RGB space\. \(0\-255\)|
|[R](R.md)|Red component in the RGB space\. \(0\-255\)|
|[ScB](ScB.md)|ScBlue component\. \(between 0 and 1\)|
|[ScG](ScG.md)|ScGreen component\. \(between 0 and 1\)|
|[ScR](ScR.md)|ScRed component\. \(between 0 and 1\)|


