---
uid: TFlexCelUserFormat.Evaluate
description: TFlexCelUserFormat.Evaluate
---

# TFlexCelUserFormat\.Evaluate Method

Override this method on a derived class to implement your own defined function\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../../FlexCel.Core/TFlxPartialFormat/index.md">TFlxPartialFormat</a> Evaluate(<a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> workbook, <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> rangeToFormat, Object[] parameters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**workbook**|[ExcelFile](../../FlexCel.Core/ExcelFile/index.md)|File where we are setting the format\.|
||**rangeToFormat**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)|Range of cells being formatted\. Note that it might be a full row or column if using Format Row or Format Column\.|
||**parameters**|Object\[\]|An array of objects\.|


## Returns

The derived class should return the value of the function on the return parameter\.

## See also

* [TFlexCelUserFormat](../TFlexCelUserFormat/index.md)

