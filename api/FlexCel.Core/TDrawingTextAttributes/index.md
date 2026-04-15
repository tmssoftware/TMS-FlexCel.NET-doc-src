---
uid: TDrawingTextAttributes
description: TDrawingTextAttributes
---

# TDrawingTextAttributes Structure

Group of simple attributes for text properties\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDrawingTextAttributes</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDrawingText&#8203;Attributes](TDrawingTextAttributes.md)|**Overloaded<br />**  [TDrawingTextAttributes\(String, Nullable\<Double>\)](TDrawingTextAttributes.md#tdrawingtextattributestdrawingtextattributesstring-nullabledouble)<br />  [TDrawingTextAttributes\(Nullable\<Boolean>, String, String, Nullable\<Int32>, Nullable\<Boolean>, Nullable\<Boolean>, Nullable\<TDrawingUnderlineStyle>, Nullable\<TDrawingTextStrike>, Nullable\<Int32>, Nullable\<TDrawingTextCapitalization>, Nullable\<TDrawingCoordinate>, Nullable\<Boolean>, Nullable\<Double>, Nullable\<Boolean>, Boolean, Boolean, Boolean, Int32, String\)](TDrawingTextAttributes.md#tdrawingtextattributestdrawingtextattributesnullableboolean-string-string-nullableint32-nullableboolean-nullableboolean-nullabletdrawingunderlinestyle-nullabletdrawingtextstrike-nullableint32-nullabletdrawingtextcapitalization-nullabletdrawingcoordinate-nullableboolean-nullabledouble-nullableboolean-boolean-boolean-boolean-int32-string)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both strings are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if both instances have the same string and formatting\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[IsEmpty](IsEmpty.md)|Returns true if the attributes are empty|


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
|[AltLang](AltLang.md)|Specifies the alternate language to use when the generating application is displaying the  user interface controls\.<br />|
|[Baseline](Baseline.md)|Specifies the baseline for both the superscript and subscript fonts\. A null value means to use the parent's settings\.<br />|
|[Bold](Bold.md)|Specifies whether a run of text is formatted as bold text\. A null value means to use the parent's settings, while false means always that the text is not bold, no matter if it was inside a bold paragraph\.<br />|
|[BookmarkLinkTarget](BookmarkLinkTarget.md)|Specifies the link target name that is used to reference to the proper link properties in a  custom XML part within the document\.<br />|
|[Capitalization](Capitalization.md)|Specifies the capitalization that is to be applied to the text run\. This is a render\-only  modification and does not affect the actual characters stored in the text run\. This  attribute is also distinct from the toggle function where the actual characters stored in  the text run are changed\. A null value means to use the parent's settings\.<br />|
|[Dirty](Dirty.md)|Specifies that the content of a text run has changed since the proofing tools have last been run\.<br />|
|[Empty](Empty.md)|Returns the text attributes with the default values\.<br />|
|[Err](Err.md)|Specifies that when this run of text was checked for spelling, grammar, etc\. that a mistake was indeed found\.<br />|
|[Italic](Italic.md)|Specifies whether a run of text is formatted as italic text\. A null value means to use the parent's settings\.<br />|
|[Kern](Kern.md)|Specifies the minimum font size at which character kerning occurs for this text run\.<br />Whole points are specified in increments of 100 starting with 100 being a point size of 1\.<br />For instance a font point size of 12 would be 1200 and a font point size of 12\.5 would be  1250\. A null value means to use the parent's settings\.<br />|
|[Kumimoji](Kumimoji.md)|Specifies whether the numbers contained within vertical text continue vertically with the  text or whether they are to be displayed horizontally while the surrounding characters  continue in a vertical fashion\. A null value means to use the parent's settings\.<br />|
|[Lang](Lang.md)|Specifies the language to be used when the generating application is displaying the user  interface controls\.<br />|
|[NoProof](NoProof.md)|Specifies that a run of text has been selected by the user to not be checked for mistakes\. A null value means to use the parent's settings\.<br />|
|[NormalizeH](NormalizeH.md)|Specifies the normalization of height that is to be applied to the text run\. This is a render\- only modification and does not affect the actual characters stored in the text run\. This  attribute is also distinct from the toggle function where the actual characters stored in  the text run are changed\. A null value means to use the parent's settings\.<br />|
|[Size](Size.md)|Specifies the size of text within a text run\. Whole points are specified in increments of  100 starting with 100 being a point size of 1\. For instance a font point size of 12 would be  1200 and a font point size of 12\.5 would be 1250\. A null value means to use the parent's settings\.<br />|
|[SmartTagClean](SmartTagClean.md)|Specifies whether or not a text run has been checked for smart tags\.<br />|
|[SmartTagId](SmartTagId.md)|Specifies a smart tag identifier for a run of text\. This ID is unique throughout the  presentation and is used to reference corresponding auxiliary information about the  smart tag\.<br />|
|[Spacing](Spacing.md)|Specifies the spacing between characters within a text run\. This spacing is specified  numerically and should be consistently applied across the entire run of text by the  generating application\. Whole points are specified in increments of 100 starting with 100  being a point size of 1\. For instance a font point size of 12 would be 1200 and a font point  size of 12\.5 would be 1250\. A null value means to use the parent's settings\.<br />|
|[Strike](Strike.md)|Specifies whether a run of text is formatted as strikethrough text\. A null value means to use the parent's settings\.<br />|
|[Underline](Underline.md)|Specifies whether a run of text is formatted as underlined text\.  A null value means to use the parent's settings\.<br />|


