---
uid: TAxisTickOptions
description: TAxisTickOptions
---

# TAxisTickOptions Class

Properties for the ticks and labels of an axis\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TAxisTickOptions: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TAxisTickOptions](TAxisTickOptions.md)|**Overloaded<br />**  [TAxisTickOptions\(TTickType, TTickType, TAxisLabelPosition, TBackgroundMode, TDrawingColor, Nullable\<Int32>\)](TAxisTickOptions.md#taxistickoptionstaxistickoptionstticktype-tticktype-taxislabelposition-tbackgroundmode-tdrawingcolor-nullableint32)<br />  [TAxisTickOptions\(TTickType, TTickType, TAxisLabelPosition, TBackgroundMode, TShapeFill, TDrawingColor, Nullable\<Int32>\)](TAxisTickOptions.md#taxistickoptionstaxistickoptionstticktype-tticktype-taxislabelposition-tbackgroundmode-tshapefill-tdrawingcolor-nullableint32)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[BackgroundMode](BackgroundMode.md)|How the background of text will be rendered\.<br />|
|[LabelColor](LabelColor.md)|Color of the text of labels in this axis\.<br />|
|[LabelFill](LabelFill.md)|Background color of the text of labels in this axis\.<br />|
|[LabelPosition](LabelPosition.md)|Position of the label relative to the axis\.<br />|
|[MajorTickType](MajorTickType.md)|Minor ticks type\.<br />|
|[MinorTickType](MinorTickType.md)|Major ticks type\.<br />|
|[Rotation](Rotation.md)|Text Rotation in degrees\.<br /><br />If null, then the rotation will be calculated automatically\.<br />When this value is from 0 to 90 then this is the rotation degrees in the up direction\.<br /><br />When this value is from 91 to 180 then this is a rotation in the down direction\. 91 means \-1 degree rotation, 92 means \-2 degrees, and so on until 180 which means \-90 degrees\.<br /><br />255 is vertical text\.<br /><br />Other values are invalid\.<br />|


