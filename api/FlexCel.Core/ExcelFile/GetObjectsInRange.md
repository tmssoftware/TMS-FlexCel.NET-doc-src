---
uid: ExcelFile.GetObjectsInRange
description: ExcelFile.GetObjectsInRange
---

# ExcelFile\.GetObjectsInRange Method

Returns a list with all the objects that are completely inside a range of cells\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void GetObjectsInRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> range, <a href="../TExcelObjectList/index.md">TExcelObjectList</a> objectsInRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range of cells where we want to find the objects\.|
||**objectsInRange**|[TExcelObjectList](../TExcelObjectList/index.md)|In this list we will add all the objects found\. Note that the objects will be added to the list, so if you want just the objects in this range, make sure you clear the list before calling this method\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

