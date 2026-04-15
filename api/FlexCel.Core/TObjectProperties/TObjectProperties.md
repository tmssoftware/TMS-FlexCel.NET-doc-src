---
uid: TObjectProperties.TObjectProperties
description: TObjectProperties.TObjectProperties
---

# TObjectProperties\.TObjectProperties Constructor

## Overloads

* [TObjectProperties\.TObjectProperties](#tobjectpropertiestobjectproperties)
* [TObjectProperties\.TObjectProperties\(TClientAnchor\)](#tobjectpropertiestobjectpropertiestclientanchor)
* [TObjectProperties\.TObjectProperties\(TClientAnchor, String\)](#tobjectpropertiestobjectpropertiestclientanchor-string)
* [TObjectProperties\.TObjectProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)](#tobjectpropertiestobjectpropertiestclientanchor-string-tobjecttextproperties-boolean-boolean)

# TObjectProperties\.TObjectProperties
Creates a new empty instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TObjectProperties()</code></pre>

## See also

* [TObjectProperties](../TObjectProperties/index.md)

# TObjectProperties\.TObjectProperties\(TClientAnchor\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TObjectProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|


## See also

* [TObjectProperties](../TObjectProperties/index.md)

# TObjectProperties\.TObjectProperties\(TClientAnchor, String\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TObjectProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aShapeName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aShapeName**|String|Shape name for the object, as it will appear on the names combo box\.|


## See also

* [TObjectProperties](../TObjectProperties/index.md)

# TObjectProperties\.TObjectProperties\(TClientAnchor, String, TObjectTextProperties, Boolean, Boolean\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TObjectProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aShapeName, <a href="../TObjectTextProperties/index.md">TObjectTextProperties</a> aTextProperties, Boolean aLock, Boolean aAutoSize)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aShapeName**|String|Name of the shape, as it appears on the names combobox\. Set it to null to not add an imagename\.|
||**aTextProperties**|[TObjectTextProperties](../TObjectTextProperties/index.md)|Propertied of the text in the object\.|
||**aLock**|Boolean|Specifies if the object is locked\.|
||**aAutoSize**|Boolean|If true, the object will autosize to hold the text\.|


## See also

* [TObjectProperties](../TObjectProperties/index.md)

