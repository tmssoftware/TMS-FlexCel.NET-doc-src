---
uid: XlsFile.CollapseOutlineCols
description: XlsFile.CollapseOutlineCols
---

# XlsFile\.CollapseOutlineCols Method

Collapses or expands the column outlines in a sheet to the specified level\. It is equivalent to pressing the  numbers at the top of the outline gutter in Excel\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void CollapseOutlineCols(Int32 level, <a href="../../FlexCel.Core/TCollapseChildrenMode.md">TCollapseChildrenMode</a> collapseChildren, Int32 firstCol, Int32 lastCol)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**level**|Int32|Level that we want to display from the outline\. \(1 based\)\.<br />For example, setting Level = 3 is the same as pressing the "3" number at the left of the outline gutter in Excel\.<br />Setting Level = 1 will collapse all groups, Level = 8 will expand all groups\.|
||**collapseChildren**|[TCollapseChildren&#8203;Mode](../../FlexCel.Core/TCollapseChildrenMode.md)|Determines if the children of the collapsed nodes will be collapsed too\.|
||**firstCol**|Int32|This defines the first column of the range to collapse/expand\. Only columns inside that range will be modified\.|
||**lastCol**|Int32|This defines the last column of the range to collapse/expand\. Only columns inside that range will be modified\.|


## See also

* [XlsFile](../XlsFile/index.md)

