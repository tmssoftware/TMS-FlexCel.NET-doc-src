---
uid: ExcelFile.GroupObjects
description: ExcelFile.GroupObjects
---

# ExcelFile\.GroupObjects Method

## Overloads

* [ExcelFile\.GroupObjects\(Int32\[\]\)](#excelfilegroupobjectsint32)
* [ExcelFile\.GroupObjects\(String, TFlxAnchorType, Int32\[\]\)](#excelfilegroupobjectsstring-tflxanchortype-int32)

# ExcelFile\.GroupObjects\(Int32\[\]\)
Groups two or more objects\. The objects must be at the root level, you can't group objects inside a group\.
But you can group a group with other groups or objects\.
This overload will group the objects without a group name, and with the the MoveAndResize anchor type\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void GroupObjects(params Int32[] objectIndexes)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
|params|**objectIndexes**|Int32\[\]|List of objects to group\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GroupObjects\(String, TFlxAnchorType, Int32\[\]\)
Groups two or more objects\. The objects must be at the root level, you can't group objects inside a group\.
But you can group a group with other groups or objects\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void GroupObjects(String groupName, <a href="../TFlxAnchorType.md">TFlxAnchorType</a> anchorType, params Int32[] objectIndexes)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**groupName**|String|Name of the group\. You can keep it null to have a group without name\.|
||**anchorType**|[TFlxAnchorType](../TFlxAnchorType.md)|Anchor type for the group\. It defines how the group will behave when you insert, delete or resize cells\.|
|params|**objectIndexes**|Int32\[\]|List of objects to group\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

