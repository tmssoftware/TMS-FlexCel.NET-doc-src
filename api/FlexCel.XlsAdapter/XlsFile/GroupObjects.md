---
uid: XlsFile.GroupObjects
description: XlsFile.GroupObjects
---

# XlsFile\.GroupObjects Method

Groups two or more objects\. The objects must be at the root level, you can't group objects inside a group\.
But you can group a group with other groups or objects\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void GroupObjects(String groupName, <a href="../../FlexCel.Core/TFlxAnchorType.md">TFlxAnchorType</a> anchorType, params Int32[] objectIndexes)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**groupName**|String|Name of the group\. You can keep it null to have a group without name\.|
||**anchorType**|[TFlxAnchorType](../../FlexCel.Core/TFlxAnchorType.md)|Anchor type for the group\. It defines how the group will behave when you insert, delete or resize cells\.|
|params|**objectIndexes**|Int32\[\]|List of objects to group\.|


## See also

* [XlsFile](../XlsFile/index.md)

