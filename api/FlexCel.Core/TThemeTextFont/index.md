---
uid: TThemeTextFont
description: TThemeTextFont
---

# TThemeTextFont Structure

The characteristics that define a font\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TThemeTextFont</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TThemeTextFont](TThemeTextFont.md)|**Overloaded<br />**  [TThemeTextFont\(String\)](TThemeTextFont.md#tthemetextfonttthemetextfontstring)<br />  [TThemeTextFont\(String, String, TPitchFamily, TFontCharSet\)](TThemeTextFont.md#tthemetextfonttthemetextfontstring-string-tpitchfamily-tfontcharset)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1, 0 or 1 depending if the objects is smaller, equal or bigger than the other\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the object\.<br />|
|[TypefaceName](TypefaceName.md)|Returns the actual font name used\. Different from [Typeface](Typeface.md), this property will change the "\+mj" and "\+mn" strings in the actual major and minor fonts\.<br />|


## Properties

|Name|Description|
|---|---|
|[CharSet](CharSet.md)|Specifies the character set which is supported by the parent font\. This information can be  used in font substitution logic to locate an appropriate substitute font when this font is  not available\. This information is determined by querying the font when present and shall  not be modified when the font is not available\.<br />|
|[Panose](Panose.md)|Specifies the Panose\-1 classification number for the current font\.<br />This is a string consisting of 20 hexadecimal digits which defines the Panose\-1 font classification|
|[Pitch](Pitch.md)|Specifies the font pitch as well as the font family for the corresponding font\.<br />|
|[Scheme](Scheme.md)|Returns the scheme for the font, if there is one\.<br />|
|[Typeface](Typeface.md)|Specifies the typeface, or name of the font that is to be used\. The typeface is a string  name of the specific font that should be used in rendering the presentation\. If this font is  not available within the font list of the generating application than font substitution logic  should be utilized in order to select an alternate font\. This string can also be "\+mj\-lt" for the major font, and "\+mn\-lt" for the minor font\. To get the typeface name, use [TypefaceName](TypefaceName.md)|


