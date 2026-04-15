---
uid: TFlxApplyFont
description: TFlxApplyFont
---

# TFlxApplyFont Class

Encapsulation of an Excel Font\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TFlxApplyFont: ICloneable</code></pre>

## Methods

|Name|Description|
|---|---|
|[Apply](Apply.md)|This method will modify existingFormat with the properties from newFormat that are specified on this class|
|[Clone](Clone.md)|Returns a deep copy of the font\.<br />|
|[Equals](Equals.md)|Returns true if both objects are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hash code of the object\.<br />|
|[HasStyleStrikeout](HasStyleStrikeout.md)|Returns true if this struct applies a strikeout\. This is the same as checking if StyleEx contains Strikeout\.<br />|
|[SetAllMembers](SetAllMembers.md)|Sets all members to true or false|


## Properties

|Name|Description|
|---|---|
|[CharSet](CharSet.md)|Character set\. \(see Windows API LOGFONT structure\)|
|[Color](Color.md)|Color of the font\.<br />|
|[Family](Family.md)|Font family, \(see Windows API LOGFONT structure\)\.<br />|
|[IsEmpty](IsEmpty.md)|Returns true if the format definition does not apply any setting\.<br />|
|[Name](Name.md)|Font name\. \(For example, "Arial"\)|
|[Scheme](Scheme.md)|Scheme of the font, when using themes\. \(Excel 2007\)\.<br />|
|[Size20](Size20.md)|Height of the font \(in units of 1/20th of a point\)\. A Size20=200 means 10 points\.<br />|
|[Style](Style.md)|Style of the font, such as bold or italics\. Underline is a different option\.<br />Note that when true this applies the full style, and sets all values of [StyleEx](StyleEx.md) to true\. [StyleEx](StyleEx.md) can be used for more fine control over what styles are applied\.<br />|
|[StyleEx](StyleEx.md)|Allows to control which styles are applied one by one, different from [Style](Style.md) which applies all the styles at once\.<br />Setting [Style](Style.md) will change all the StyleEx at once\.<br />|
|[Underline](Underline.md)|Underline type\.<br />|


