---
uid: XlsFile.GetObjectsInRange
description: XlsFile.GetObjectsInRange
---

# XlsFile\.GetObjectsInRange Method

Returns a list with all the objects that are completely inside a range of cells\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void GetObjectsInRange(<a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> range, <a href="../../FlexCel.Core/TExcelObjectList/index.md">TExcelObjectList</a> objectsInRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**range**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)|Range of cells where we want to find the objects\.|
||**objectsInRange**|[TExcelObjectList](../../FlexCel.Core/TExcelObjectList/index.md)|In this list we will add all the objects found\. Note that the objects will be added to the list, so if you want just the objects in this range, make sure you clear the list before calling this method\.|


## See also

* [XlsFile](../XlsFile/index.md)

