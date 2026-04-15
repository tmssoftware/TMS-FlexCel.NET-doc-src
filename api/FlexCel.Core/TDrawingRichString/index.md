---
uid: TDrawingRichString
description: TDrawingRichString
---

# TDrawingRichString Class

A rich string used in drawings\. It is similar to [TRichString](../TRichString/index.md) but it has more  properties like for example wordart properties\. Similar to a string, this class is immutable\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public sealed class TDrawingRichString: IComparable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDrawingRichString](TDrawingRichString.md)|**Overloaded<br />**  [TDrawingRichString](TDrawingRichString.md#tdrawingrichstringtdrawingrichstring)<br />  [TDrawingRichString\(String\)](TDrawingRichString.md#tdrawingrichstringtdrawingrichstringstring)<br />  [TDrawingRichString\(TDrawingTextParagraph\[\]\)](TDrawingRichString.md#tdrawingrichstringtdrawingrichstringtdrawingtextparagraph)<br />  [TDrawingRichString\(String, TDrawingAlignment\)](TDrawingRichString.md#tdrawingrichstringtdrawingrichstringstring-tdrawingalignment)<br />|


## Methods

|Name|Description|
|---|---|
|[Add](Add.md)|Adds two richstrings together\. If using C\#, you can just use the overloaded "\+" operator to contactenate rich strings\.<br />|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both strings are the same, and 1 if obj is smaller than this\.<br />|
|[DrawingHAlign&#8203;From&#8203;Align](DrawingHAlignFromAlign.md)|Converts a horizontal alignment from Excel alignment to Drawing alignment\.<br />|
|[Equals](Equals.md)|Returns true if both instances have the same string and formatting\.<br />|
|[FirstRun](FirstRun.md)|Returns the first run of the text\. Note that an empty TDrawingRichText can have a run anyway, while a TRichString can't\.<br />If there is no first run, the returned value will have a a negative FirstChar\.<br />|
|[FromRichString](FromRichString.md)|**Overloaded<br />**  [FromRichString\(TRichString, ExcelFile, TDrawingAlignment\)](FromRichString.md#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingalignment)<br />  [FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment\)](FromRichString.md#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingrichstring-tdrawingalignment)<br />  [FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment, Boolean\)](FromRichString.md#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingrichstring-tdrawingalignment-boolean)<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[GetTextProperties](GetTextProperties.md)|Modifies a TDrawingText&#8203;Properties by adding the settings from a TFxFont\.<br />|
|[HasFields](HasFields.md)|Returns true if the TDrawingRichString has any fields that must be replaced by values\.<br />|
|[Paragraph](Paragraph.md)|A paragraph of the text\.<br />|
|[ReplaceParagraph](ReplaceParagraph.md)|Returns a new rich string with one paragraph of the original rich string replaced\.<br />|
|[ReplaceText](ReplaceText.md)|Replaces the existing text in this struct with the text in rs, keeping the properties of the text\.<br />|
|[RightTrim](RightTrim.md)|Trims all the whitespace at the end of the string\.<br />|
|[Substring](Substring.md)|**Overloaded<br />**  [Substring\(Int32\)](Substring.md#tdrawingrichstringsubstringint32)<br />  [Substring\(Int32, Int32\)](Substring.md#tdrawingrichstringsubstringint32-int32)<br />|
|[ToRichString](ToRichString.md)|**Overloaded<br />**  [ToRichString\(ExcelFile, TShapeFont\)](ToRichString.md#tdrawingrichstringtorichstringexcelfile-tshapefont)<br />  [ToRichString\(ExcelFile, TShapeFont, TFlxFont\)](ToRichString.md#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont)<br />  [ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>\)](ToRichString.md#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont-funcstring-trichstring)<br />  [ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>, Boolean\)](ToRichString.md#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont-funcstring-trichstring-boolean)<br />|
|[ToString](ToString.md)|Returns the string without Rich text info\.<br />|
|[Trim](Trim.md)|Trims all the whitespace at the beginning and end of the string\.<br />|
|[WithNewFieldIds](WithNewFieldIds.md)|Returns a new TDrawingRichString with new field ids if the DrawingRichString has field ids\.<br />While FlexCel will do this automatically when you link a shape, you can use this method when creating a new linked shape that requires new field ids\.<br />|


## Operators

|Name|Description|
|---|---|
|[Addition](op_Addition.md)|Concatenates two TDrawingRichString objects\.<br />|
|[Equality](op_Equality.md)|Returns true if both strings are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true is a string is bigger than the other\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from String to TDrawingRichString](op_Implicit.md#implicit-conversion-from-string-to-tdrawingrichstring)<br />  [Implicit conversion from TDrawingRichString to String](op_Implicit.md#implicit-conversion-from-tdrawingrichstring-to-string)<br />|
|[Inequality](op_Inequality.md)|Returns true if both strings do not have the same value\.<br />|
|[LessThan](op_LessThan.md)|Returns true is a string is less than the other\.<br />|


## Properties

|Name|Description|
|---|---|
|[IsEmpty](IsEmpty.md)|Returns true if the string has no data\.<br />|
|[Length](Length.md)|Length of the DrawingRichString\.<br />|
|[ParagraphCount](ParagraphCount.md)|The count of Paragraphs in this string\.<br />|
|[Value](Value.md)|Text of the string without formatting\. Might be null\.<br />|


