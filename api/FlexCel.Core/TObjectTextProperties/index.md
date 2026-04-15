---
uid: TObjectTextProperties
description: TObjectTextProperties
---

# TObjectTextProperties Class

Specifies properties for the text in an autoshape or object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TObjectTextProperties: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TObjectTextProperties](TObjectTextProperties.md)|**Overloaded<br />**  [TObjectTextProperties](TObjectTextProperties.md#tobjecttextpropertiestobjecttextproperties)<br />  [TObjectTextProperties\(Boolean, THFlxAlignment, TVFlxAlignment, TTextRotation\)](TObjectTextProperties.md#tobjecttextpropertiestobjecttextpropertiesboolean-thflxalignment-tvflxalignment-ttextrotation)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Creates a new object that is a copy of the current instance\.<br />|
|[EqualValues](EqualValues.md)|Returns true if both instances of the objects contain the same values\. Instances might be different, this method will return if their values are equal\. Instances can be null\.<br />|


## Properties

|Name|Description|
|---|---|
|[HAlignment](HAlignment.md)|Horizontal alignment for the text in the object\.<br /><br />**Important:** This property uses xls, not xlsx semantics, because it is used in comments which follow xls semantics even in xlsx files\. For more information see [Text Rotation In Xls And Xlsx](xref:TextRotationInXlsAndXlsx)|
|[LockText](LockText.md)|Specifies if the text of the object is locked\.<br />|
|[TextRotation](TextRotation.md)|Determines how the text is oriented in the object\.<br /><br />**Important:** This property uses xls, not xlsx semantics, because it is used in comments which follow xls semantics even in xlsx files\. For more information see [Text Rotation In Xls And Xlsx](xref:TextRotationInXlsAndXlsx)|
|[VAlignment](VAlignment.md)|Horizontal alignment for the text in the object\.<br /><br />**Important:** This property uses xls, not xlsx semantics, because it is used in comments which follow xls semantics even in xlsx files\. For more information see [Text Rotation In Xls And Xlsx](xref:TextRotationInXlsAndXlsx)|


