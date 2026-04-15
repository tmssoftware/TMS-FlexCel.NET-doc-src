---
uid: TCommentProperties
description: TCommentProperties
---

# TCommentProperties Class

Holds the properties for a comment\. This class is a descendant of [TObjectProperties](../TObjectProperties/index.md), and it adds specific behavior for a comment\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TCommentProperties: <a href="../TObjectProperties/index.md">TObjectProperties</a></code></pre>

## Fields

|Name|Description|
|---|---|
|[DefaultFillColorRGB](DefaultFillColorRGB.md)|Default color used in the comments\.<br />|
|[DefaultFillColor&#8203;System](DefaultFillColorSystem.md)|Default color used in the comments, as a system color\.<br />|
|[DefaultLineColor&#8203;System](DefaultLineColorSystem.md)|Default color used in the comments, as a system color\.<br />|
|[ObjId](ObjId.md)|Object Id if there is one\.<br />|


## Constructors

|Name|Description|
|---|---|
|[TCommentProperties](TCommentProperties.md)|**Overloaded<br />**  [TCommentProperties](TCommentProperties.md#tcommentpropertiestcommentproperties)<br />  [TCommentProperties\(TClientAnchor\)](TCommentProperties.md#tcommentpropertiestcommentpropertiestclientanchor)<br />  [TCommentProperties\(TClientAnchor, String\)](TCommentProperties.md#tcommentpropertiestcommentpropertiestclientanchor-string)<br />  [TCommentProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)](TCommentProperties.md#tcommentpropertiestcommentpropertiestclientanchor-string-tobjecttextproperties-boolean-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[CreateStandard](CreateStandard.md)|Creates a standard yellow comment of standard height and width for the cell at row, col\.<br />|


## Properties

|Name|Description|
|---|---|
|[AutoSize](AutoSize.md)|If true, the comment box will adapt its size to the size of the text\.<br />|
|[AutoTextMargins](AutoTextMargins.md)|If true, the comment will use automatic margins around the text, instead of what is set in [TShapeOption.&#8203;dxText&#8203;Left](../TShapeOption.md), [TShapeOption.&#8203;dxText&#8203;Right](../TShapeOption.md), [TShapeOption.&#8203;dyTextTop](../TShapeOption.md) and [TShapeOption.&#8203;dyText&#8203;Bottom](../TShapeOption.md)\.<br />By default comments have automatic margins\.<br />|
|[Hidden](Hidden.md)|If true, the comment box will be hidden \(this is the default\)\.<br />|
|[TextProperties](TextProperties.md)|Properties of the text in the object\.<br />|


