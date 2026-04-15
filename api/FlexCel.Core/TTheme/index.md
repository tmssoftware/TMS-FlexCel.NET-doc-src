---
uid: TTheme
description: TTheme
---

# TTheme Class

Contains a complete definition for an Office Theme\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TTheme</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TTheme](TTheme.md)|Creates a new standard "Office" theme with Excel 2007 defaults\.<br />Note that the standard Office theme for newer versions changed\.<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object\.<br />|
|[FileFormat](FileFormat.md)|Returns the file format normally associated with the theme\. Note that multiple Excel version can use the same theme, so this method will return the latest Excel using this theme\.<br />|
|[GetThemeVersion](GetThemeVersion.md)|Returns the theme id associated with a specific Excel version\. If FlexCel doesn't know about the version, it returns \-1\.<br />|


## Properties

|Name|Description|
|---|---|
|[Elements](Elements.md)|Elements of the theme\.<br />|
|[IsStandard2007](IsStandard2007.md)|Returns true if the theme is standard as saved by Excel 2007\. Note that Excel versions bigger than 2010 use different standard themes\.<br />|
|[Name](Name.md)|Name of the theme definition\. This will be shown in Excel UI\.<br />|
|[ThemeVersion](ThemeVersion.md)|Excel version that saved this theme\. For Excel 2007 this value is 124226\. For themes new to Excel 2010, this value might be 144315\. Excel 2016 is 164011 and Excel 2019 is 166925|


