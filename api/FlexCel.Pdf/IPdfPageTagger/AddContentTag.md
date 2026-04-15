---
uid: IPdfPageTagger.AddContentTag
description: IPdfPageTagger.AddContentTag
---

# IPdfPageTagger\.AddContentTag Method

Adds a new tag to the structure tree, with a child which was added with TagContentBegin/TagContentEnd\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public abstract void AddContentTag(Int32 objId, Int32 parentObjId, Int32 childMcId, String name, String altText)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objId**|Int32|Id of the object being inserted\. Get a value with GetObjectIds\(int\)|
||**parentObjId**|Int32|Id of the object which is parent to this one, in order to create the tag tree\.<br />Use a negative number if the tag derives directly from the root\.|
||**childMcId**|Int32|The id used in TagContentBegin/TagContentEnd\.|
||**name**|String|Name of the tag\.|
||**altText**|String|Alt text for the tag, if applicable\. Use null or empty if there is no Alt text\.|


## See also

* [IPdfPageTagger](../IPdfPageTagger/index.md)

