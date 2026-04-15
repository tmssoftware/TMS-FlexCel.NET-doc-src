---
uid: TImageProperties.TImageProperties
description: TImageProperties.TImageProperties
---

# TImageProperties\.TImageProperties Constructor

## Overloads

* [TImageProperties\.TImageProperties](#timagepropertiestimageproperties)
* [TImageProperties\.TImageProperties\(TClientAnchor, String\)](#timagepropertiestimagepropertiestclientanchor-string)
* [TImageProperties\.TImageProperties\(TClientAnchor, String, String\)](#timagepropertiestimagepropertiestclientanchor-string-string)
* [TImageProperties\.TImageProperties\(TClientAnchor, String, String, TCropArea\)](#timagepropertiestimagepropertiestclientanchor-string-string-tcroparea)

# TImageProperties\.TImageProperties
Creates a new empty TImageProperties instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TImageProperties()</code></pre>

## See also

* [TImageProperties](../TImageProperties/index.md)

# TImageProperties\.TImageProperties\(TClientAnchor, String\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TImageProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aFileName**|String|Filename of the image, for saving the info on the sheet\. Mostly unused\.|


## See also

* [TImageProperties](../TImageProperties/index.md)

# TImageProperties\.TImageProperties\(TClientAnchor, String, String\)
This method will create a new copy of aAnchor, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TImageProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aFileName, String aShapeName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aFileName**|String|Filename of the image, for saving the info on the sheet\. Mostly unused\.|
||**aShapeName**|String|Shape name as it will appear on the names combo box\.|


## See also

* [TImageProperties](../TImageProperties/index.md)

# TImageProperties\.TImageProperties\(TClientAnchor, String, String, TCropArea\)
This method will create a new copy of aAnchor and aCropArea, so you can modify it later\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TImageProperties(<a href="../TClientAnchor/index.md">TClientAnchor</a> aAnchor, String aFileName, String aShapeName, <a href="../TCropArea/index.md">TCropArea</a> aCropArea)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aAnchor**|[TClientAnchor](../TClientAnchor/index.md)|Anchor\. It will be copied here\.|
||**aFileName**|String|Filename of the image, for saving the info on the sheet\. Mostly unused\.|
||**aShapeName**|String|Name of the shape, as it appears on the names combobox\. Set it to null to not add an imagename\.|
||**aCropArea**|[TCropArea](../TCropArea/index.md)|Crop area for the image\.|


## See also

* [TImageProperties](../TImageProperties/index.md)

