---
uid: TAdaptativeFormats
description: TAdaptativeFormats
---

# TAdaptativeFormats Class

Information about characters in a numeric format that need to be adapted when rendering\. For example, if the cell A1 has value 1 and format "\*\_0" it will print as "\_\_\_\_\_\_1" when the cell is wide, and as "\_1" when the cell is shorter\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TAdaptativeFormats</code></pre>

## Methods

|Name|Description|
|---|---|
|[AddSeparator](AddSeparator.md)|**Overloaded<br />**  [AddSeparator\(String, Int32\)](AddSeparator.md#tadaptativeformatsaddseparatorstring-int32)<br />  [AddSeparator\(String, Int32, Int32\)](AddSeparator.md#tadaptativeformatsaddseparatorstring-int32-int32)<br />|
|[ApplySeparators](ApplySeparators.md)|Returns the string with the characters at the positions in Separator changed by the characters specified in Separators\.<br />|


## Properties

|Name|Description|
|---|---|
|[IsEmpty](IsEmpty.md)|Returns true if this class has no adaptative formats\.<br />|
|[Separators](Separators.md)|An array of positions and characters that must be used to pad the string\. In this field you have the the "\_" and "?" numeric format delimiters from Excel\.<br />The spaces at the positions in the position array should have the width of the character specified in this field\.<br />If null, there are no separators in this class\.<br />|
|[WildcardPos](WildcardPos.md)|Position of the last wildcard \("\*"\) character in the format \(0 based\)\. If a wildcard is present in the format, the string has to be expanded with the character at position until it fits the width of the cell\.<br />A negative value means there is no wildcard in the format\.<br />|


