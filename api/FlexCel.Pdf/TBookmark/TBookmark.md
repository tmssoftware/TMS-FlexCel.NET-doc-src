---
uid: TBookmark.TBookmark
description: TBookmark.TBookmark
---

# TBookmark\.TBookmark Constructor

## Overloads

* [TBookmark\.TBookmark\(String, TPdfDestination, Boolean\)](#tbookmarktbookmarkstring-tpdfdestination-boolean)
* [TBookmark\.TBookmark\(String, TPdfDestination, Boolean, TUIColor, TBookmarkStyle\)](#tbookmarktbookmarkstring-tpdfdestination-boolean-tuicolor-tbookmarkstyle)

# TBookmark\.TBookmark\(String, TPdfDestination, Boolean\)
Creates a new TBookmark instance\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TBookmark(String aTitle, <a href="../TPdfDestination/index.md">TPdfDestination</a> aDestination, Boolean aChildrenCollapsed)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitle**|String|Title of the bookmark item\.|
||**aDestination**|[TPdfDestination](../TPdfDestination/index.md)|Page where the bookmark points to\.|
||**aChildrenCollapsed**|Boolean|If true all children from this bookmark will be collapsed\.|


## See also

* [TBookmark](../TBookmark/index.md)

# TBookmark\.TBookmark\(String, TPdfDestination, Boolean, TUIColor, TBookmarkStyle\)
Creates a new TBookmark instance\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TBookmark(String aTitle, <a href="../TPdfDestination/index.md">TPdfDestination</a> aDestination, Boolean aChildrenCollapsed, <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> aTextColor, <a href="../TBookmarkStyle.md">TBookmarkStyle</a> aTextStyle)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitle**|String|Title of the bookmark item\.|
||**aDestination**|[TPdfDestination](../TPdfDestination/index.md)|Page where the bookmark points to\.|
||**aChildrenCollapsed**|Boolean|If true all children from this bookmark will be collapsed\.|
||**aTextColor**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Text color for the bookmark entry\.|
||**aTextStyle**|[TBookmarkStyle](../TBookmarkStyle.md)|Text style for the bookmark entry\.|


## See also

* [TBookmark](../TBookmark/index.md)

