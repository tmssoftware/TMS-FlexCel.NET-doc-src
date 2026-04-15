---
uid: TCommentProperties.TCommentProperties
description: TCommentProperties.TCommentProperties
---

# TCommentProperties\.TCommentProperties Constructor

## Overloads

* [TCommentProperties\.TCommentProperties](#tcommentpropertiestcommentproperties)
* [TCommentProperties\.TCommentProperties\(TClientAnchor\)](#tcommentpropertiestcommentpropertiestclientanchor)
* [TCommentProperties\.TCommentProperties\(TClientAnchor, String\)](#tcommentpropertiestcommentpropertiestclientanchor-string)
* [TCommentProperties\.TCommentProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)](#tcommentpropertiestcommentpropertiestclientanchor-string-tobjecttextproperties-boolean-boolean)

# TCommentProperties\.TCommentProperties
Creates a new empty TCommentProperties instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TCommentProperties()</code></pre>

## See also

* [TCommentProperties](../TCommentProperties/index.md)

# TCommentProperties\.TCommentProperties\(TClientAnchor\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TCommentProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|


## See also

* [TCommentProperties](../TCommentProperties/index.md)

# TCommentProperties\.TCommentProperties\(TClientAnchor, String\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TCommentProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aShapeName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aShapeName**|String|Shape name for the comment box, as it will appear on the names combo box\.|


## See also

* [TCommentProperties](../TCommentProperties/index.md)

# TCommentProperties\.TCommentProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TCommentProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aShapeName, <a href="../TObjectTextProperties/index.md">TObjectTextProperties</a> aTextProperties, Boolean aLock, Boolean aAutoSize)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aShapeName**|String|Name of the shape, as it appears on the names combobox\. Set it to null to not add an imagename\.|
||**aTextProperties**|[TObjectTextProperties](../TObjectTextProperties/index.md)|Propertied of the text in the comment\.|
||**aLock**|Boolean|Specifies if the comment is locked\.|
||**aAutoSize**|Boolean|If true, the comment box will autosize to hold the text\.|


## See also

* [TCommentProperties](../TCommentProperties/index.md)

