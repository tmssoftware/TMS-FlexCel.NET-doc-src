---
uid: TObjectProperties
description: TObjectProperties
---

# TObjectProperties Class

Holds the properties for an object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TObjectProperties: <a href="../TImageProperties/index.md">TImageProperties</a></code></pre>

## Fields

|Name|Description|
|---|---|
|[FAutoSize](FAutoSize.md)|Internal use\.<br />|
|[FCheckboxState](FCheckboxState.md)|Internal use\.<br />|
|[FHidden](FHidden.md)|Internal use\.<br />|
|[FIs3D](FIs3D.md)|Internal use\.<br />|
|[FLinkedFmla](FLinkedFmla.md)|Internal use\.<br />|
|[FTextProperties](FTextProperties.md)|Internal use\.<br />|


## Constructors

|Name|Description|
|---|---|
|[TObjectProperties](TObjectProperties.md)|**Overloaded<br />**  [TObjectProperties](TObjectProperties.md#tobjectpropertiestobjectproperties)<br />  [TObjectProperties\(TClientAnchor\)](TObjectProperties.md#tobjectpropertiestobjectpropertiestclientanchor)<br />  [TObjectProperties\(TClientAnchor, String\)](TObjectProperties.md#tobjectpropertiestobjectpropertiestclientanchor-string)<br />  [TObjectProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)](TObjectProperties.md#tobjectpropertiestobjectpropertiestclientanchor-string-tobjecttextproperties-boolean-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[EqualValues](EqualValues.md)|Returns true if both instances of the objects contain the same values\. Instances might be different, this method will return if their values are equal\. Instances can be null\.<br />|


## Properties

|Name|Description|
|---|---|
|[EffectStyle](EffectStyle.md)|Effects for the object, like inner shadow or glow\.<br />|
|[InvertedFill](InvertedFill.md)|Fill style used to fill the background of bars in bar charts when the value is negative and "invert negative colors" is true\.<br />|
|[IsWebAddin](IsWebAddin.md)|Returns true if the object is a web addin\.<br />|
|[ShapeBorder](ShapeBorder.md)|Line style for the object\.<br />|
|[ShapeFill](ShapeFill.md)|Fill style used to fill the background of the comment\. If you are using a solid color, only Indexed colors or RGB are allowed here, if you specify something else, the color will be converted to RGB\. It might be a gradient fill or a texture too\. If null, default fill style will be used\.<br />|


