---
uid: TDrawingTextParagraph
description: TDrawingTextParagraph
---

# TDrawingTextParagraph Structure

A paragraph in the text inside a drawing\. This struct is immutable\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDrawingTextParagraph</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDrawingText&#8203;Paragraph](TDrawingTextParagraph.md)|**Overloaded<br />**  [TDrawingTextParagraph\(TDrawingTextRun\[\], TDrawingParagraphProperties, TDrawingTextProperties\)](TDrawingTextParagraph.md#tdrawingtextparagraphtdrawingtextparagraphtdrawingtextrun-tdrawingparagraphproperties-tdrawingtextproperties)<br />  [TDrawingTextParagraph\(String, TDrawingParagraphProperties, TDrawingTextProperties\)](TDrawingTextParagraph.md#tdrawingtextparagraphtdrawingtextparagraphstring-tdrawingparagraphproperties-tdrawingtextproperties)<br />  [TDrawingTextParagraph\(TDrawingTextRun\[\], TDrawingParagraphProperties, TDrawingTextProperties, String\)](TDrawingTextParagraph.md#tdrawingtextparagraphtdrawingtextparagraphtdrawingtextrun-tdrawingparagraphproperties-tdrawingtextproperties-string)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both strings are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if both instances have the same string and formatting\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[ReplaceRun](ReplaceRun.md)|Returns a new paragraph with the run at position run replaced ny another\.<br />|
|[Substring](Substring.md)|Retrieves a substring from this instance\. The substring starts at a specified character position and has a specified length\.<br />|
|[TextRun](TextRun.md)|Returns a single text run for the paragraph\.<br />|
|[WithNewFieldIds](WithNewFieldIds.md)|Returns a new TDrawingText&#8203;Paragraph with new field ids if the DrawingTextParagraph has field ids\.<br />While FlexCel will do this automatically when you link a shape, you can use this method when creating a new linked shape that requires new field ids\.<br />|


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
|[EndParagraph&#8203;Properties](EndParagraphProperties.md)|Properties that apply to new paragraphs that are added after this one\.<br />|
|[Properties](Properties.md)|The properties that apply to this paragraph\.<br />|
|[Runs](Runs.md)|Returns all the text runs for this paragraph\.<br />This creates a copy of the array of runs, so if possible use [TextRun](TextRun.md) instead to avoid memory allocations\.<br />|
|[Text](Text.md)|Returns the contents of the paragraph as plain text\.<br />|
|[TextRunCount](TextRunCount.md)|Returns the number of runs in the paragraph\.<br />|
|[UnknownXml](UnknownXml.md)|Contains unknown xml read from an xlsx file\. If this property is not empty, then the value here will be used and the rest of properties will be ignored when saving the file\.<br />|


