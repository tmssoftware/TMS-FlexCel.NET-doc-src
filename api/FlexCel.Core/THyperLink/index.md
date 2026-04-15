---
uid: THyperLink
description: THyperLink
---

# THyperLink Class

An encapsulation of an Excel hyperlink\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class THyperLink: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[THyperLink](THyperLink.md)|**Overloaded<br />**  [THyperLink](THyperLink.md#thyperlinkthyperlink)<br />  [THyperLink\(String, String, String, String\)](THyperLink.md#thyperlinkthyperlinkstring-string-string-string)<br />  [THyperLink\(THyperLinkType, String, String, String, String\)](THyperLink.md#thyperlinkthyperlinkthyperlinktype-string-string-string-string)<br />  [THyperLink\(THyperLinkType, String, String, String, String, String\)](THyperLink.md#thyperlinkthyperlinkthyperlinktype-string-string-string-string-string)<br />  [THyperLink\(THyperLinkType, String, String, String, String, String, String\)](THyperLink.md#thyperlinkthyperlinkthyperlinktype-string-string-string-string-string-string)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a copy of the hyperlink\.<br />|
|[ToString](ToString.md)|Returns the text and description of the link\.<br />|


## Properties

|Name|Description|
|---|---|
|[BaseUrl](BaseUrl.md)|Base Url that must be combined with Text\. This only happens if the file has a LinkBase property set\.<br />|
|[Description](Description.md)|Description of the HyperLink\.<br />|
|[FullUrl](FullUrl.md)|Returns [BaseUrl](BaseUrl.md) combined with [Text](Text.md) when Text is not an absolute Uri\.<br />|
|[Hint](Hint.md)|Hint when the mouse hovers over the hyperlink\.<br />|
|[LinkType](LinkType.md)|The type of hyperlink: to a local file, to a url, to a cell or to a networked file\.<br />|
|[TargetFrame](TargetFrame.md)|This parameter is not documented\. You will probably leave it empty\.<br />|
|[Text](Text.md)|Text of the HyperLink\. This is empty when linking to a cell\.<br />|
|[TextMark](TextMark.md)|When entering a URL, you can enter additional text following the url with a "\#" character \(for example www\.&#8203;your\_&#8203;url\.&#8203;com\#&#8203;myurl"&#8203;\) The text Mark is the text after the "\#" char\. When entering an address to a cell, the address goes here too\.<br />|


