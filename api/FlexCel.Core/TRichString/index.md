---
uid: TRichString
description: TRichString
---

# TRichString Class

A string cell value with its rich text information\.
RTFRuns is an array of TRTFRun structures, where each struct identifies a font style for a portion of text\.
For example, if you have: Value = "Hello" RTFRuns = \{FirstChar:1 FontIndex:1, FirstChar:3, FontIndex:2\}
"H" \(char 0\) will be formatted with the specific cell format\.

"el" \(chars 1 and 2\) will have font number 1
"lo" \(chars 3 and 4\) will have font number 2


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TRichString: ICloneable, IConvertible</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TRichString](TRichString.md)|**Overloaded<br />**  [TRichString](TRichString.md#trichstringtrichstring)<br />  [TRichString\(String\)](TRichString.md#trichstringtrichstringstring)<br />  [TRichString\(String, TRTFRun\[\], ExcelFile\)](TRichString.md#trichstringtrichstringstring-trtfrun-excelfile)<br />  [TRichString\(String, TRichString, Int32\)](TRichString.md#trichstringtrichstringstring-trichstring-int32)<br />|


## Methods

|Name|Description|
|---|---|
|[Add](Add.md)|Adds two richstrings together\. If using C\#, you can just use the overloaded "\+" operator to concatenate rich strings\.<br />|
|[Clone](Clone.md)|Returns a Deep copy of the Rich string\.<br />|
|[Equals](Equals.md)|Returns true when both richstrings are equal\.<br />|
|[FromHtml](FromHtml.md)|Returns a new TRichString from an HTML text\. Note that only some tags from HTML are converted, the ones that do not have correspondence on Excel rich text  will be discarded\.**Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.&#8203;Set&#8203;Cell&#8203;From&#8203;Html\(&#8203;&#8203;Int32, Int32, String, Int32\)](../ExcelFile/SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)**|
|[GetFont](GetFont.md)|Return the font for a font index\.<br />|
|[GetFontForChar](GetFontForChar.md)|Returns the index of the run for the character charIndex in the string\. If there is no font for the character, it will return \-1\.<br />|
|[GetHashCode](GetHashCode.md)|Hashcode for this richstring\.<br />|
|[Replace](Replace.md)|**Overloaded<br />**  [Replace\(String, String\)](Replace.md#trichstringreplacestring-string)<br />  [Replace\(String, String, Boolean\)](Replace.md#trichstringreplacestring-string-boolean)<br />|
|[RightTrim](RightTrim.md)|Trims all the whitespace at the end of the string\.<br />|
|[RTFRun](RTFRun.md)|A run of RTF\.<br />|
|[SetFromHtml](SetFromHtml.md)|Sets the rich string content from an HTML Formatted string\. **Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.&#8203;Set&#8203;Cell&#8203;From&#8203;Html\(&#8203;&#8203;Int32, Int32, String, Int32\)](../ExcelFile/SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)**|
|[SetRTFRun](SetRTFRun.md)|Sets one RTF run\.<br />|
|[Substring](Substring.md)|**Overloaded<br />**  [Substring\(Int32\)](Substring.md#trichstringsubstringint32)<br />  [Substring\(Int32, Int32\)](Substring.md#trichstringsubstringint32-int32)<br />|
|[ToHtml](ToHtml.md)|**Overloaded<br />**  [ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding\)](ToHtml.md#trichstringtohtmlexcelfile-tflxformat-thtmlversion-thtmlstyle-encoding)<br />  [ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding, IHtmlFontEvent\)](ToHtml.md#trichstringtohtmlexcelfile-tflxformat-thtmlversion-thtmlstyle-encoding-ihtmlfontevent)<br />|
|[ToString](ToString.md)|Returns the string without Rich text info\.<br />|
|[Trim](Trim.md)|Trims all the whitespace at the beginning and end of the string\.<br />|


## Operators

|Name|Description|
|---|---|
|[Addition](op_Addition.md)|Concatenates two TRichString objects\. Be careful that formats will be preserved from s1 to s2\.<br />If s1 ends up in red, s2 will start with red too\. If you want to avoid this, make sure s2 has a font definition at character 0\. ALSO, MAKE SURE YOU ARE CONCATENATING RICH STRINGS FROM THE SAME WORKBOOK, SO FONT INDEXES ARE SIMILAR\.<br />|
|[Equality](op_Equality.md)|Returns true if both RichStrings are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from String to TRichString](op_Implicit.md#implicit-conversion-from-string-to-trichstring)<br />  [Implicit conversion from TRichString to String](op_Implicit.md#implicit-conversion-from-trichstring-to-string)<br />|
|[Inequality](op_Inequality.md)|Returns true if both RichStrings do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|


## Properties

|Name|Description|
|---|---|
|[IsEmpty](IsEmpty.md)|Returns true if the string is empty\.<br />|
|[Length](Length.md)|Length of the RichString\.<br />|
|[MaxFontIndex](MaxFontIndex.md)|The count of Fonts on the richstring\.<br />|
|[RTFRunCount](RTFRunCount.md)|Number of RTF runs\.<br />|
|[this\[\]](this.md)|Returns the character at position index\.<br />|
|[Value](Value.md)|Text of the string without formatting\.<br />|


