---
uid: TDrawingTextProperties
description: TDrawingTextProperties
---

# TDrawingTextProperties Structure

Properties of a text run inside a drawing\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDrawingTextProperties</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDrawingText&#8203;Properties](TDrawingTextProperties.md)|**Overloaded<br />**  [TDrawingTextProperties\(TFillStyle, TDrawingTextAttributes\)](TDrawingTextProperties.md#tdrawingtextpropertiestdrawingtextpropertiestfillstyle-tdrawingtextattributes)<br />  [TDrawingTextProperties\(TFillStyle, TLineStyle, TEffectProperties, Nullable\<TDrawingColor>, TDrawingUnderline, Nullable\<TThemeTextFont>, Nullable\<TThemeTextFont>, Nullable\<TThemeTextFont>, Nullable\<TThemeTextFont>, TDrawingHyperlink, TDrawingHyperlink, Boolean, TDrawingTextAttributes\)](TDrawingTextProperties.md#tdrawingtextpropertiestdrawingtextpropertiestfillstyle-tlinestyle-teffectproperties-nullabletdrawingcolor-tdrawingunderline-nullabletthemetextfont-nullabletthemetextfont-nullabletthemetextfont-nullabletthemetextfont-tdrawinghyperlink-tdrawinghyperlink-boolean-tdrawingtextattributes)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both strings are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if both instances have the same string and formatting\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true is an object is bigger than the other\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true is an object is less than the other\.<br />|


## Properties

|Name|Description|
|---|---|
|[Attributes](Attributes.md)|Group of simple attributes applied to the text run\.<br />|
|[ComplexScript](ComplexScript.md)|This element specifies that a complex script font be used for a specific run of text\. This font is specified with a  typeface attribute much like the others but is specifically classified as a complex script font\.<br />|
|[EastAsian](EastAsian.md)|This element specifies that an East Asian font be used for a specific run of text\. This font is specified with a  typeface attribute much like the others but is specifically classified as an East Asian font\.<br />|
|[Effects](Effects.md)|Effects applied to the text\.<br />|
|[Empty](Empty.md)|Returns the text attributes with the default values\.<br />|
|[Fill](Fill.md)|Fill style for the text\.<br />|
|[Highlight](Highlight.md)|Highlight color that is present for a run of text\.<br />|
|[HyperlinkClick](HyperlinkClick.md)|Specifies the on\-click hyperlink information to be applied to a run of text\. When the hyperlink text is clicked the  link is fetched\.<br />|
|[HyperlinkMouseOver](HyperlinkMouseOver.md)|Specifies the mouse\-over hyperlink information to be applied to a run of text\. When the mouse is hovered over  this hyperlink text the link is fetched\.<br />|
|[IsEmpty](IsEmpty.md)|Returns true if no members are set\.<br />|
|[Latin](Latin.md)|This element specifies that a Latin font be used for a specific run of text\. This font is specified with a typeface  attribute much like the others but is specifically classified as a Latin font\.<br />|
|[Line](Line.md)|Line style for the text\.<br />|
|[RightToLeft](RightToLeft.md)|This element specifies whether the contents of this run shall have right\-to\-left characteristics\.<br />|
|[Symbol](Symbol.md)|This element specifies that a symbol script font be used for a specific run of text\. This font is specified with a  typeface attribute much like the others but is specifically classified as a symbol script font\.<br />|
|[Underline](Underline.md)|Underline fill for the text\.<br />|


