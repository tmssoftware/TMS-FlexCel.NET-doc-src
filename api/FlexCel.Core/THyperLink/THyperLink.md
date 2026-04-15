---
uid: THyperLink.THyperLink
description: THyperLink.THyperLink
---

# THyperLink\.THyperLink Constructor

## Overloads

* [THyperLink\.THyperLink](#thyperlinkthyperlink)
* [THyperLink\.THyperLink\(String, String, String, String\)](#thyperlinkthyperlinkstring-string-string-string)
* [THyperLink\.THyperLink\(THyperLinkType, String, String, String, String\)](#thyperlinkthyperlinkthyperlinktype-string-string-string-string)
* [THyperLink\.THyperLink\(THyperLinkType, String, String, String, String, String\)](#thyperlinkthyperlinkthyperlinktype-string-string-string-string-string)
* [THyperLink\.THyperLink\(THyperLinkType, String, String, String, String, String, String\)](#thyperlinkthyperlinkthyperlinktype-string-string-string-string-string-string)

# THyperLink\.THyperLink
Creates a new instance of a Hyperlink class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public THyperLink()</code></pre>

## See also

* [THyperLink](../THyperLink/index.md)

# THyperLink\.THyperLink\(String, String, String, String\)
This overloads automatically infers the TextMark from a normal url\. LinkType is Url For example: http://myserver/myfile\.htm\#mytextmark will create a LinkType of Url and a TextMark of mytextmark\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public THyperLink(String aUrl, String aDescription, String aTargetFrame, String aHint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aUrl**|String|Url of the HyperLink\.|
||**aDescription**|String|Description of the HyperLink\.|
||**aTargetFrame**|String|Specifies the target frame that is to be used when opening this hyperlink\. When the hyperlink is activated this attribute is used to determine if a new window is launched for viewing or if an existing one can be used\.|
||**aHint**|String|Tooltip to be shown when hovering over the link\.|


## See also

* [THyperLink](../THyperLink/index.md)

# THyperLink\.THyperLink\(THyperLinkType, String, String, String, String\)
Creates a new instance of a Hyperlink class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public THyperLink(<a href="../THyperLinkType.md">THyperLinkType</a> aLinkType, String aText, String aDescription, String aTargetFrame, String aTextMark)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aLinkType**|[THyperLinkType](../THyperLinkType.md)|The type of hyperlink: to a local file, to a url, to a cell or to a networked file\.|
||**aText**|String|Text of the HyperLink\. This is empty when linking to a cell\.|
||**aDescription**|String|Description of the HyperLink\.|
||**aTargetFrame**|String|Specifies the target frame that is to be used when opening this hyperlink\. When the hyperlink is activated this attribute is used to determine if a new window is launched for viewing or if an existing one can be used\.|
||**aTextMark**|String|When entering a URL on Excel, you can enter additional text following the url with a "\#" character \(for example www\.your\_url\.com\#myurl"\) The text Mark is the text after the "\#" char\. When entering an address to a cell, the address goes here too\.|


## See also

* [THyperLink](../THyperLink/index.md)

# THyperLink\.THyperLink\(THyperLinkType, String, String, String, String, String\)
Creates a new instance of a Hyperlink class, including a hint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public THyperLink(<a href="../THyperLinkType.md">THyperLinkType</a> aLinkType, String aText, String aDescription, String aTargetFrame, String aTextMark, String aHint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aLinkType**|[THyperLinkType](../THyperLinkType.md)|The type of hyperlink: to a local file, to a url, to a cell or to a networked file\.|
||**aText**|String|Text of the HyperLink\. This is empty when linking to a cell\.|
||**aDescription**|String|Description of the HyperLink\.|
||**aTargetFrame**|String|Specifies the target frame that is to be used when opening this hyperlink\. When the hyperlink is activated this attribute is used to determine if a new window is launched for viewing or if an existing one can be used\.|
||**aTextMark**|String|When entering a URL on Excel, you can enter additional text following the url with a "\#" character \(for example www\.your\_url\.com\#myurl"\) The text Mark is the text after the "\#" char\. When entering an address to a cell, the address goes here too\.|
||**aHint**|String|Tooltip to be shown when hovering over the link\.|


## See also

* [THyperLink](../THyperLink/index.md)

# THyperLink\.THyperLink\(THyperLinkType, String, String, String, String, String, String\)
Creates a new instance of a Hyperlink class, including a hint and a base Url\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public THyperLink(<a href="../THyperLinkType.md">THyperLinkType</a> aLinkType, String aText, String aBaseUrl, String aDescription, String aTargetFrame, String aTextMark, String aHint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aLinkType**|[THyperLinkType](../THyperLinkType.md)|The type of hyperlink: to a local file, to a url, to a cell or to a networked file\.|
||**aText**|String|Text of the HyperLink\. This is empty when linking to a cell\.|
||**aBaseUrl**|String|Base Url used in all entries in the file\. This will combine with aText to give the full Url\.|
||**aDescription**|String|Description of the HyperLink\.|
||**aTargetFrame**|String|Specifies the target frame that is to be used when opening this hyperlink\. When the hyperlink is activated this attribute is used to determine if a new window is launched for viewing or if an existing one can be used\.|
||**aTextMark**|String|When entering a URL on Excel, you can enter additional text following the url with a "\#" character \(for example www\.your\_url\.com\#myurl"\) The text Mark is the text after the "\#" char\. When entering an address to a cell, the address goes here too\.|
||**aHint**|String|Tooltip to be shown when hovering over the link\.|


## See also

* [THyperLink](../THyperLink/index.md)

