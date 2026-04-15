---
uid: XlsFile.CollapseOutlineRows
description: XlsFile.CollapseOutlineRows
---

# XlsFile\.CollapseOutlineRows Method

Collapses or expands the row outlines in a sheet to the specified level\. It is equivalent to pressing the  numbers at the top of the outline gutter in Excel\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void CollapseOutlineRows(Int32 level, <a href="../../FlexCel.Core/TCollapseChildrenMode.md">TCollapseChildrenMode</a> collapseChildren, Int32 firstRow, Int32 lastRow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**level**|Int32|Level that we want to show of the outline\. \(1 based\)\.<br />For example, setting Level = 3 is the same as pressing the "3" number at the top of the outline gutter in Excel\.<br />Setting Level = 1 will collapse all groups, Level = 8 will expand all groups\.|
||**collapseChildren**|[TCollapseChildren&#8203;Mode](../../FlexCel.Core/TCollapseChildrenMode.md)|Determines if the children of the collapsed nodes will be collapsed too\.|
||**firstRow**|Int32|This defines the first row of the range to collapse/expand\. Only rows inside that range will be modified\.|
||**lastRow**|Int32|This defines the last row of the range to collapse/expand\. Only rows inside that range will be modified\.|


## See also

* [XlsFile](../XlsFile/index.md)

