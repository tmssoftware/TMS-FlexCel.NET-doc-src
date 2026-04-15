---
uid: TShapeOptionList
description: TShapeOptionList
---

# TShapeOptionList Class

This class holds a list of key/values pairs specifying the options for a shape\.
To Get a value from it, use: ShapeOptionList\[TShapeOption\.xxx\];

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TShapeOptionList: IEnumerable, ICloneable, IEnumerable&lt;<a href="../TShapeOption.md">TShapeOption</a>&gt;</code></pre>

## Methods

|Name|Description|
|---|---|
|[As1616](As1616.md)|Returns a double \(Expressed as 16\.16\) property if it exists, otherwise the default value\.<br />|
|[AsBool](AsBool.md)|**Overloaded<br />**  [AsBool\(TShapeOption, Boolean\)](AsBool.md#tshapeoptionlistasbooltshapeoption-boolean)<br />  [AsBool\(TShapeOption, Boolean, Int32\)](AsBool.md#tshapeoptionlistasbooltshapeoption-boolean-int32)<br />|
|[AsByteArray](AsByteArray.md)|Returns a byte array property if it exists, otherwise null\.<br />|
|[AsHyperLink](AsHyperLink.md)|**Overloaded<br />**  [AsHyperLink\(TShapeOption, TDrawingHyperlink\)](AsHyperLink.md#tshapeoptionlistashyperlinktshapeoption-tdrawinghyperlink)<br />  [AsHyperLink\(ExcelFile, TShapeOption, TDrawingHyperlink\)](AsHyperLink.md#tshapeoptionlistashyperlinkexcelfile-tshapeoption-tdrawinghyperlink)<br />|
|[AsImage](AsImage.md)|Returns a byte array with the image if it exists, otherwise null\.<br />Note that for SVG images, xlsx files store both a PNG and SVG image\. In those cases, for backward compatibility reasons, this method will return the PNG image\. To get the SVG, call [AsImageAlternate](AsImageAlternate.md)|
|[AsImageAlternate](AsImageAlternate.md)|Returns a byte array with the image if it exists, otherwise null\.<br />Note that for SVG images, xlsx files store both a PNG and SVG image\. In those cases, this method will return the SVG image\. To get the PNG, call [AsImage](AsImage.md)|
|[AsInt32](AsInt32.md)|Returns a long property if it exists, otherwise the default value\. Note: This method will return negative numbers if the number is bigger than 65536\.<br />|
|[AsLong](AsLong.md)|Returns a long property if it exists, otherwise the default value\. Note: This method will always assume a positive number\.<br />To get a signed int, use [AsSignedLong](AsSignedLong.md)|
|[AsSignedLong](AsSignedLong.md)|Returns a long property if it exists, otherwise the default value\. Note: This method will return negative numbers if the number is bigger than 65536\.<br />To get an unsigned int, use [AsLong](AsLong.md)|
|[AsUnicodeString](AsUnicodeString.md)|Returns an unicode property if it exists, otherwise the default value\.<br />|
|[CalcBoolKey](CalcBoolKey.md)|Returns the position of a boolean in a set\. This is an advanced method and should normally not be used\.<br />|
|[Clone](Clone.md)|Creates a deep copy of the object\.<br />|
|[Equals](Equals.md)|Returns true if 2 instances of this class have the same values\.<br />|
|[GetEnumerator](GetEnumerator.md)|Gets the enumerator for this class\.<br />|
|[GetGradientStopAlpha](GetGradientStopAlpha.md)|Returns a list of individual alpha values for the stops of a gradient\. This is not available in xls files, only xlsx\.<br />The alpha values determine the opacity of each stop, with 0 being completely transparent and 255 being completely opaque\.<br />This value might be null if there is no gradient in the pattern, or if the individual stops don't have a defined alpha\.<br />|
|[GetHashCode](GetHashCode.md)|Hashcode for the object\.<br />|
|[SetBytes](SetBytes.md)|Sets a property with arbitrary bytes\.<br />|
|[SetImage](SetImage.md)|Sets a property with the bytes of an image\.<br />|
|[SetValue](SetValue.md)|**Overloaded<br />**  [SetValue\(TShapeOption, Double\)](SetValue.md#tshapeoptionlistsetvaluetshapeoption-double)<br />  [SetValue\(TShapeOption, Boolean\)](SetValue.md#tshapeoptionlistsetvaluetshapeoption-boolean)<br />  [SetValue\(TShapeOption, TDrawingHyperlink\)](SetValue.md#tshapeoptionlistsetvaluetshapeoption-tdrawinghyperlink)<br />  [SetValue\(TShapeOption, String\)](SetValue.md#tshapeoptionlistsetvaluetshapeoption-string)<br />|
|[ShapeOptionType](ShapeOptionType.md)|Returns the type of property that a specific shape option is\.<br />|


## Properties

|Name|Description|
|---|---|
|[Keys](Keys.md)|A list of the shape options in the list\.<br />|


