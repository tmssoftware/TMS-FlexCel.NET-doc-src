---
uid: IPdfTagger.AddStructTag
description: IPdfTagger.AddStructTag
---

# IPdfTagger\.AddStructTag Method

Adds a new tag to the structure tree\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public abstract void AddStructTag(Int32 objId, Int32 parentObjId, IEnumerable&lt;Int32&gt; childrenObjIds, String name, String altText)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objId**|Int32|Id of the object being inserted\. Get a value with [GetObjectIds](GetObjectIds.md)|
||**parentObjId**|Int32|Id of the object which is parent to this one, in order to create the tag tree\.<br />Use a negative number if the tag derives directly from the root\.|
||**childrenObjIds**|IEnumerable\<Int32>|A list of the children tags, to create the Tag tree\.|
||**name**|String|Name of the tag\.|
||**altText**|String|Alt text for the tag, if applicable\. Use null or empty if there is no Alt text\.|


## See also

* [IPdfTagger](../IPdfTagger/index.md)

