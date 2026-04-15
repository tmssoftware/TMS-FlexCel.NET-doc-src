---
uid: VirtualCellReadEventHandler
description: VirtualCellReadEventHandler
---

# VirtualCellReadEventHandler Delegate

Delegate for virtual cell reads\.


## Syntax

**Namespace:** [FlexCel.Core](index.md)

<pre><code class="lang-cs hljs">public delegate void VirtualCellReadEventHandler(Object sender, <a href="VirtualCellReadEventArgs/index.md">VirtualCellReadEventArgs</a> e)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sender**|Object|Excel file from where we are reading\. Remember that the file is not fully loaded when this event is called, so you are not likely to be able to use this parameter\.|
||**e**|[VirtualCellRead&#8203;Event&#8203;Args](VirtualCellReadEventArgs/index.md)|Contains the value of the cell we are reading\.|


