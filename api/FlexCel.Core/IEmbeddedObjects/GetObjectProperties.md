---
uid: IEmbeddedObjects.GetObjectProperties
description: IEmbeddedObjects.GetObjectProperties
---

# IEmbeddedObjects\.GetObjectProperties Method

Returns information on an object and all of its children\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TShapeProperties/index.md">TShapeProperties</a> GetObjectProperties(Int32 objectIndex, Boolean GetShapeOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1\-based\)|
||**GetShapeOptions**|Boolean|When true, shape options will be retrieved\. As this can be a slow operation, only specify true when you really need those options\.|


## See also

* [IEmbeddedObjects](../IEmbeddedObjects/index.md)

