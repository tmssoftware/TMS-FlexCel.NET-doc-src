---
uid: TDrawingColor
description: TDrawingColor
---

# TDrawingColor Structure

Represents a Color for a drawing or a theme\. Different from TExcelColor, this structure is defined in terms of DrawingML, not SpreadsheetML\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDrawingColor</code></pre>

## Methods

|Name|Description|
|---|---|
|[AddTransform](AddTransform.md)|Returns the DrawingColor that results of applying the transform to the existing DrawingColor\.<br />|
|[CompareTo](CompareTo.md)|**Overloaded<br />**  [CompareTo\(Object\)](CompareTo.md#tdrawingcolorcomparetoobject)<br />  [CompareTo\(TDrawingColor\)](CompareTo.md#tdrawingcolorcomparetotdrawingcolor)<br />|
|[Equals](Equals.md)|Returns true if both instances have the same color\.<br />|
|[FromColor](FromColor.md)|**Overloaded<br />**  [FromColor\(TUIColor\)](FromColor.md#tdrawingcolorfromcolortuicolor)<br />  [FromColor\(TExcelColor, IFlexCelPalette\)](FromColor.md#tdrawingcolorfromcolortexcelcolor-iflexcelpalette)<br />|
|[FromHSL](FromHSL.md)|Returns a color class with a specified HSL color\.<br />|
|[FromPreset](FromPreset.md)|Returns a color class with a specified preset color\.<br />|
|[FromRgb](FromRgb.md)|Returns a color from its byte components\.<br />|
|[FromScRgb](FromScRgb.md)|Returns a color class with a specified scRGB color\.<br />|
|[FromSystem](FromSystem.md)|Returns a color class with a specified system color\.<br />|
|[FromTheme](FromTheme.md)|Returns a color class with a specified themed color\.<br />|
|[GetColorTransform](GetColorTransform.md)|Returns an array with all the color transforms in this object\.<br />|
|[GetComponents](GetComponents.md)|Returns R, G and B components of the color\. If this is a theme or indexed color, it will be converted to RGB before getting the components\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[GetSystemColor](GetSystemColor.md)|Returns the color associated with a simple color\.<br />|
|[IndexedSolidPalette](IndexedSolidPalette.md)|Returns the indexed colors from 0 to 7\. Mostly for internal use\.<br />|
|[ToColor](ToColor.md)|Returns the \.NET Color specified by this structure\.<br />|
|[ToExcelColor](ToExcelColor.md)|Returns a color class with a specified color\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both colors are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Implicit Conversion](op_Implicit.md)|Assigns a \.NET color to this instance\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both colors do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[ColorType](ColorType.md)|Identifies which kind of color is the one to apply in this structure\.<br />|
|[HSL](HSL.md)|Returns the color when this structure has an HSL color, as a 0xHHSSLL integer\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[Preset](Preset.md)|Returns the color when this structure has a Preset color\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[RGB](RGB.md)|Returns the color when this structure has an RGB color, as a 0xRRGGBB integer\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[ScRGB](ScRGB.md)|Returns the color when this structure has an scRGB color\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[System](System.md)|Returns the color when this structure has a System color\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[Theme](Theme.md)|Returns the color when this structure has a Themed color\.<br /><br /><br />If you try to read the value of this property and [ColorType](ColorType.md) is not the right kind, an Exception will be raised\.<br />|
|[Transparent](Transparent.md)|Returns the transparent color\.<br />|


