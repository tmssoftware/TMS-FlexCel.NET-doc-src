---
uid: TDrawingHyperlink
description: TDrawingHyperlink
---

# TDrawingHyperlink Class

Specifies an hyperlink in a drawing\. While this class is similar to THyperlink for links in cells, it has some differences\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public sealed class TDrawingHyperlink: IComparable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDrawingHyperlink](TDrawingHyperlink.md)|**Overloaded<br />**  [TDrawingHyperlink](TDrawingHyperlink.md#tdrawinghyperlinktdrawinghyperlink)<br />  [TDrawingHyperlink\(String, String, String, String, Boolean, Boolean, Boolean\)](TDrawingHyperlink.md#tdrawinghyperlinktdrawinghyperlinkstring-string-string-string-boolean-boolean-boolean)<br />  [TDrawingHyperlink\(String, String, String, String, String, Boolean, Boolean, Boolean\)](TDrawingHyperlink.md#tdrawinghyperlinktdrawinghyperlinkstring-string-string-string-string-boolean-boolean-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[CloneLink](CloneLink.md)|Returns a deep clone of source\.<br />|
|[CompareTo](CompareTo.md)|Returns \-1, 0 or 1 depending if this object is smaller or bigger than the other\.<br />|
|[Equals](Equals.md)|Returns true if both instances have the same data\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[GetLinkType](GetLinkType.md)|Returns the type of hyperlink\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TDrawingHyperlink to THyperLink](op_Implicit.md#implicit-conversion-from-tdrawinghyperlink-to-thyperlink)<br />  [Implicit conversion from THyperLink to TDrawingHyperlink](op_Implicit.md#implicit-conversion-from-thyperlink-to-tdrawinghyperlink)<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />|


## Properties

|Name|Description|
|---|---|
|[Action](Action.md)|Specifies an action that is to be taken when this hyperlink is activated\. This can be used to specify a slide to be navigated to or a script of code to be run\. Doesn't seem to be used in Excel\.|
|[AddToHistory](AddToHistory.md)|If true, the link will be added to the history\.|
|[BaseUrl](BaseUrl.md)|Base URL that will be added to the start of [Url](Url.md) if it is set in the file\. The property [FullUrl](FullUrl.md) contains the combined URL\.<br />|
|[EndsSounds](EndsSounds.md)|If true, any sound currently playing will be stopped when you click the link\.|
|[FullUrl](FullUrl.md)|Returns [BaseUrl](BaseUrl.md) combined with [Url](Url.md) when Url is not an absolute Uri\.<br />|
|[HighlightClick](HighlightClick.md)|When set to true, the link will be painted in a "Visited" color\.|
|[Hint](Hint.md)|Tooltip to show when the user hovers over the hyperlink\.|
|[TargetFrame](TargetFrame.md)|If blank then a new window will be used\.|
|[Url](Url.md)|Url for the link \(including the prefix like "file:///"\)\. Note that if the file has a [BaseUrl](BaseUrl.md), the final URL is given by [FullUrl](FullUrl.md)|


